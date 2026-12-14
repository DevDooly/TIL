# Apache YuniKorn: Kubernetes 배치·빅데이터·AI 리소스 스케줄러

**Apache YuniKorn**은 Hadoop YARN의 계층적 리소스 큐(Hierarchical Queue)와 멀티 테넌시(Multi-tenancy) 스케줄링 모델을 Kubernetes 환경으로 가져온 범용 리소스 스케줄러다.

Kubernetes 기본 스케줄러(`kube-scheduler`)는 웹 서버처럼 독립적인 Pod를 하나씩 노드에 배치하는 데 최적화되어 있다. 반면 Apache Spark, Flink, 분산 AI 학습처럼 **수십~수백 개의 Pod가 하나의 애플리케이션으로 묶여 동시에 떠야 하는 배치 워크로드**나 **팀·부서별로 보장 자원(Guaranteed)과 최대 상한(Max)을 나누어 유휴 자원을 탄력적으로 빌려 쓰는 멀티 테넌트 클러스터**에서는 기본 스케줄러만으로 자원 낭비와 데드락을 막기 어렵다. YuniKorn은 바로 이 영역을 해결한다.

---

## 1. 아키텍처와 Kubernetes 연동 방식

YuniKorn은 스케줄링 의사결정을 담당하는 **Core(YuniKorn Core)**와 Kubernetes API 이벤트를 중계하는 **K8s Shim**, 그리고 Pod 생성 시 메타데이터를 자동 주입하는 **Admission Controller**로 구성된다.

```mermaid
flowchart LR
    User["Spark Operator / Flink / K8s Job"] -->|"Pod 생성 요청"| AC["YuniKorn Admission Controller\n(schedulerName · queue · appId 자동 주입)"]
    AC --> API["Kubernetes API Server"]
    API <-->|"Watch / Bind"| Shim["YuniKorn K8s Shim"]
    Shim <--> Core["YuniKorn Core\n(Hierarchical Queue · Gang Scheduling · Preemption)"]
    Core -.->|"큐/애플리케이션 상태 조회"| UI["YuniKorn Web UI\n(:9889)"]
```

### Kubernetes에서 보통 사용하는 4단계 패턴

#### 1) 배포 모드 선택 (Standard 모드 vs Plugin 모드)
Helm 차트(`yunikorn/yunikorn`)로 설치할 때 클러스터 성격에 따라 두 가지 모드 중 하나를 선택한다.

* **Standard(Standalone) 모드**: YuniKorn이 독립 스케줄러 바이너리로 동작하며 K8s Shim을 통해 직접 Pod를 바인딩한다. 대규모 Spark/배치 잡이 수천 개씩 쏟아지는 환경에서 높은 스케줄링 처리량이 필요할 때 주로 쓴다.
* **Plugin 모드 (`enableSchedulerPlugin=true`)**: Kubernetes Scheduling Framework의 확장 플러그인 형태로 `kube-scheduler` 파이프라인에 결합한다. 기존 `kube-scheduler`의 기본 플러그인(Topology Spread, CSI 볼륨 바인딩 등)과 호환성을 최대한 유지하면서 YuniKorn의 큐·공정성 기능을 함께 쓰고 싶을 때 적합하다.

#### 2) Admission Controller를 통한 투명한 적용
실무에서는 모든 Deployment·SparkApplication YAML마다 `schedulerName: yunikorn`을 수동으로 넣지 않는다. **YuniKorn Admission Controller**를 활성화하면 지정된 네임스페이스에 생성되는 Pod를 가로채 `schedulerName: yunikorn`과 네임스페이스 기반 큐 이름을 자동으로 주입하므로 기존 매니페스트를 거의 수정하지 않고 도입할 수 있다.

#### 3) 계층적 큐(`queues.yaml`)로 조직별 리소스 쿼터 구성
`yunikorn-configs` ConfigMap에 트리 형태의 계층적 큐를 선언한다. 각 큐에 `guaranteed`(최소 보장량)와 `max`(유휴 자원 대여 상한)를 나누어 설정하면, 한 팀이 자원을 쓰지 않을 때 다른 팀이 유휴 자원을 빌려 쓰고 원래 팀의 작업이 들어오면 선점(Preemption)으로 보장량을 회수한다.

```yaml
partitions:
  - name: default
    placementrules:
      - name: tag
        value: namespace
        create: true
    queues:
      - name: root
        submitacl: "*"
        queues:
          - name: data-eng
            properties:
              application.sort.policy: fifo
            resources:
              guaranteed: { memory: 256G, vcore: 64 }
              max: { memory: 512G, vcore: 128 }
          - name: ml-training
            properties:
              application.sort.policy: fair
            resources:
              guaranteed: { memory: 256G, vcore: 64, nvidia.com/gpu: 4 }
              max: { memory: 512G, vcore: 128, nvidia.com/gpu: 8 }
```

#### 4) Spark · 분산 학습 잡에 Gang Scheduling 적용
예를 들어 Spark 잡 2개가 동시에 실행되어 각각 Driver 1개씩만 뜬 상태에서 남은 자원이 부족하면, 두 잡 모두 Executor를 확보하지 못한 채 서로 자원을 점유하고 멈추는 **리소스 데드락**이 발생한다. YuniKorn에서는 Pod 어노테이션으로 `task-groups`를 선언해 **최소 실행 단위(Driver + 최소 Executor 수)를 한꺼번에 확보할 수 있을 때만 실행(All-or-Nothing)**되도록 제어한다.

```yaml
metadata:
  labels:
    applicationId: "spark-etl-20261214-01"
    queue: "root.data-eng"
  annotations:
    yunikorn.apache.org/task-group-name: "spark-driver"
    yunikorn.apache.org/task-groups: |-
      [
        {
          "name": "spark-driver",
          "minMember": 1,
          "minResource": { "cpu": "2", "memory": "4Gi" }
        },
        {
          "name": "spark-executor",
          "minMember": 4,
          "minResource": { "cpu": "4", "memory": "16Gi" }
        }
      ]
```

---

## 2. Apache YuniKorn의 핵심 장점

1. **계층적 큐와 탄력적 리소스 공유**: Kubernetes 기본 `ResourceQuota`는 네임스페이스별 고정 상한만 막아 유휴 자원을 다른 팀이 빌려 쓰지 못한다. YuniKorn은 `guaranteed`와 `max`를 분리해 클러스터 전체 가동률을 끌어올리면서도 각 팀의 최소 SLA를 보장한다.
2. **네이티브 Gang Scheduling**: Placeholder Pod 메커니즘을 통해 분산 배치·AI 학습 작업의 최소 필요 자원이 모두 모일 때까지 예약을 유지하고, 타임아웃 시 자원을 깔끔하게 반납해 데드락을 방지한다.
3. **애플리케이션 단위 정렬과 높은 처리량**: 개별 Pod가 아니라 `applicationId` 단위로 작업을 관리하며 큐마다 `FIFO`, `Fair`(DRF 기반 공정 분배), `StateAware` 정책을 선택할 수 있다. 대규모 배치 클러스터에서 초당 스케줄링 처리량(Throughput)이 높다.
4. **직관적인 운영 Web UI 내장**: 기본 `kube-scheduler`에는 없는 전용 대시보드(`:9889`)를 기본 제공해 큐별 자원 점유율, 대기 중인 애플리케이션, 노드별 할당 현황을 한눈에 파악할 수 있다.

---

## 3. 유사 Kubernetes 스케줄러·큐 도구와 비교

Kubernetes에서 배치·AI·멀티 테넌트 스케줄링을 고민할 때 주로 비교하는 대상은 **기본 `kube-scheduler`**, **Apache YuniKorn**, **Volcano**, **Kueue** 4가지다.

| 비교 항목 | 기본 `kube-scheduler` | **Apache YuniKorn** | **Volcano** (CNCF) | **Kueue** (K8s SIG-Apps) |
| :--- | :--- | :--- | :--- | :--- |
| **아키텍처 성격** | K8s 기본 Pod 단위 스케줄러 | 범용 커스텀 스케줄러 (Standard / Plugin 모드) | HPC·AI 특화 독립 커스텀 스케줄러 | **Job 단위 큐·입장 제어기** (`kube-scheduler` 교체 안 함) |
| **리소스 큐 구조** | 없음 (`ResourceQuota` 고정 상한만 존재) | **YARN형 계층적 트리 큐** (`guaranteed`/`max`, 동적 대여) | 평면 Queue CRD (가중치·용량 기반) | `LocalQueue` → `ClusterQueue` + **Cohort 간 자원 대여** |
| **Gang Scheduling** | 기본 미지원 (별도 `scheduler-plugins` 필요) | **네이티브 지원** (Placeholder 기반 `task-groups`) | **네이티브 지원** (`PodGroup` CRD, `minAvailable`) | 입장(Admission) 시점 전체 자원 검사 (세밀한 노드 배치는 `kube-scheduler`/플러그인 위임) |
| **선점 (Preemption)** | Pod Priority 기반 단순 선점 | **큐 간·큐 내 공정성 기반 선점** (Guaranteed 회수) | 잡·큐 우선순위 기반 선점 | Cohort 및 워크로드 우선순위 기반 선점 |
| **강점 생태계** | 일반 웹·마이크로서비스 | **Spark, Flink, Hadoop/YARN 마이그레이션, 혼합 클러스터** | **PyTorch, MPI, Ray, GPU 토폴로지 기반 HPC/딥러닝** | **K8s 표준 Job, Kubeflow, Ray, JobSet** (표준 K8s 친화) |
| **운영 부담** | 없음 (기본 내장) | 중간 (스케줄러·ConfigMap·UI 운영) | 높음 (자체 CRD·독립 스케줄러 운영) | 낮음~중간 (기본 스케줄러 유지, CRD 중심 관리) |

### 어떤 도구를 선택해야 할까?

* **Apache YuniKorn**: 기존 Hadoop/YARN에서 Kubernetes로 **Apache Spark·Flink·배치 데이터 파이프라인**을 이관하거나, 하나의 클러스터를 여러 부서가 공유하면서 **YARN 스타일의 계층적 큐·공정 분배·Web UI**가 필요할 때 가장 적합하다.
* **Volcano**: 대규모 GPU 클러스터에서 **딥러닝 분산 학습(MPI/PyTorch)이나 HPC** 비중이 압도적이고, GPU 공유·네트워크 토폴로지 인식·Binpack 같은 세밀한 배치 플러그인이 필요할 때 유리하다.
* **Kueue**: 커스텀 스케줄러를 도입해 `kube-scheduler`를 교체하는 운영 리스크를 피하고 싶을 때 선택한다. 기본 `kube-scheduler`와 Cluster Autoscaler/Karpenter를 그대로 유지하면서 Job 단위의 큐잉·멀티 테넌시·Cohort 자원 대여만 추가할 수 있다.

---

## 4. 관련 문서

* [Kubernetes Operator 패턴](Operator_Pattern.md)
* [Kubernetes Java 데몬 리소스 산정](../../Language/Java/Java_Resource_Sizing_in_K8s.md)
* [Hadoop NameNode HA 구성](../Hadoop/NameNode_HA.md)
* [Avro · Spark · Iceberg · Trino 파이프라인 설계](../../Data/Avro_Spark_Iceberg_Trino_Pipeline_Plan.md)
