# Hadoop HDFS Balancer 개념, 실행·중단 방법 및 운영 리스크

**HDFS Balancer**는 Hadoop 클러스터 내 **DataNode 간 디스크 사용률(Utilization) 편차를 줄이기 위해 블록(Block)을 사용률이 높은 노드에서 낮은 노드로 재배치하는 유틸리티**다.

블록을 옮기는 과정에서도 기존 복제 계수(Replication Factor)와 랙 인식(Rack Awareness) 정책을 그대로 유지하며, 클러스터가 온라인으로 서비스 중인 상태에서 무중단으로 실행할 수 있다.

> [!NOTE]
> **Balancer vs DiskBalancer 구분**
>
> * **HDFS Balancer (`hdfs balancer`)**: 서로 다른 **DataNode 간** 디스크 사용률 균형 조정
> * **HDFS DiskBalancer (`hdfs diskbalancer`)**: **단일 DataNode 내부에 장착된 여러 디스크(볼륨) 간** 사용률 균형 조정 (Hadoop 3.x+)

---

## 1. HDFS Balancer가 필요한 이유

HDFS는 기본적으로 쓰기 시점에 사용 가능한 DataNode에 블록을 분산 저장하지만, 클러스터를 오래 운영하다 보면 필연적으로 노드 간 용량 불균형(Skew)이 생긴다.

### 불균형이 생기는 주요 원인

1. **신규 DataNode 증설(Scale-out)**: 기존 노드는 80% 이상 차 있는데 새로 투입한 노드는 0%로 비어 있는 상태.
2. **쓰기 지역성(Write Locality) 편중**: 특정 노드에 Spark/Hive 클라이언트나 수집 에이전트가 집중되어 있으면, 첫 번째 복제본이 항상 로컬 DataNode에 기록되어 해당 노드만 빠르게 찬다.
3. **대규모 데이터 삭제·TTL 만료 및 장애 노드 교체**: 특정 시점의 파티션 데이터가 한꺼번에 지워지거나 디스크 교체 후 노드가 재투입되면 노드별 편차가 벌어진다.

### 방치했을 때의 문제점

* **특정 노드 디스크 풀(Full) 장애**: 클러스터 전체 여유 공간이 남아 있어도 일부 DataNode가 먼저 100%에 도달해 쓰기 실패가 발생한다.
* **연산 잡 성능 저하(Straggler)**: 데이터가 몰린 DataNode에 디스크·네트워크 I/O가 집중되어 MapReduce·Spark·Tez 잡의 꼬리 지연이 길어진다.
* **스토리지 효율 저하**: 전체 클러스터 가용 용량을 고르게 쓰지 못한다.

---

## 2. 동작 원리

Balancer는 클러스터 평균 디스크 사용률과 설정한 임계값(`threshold`, 기본 `10%`)을 기준으로 모든 DataNode를 4개 그룹으로 분류한다.

```mermaid
flowchart LR
    OU["Over-utilized<br/>(평균 + threshold 초과)"] -->|"1순위 이동"| UU["Under-utilized<br/>(평균 - threshold 미만)"]
    OU -->|"2순위 이동"| BA["Below-average<br/>(평균 미만)"]
    AA["Above-average<br/>(평균 초과)"] -->|"3순위 이동"| UU
```

1. NameNode에서 각 DataNode의 사용률과 블록 위치 정보를 조회한다.
2. `Over-utilized → Under-utilized`를 최우선으로 블록 이동 쌍을 선정하고, DataNode에 블록 복사를 지시한다.
3. 대상 DataNode로 블록 복사가 완료되고 NameNode 메타데이터 갱신이 끝나면 원본 DataNode의 블록을 삭제한다(**Copy-then-Delete**).
4. 모든 DataNode의 사용률이 `평균 ± threshold` 범위 안에 들어오거나 더 이상 이동할 블록이 없을 때까지 Iteration을 반복한다.
5. 클러스터당 Balancer는 **동시에 1개만 실행**되도록 HDFS 상의 **`/system/balancer.id`** 파일을 락(Lock)으로 사용한다.

---

## 3. 실행 방법 및 주요 옵션

### 1) 실행 전 대역폭(Bandwidth) 조절 (필수)
Balancer의 기본 대역폭(`dfs.datanode.balance.bandwidthPerSec`)은 Hadoop 2 기준 1MB/s, Hadoop 3 기준 10MB/s로 매우 낮다. 반대로 너무 높게 잡으면 서비스 네트워크와 디스크 I/O를 잠식하므로 **운영 트래픽을 보며 동적으로 조절**한다.

```bash
# DataNode 재시작 없이 동적으로 밸런싱 대역폭 변경 (예: 100MB/s = 104857600 bytes/s)
hdfs dfsadmin -setBalancerBandwidth 104857600
```

* 동시 이동 스레드 수는 `hdfs-site.xml`의 `dfs.datanode.balance.max.concurrent.moves` (기본값 `50`)로 제어한다.

### 2) Balancer 실행 명령어

```bash
# Hadoop 3.x 권장 (백그라운드 데몬으로 실행, 편차 임계값 5% 설정)
hdfs --daemon start balancer -threshold 5

# 포그라운드 실행 (테스트 또는 tmux/nohup 환경)
hdfs balancer -threshold 5

# Hadoop 2.x 구버전 스크립트
start-balancer.sh -threshold 5
```

### 주요 옵션 정리

| 옵션 | 설명 | 예시 |
| :--- | :--- | :--- |
| `-threshold <n>` | 평균 사용률 대비 허용 편차(`%`, 기본 `10`) | `-threshold 5` |
| `-policy <datanode\|blockpool>` | 균형 기준 단위 (일반적으로 `datanode`, Federation 환경에서 `blockpool`) | `-policy datanode` |
| `-include [-f <file> \| <hosts>]` | 밸런싱 대상에 포함할 DataNode 지정 | `-include dn01,dn02` |
| `-exclude [-f <file> \| <hosts>]` | 밸런싱에서 제외할 DataNode 지정 | `-exclude dn09` |
| `-source [-f <file> \| <hosts>]` | 블록을 빼낼 출발지(Source) 노드만 제한 | `-source dn01,dn02` |
| `-idleiterations <n>` | 이동 블록이 없는 Iteration이 `n`번 연속되면 자동 종료 (기본 `5`) | `-idleiterations 3` |

### 3) 진행 상태 확인

```bash
# 1. DataNode별 디스크 사용률(DFS Used%) 편차 확인
hdfs dfsadmin -report | grep -E "Hostname|DFS Used%"

# 2. Balancer 실행 로그 모니터링
tail -f $HADOOP_LOG_DIR/hadoop-*-balancer-*.log
```

로그의 각 Iteration마다 `Bytes Already Moved`(누적 이동량), `Bytes Left To Move`(남은 이동량), `Bytes Being Moved`(현재 이동 중)를 확인해 추이를 파악한다.

---

## 4. 중단 방법 (정상 중단 vs 강제 중단)

### 정상 중단 (권장)

```bash
# Hadoop 3.x
hdfs --daemon stop balancer

# Hadoop 2.x
stop-balancer.sh

# 포그라운드 실행 중이거나 PID로 종료할 때 (반드시 SIGTERM 사용)
kill -15 <BALANCER_PID>
```

정상 종료(`SIGTERM`) 신호를 받으면 Balancer가 종료 훅을 실행해 HDFS의 **`/system/balancer.id`** 락 파일을 깨끗하게 지우고 내려간다.

### 강제 중단 (`kill -9`) — 최후의 수단
`kill -9 <BALANCER_PID>`로 강제 종료하면 종료 훅이 실행되지 않아 `/system/balancer.id` 파일이 남을 수 있으므로 가급적 피한다.

---

## 5. 중단할 때 발생할 수 있는 문제점 (관점별 정리)

운영 중 배치 피크 타임이 겹치거나 네트워크 부하가 치솟아 Balancer를 중단해야 할 때, 어떤 일이 벌어지는지 관점별로 정리한다.

### 1) 데이터 안전성 관점: 데이터 유실·손상은 발생하지 않는다

* Balancer는 대상 DataNode로 **블록 복사가 완전히 성공하고 NameNode에 반영된 뒤에만 원본을 삭제**한다.
* 작업 도중 프로세스를 강제로 죽이더라도 복사 중이던 임시 블록만 취소될 뿐, 기존 블록과 복제 계수는 그대로 보존된다.

### 2) 재실행·운영 관점: `/system/balancer.id` 락 파일 잔류

* `kill -9`, OOM Killer, 서버 전원 차단 등 비정상 종료 시 HDFS의 `/system/balancer.id` 파일이 삭제되지 않고 남는다.
* 이후 Balancer를 다시 실행하면 **`Another Balancer is running.. Exiting ...`** 에러를 내며 시작되지 않는다.
* **조치 방법**: 실제로 실행 중인 Balancer 프로세스가 없는지 확인한 뒤 락 파일을 직접 삭제한다.

```bash
# 1. 실행 중인 Balancer 프로세스 부재 확인
ps -ef | grep -i org.apache.hadoop.hdfs.server.balancer.Balancer

# 2. 잔류 락 파일 확인 및 삭제
hdfs dfs -ls /system/balancer.id
hdfs dfs -rm /system/balancer.id
```

### 3) 네트워크·디스크 I/O 관점: 중단 직후 부하가 바로 0이 되지 않는다

* Balancer 프로세스가 종료되더라도, **이미 DataNode 간에 시작된 블록 전송(In-flight move)은 해당 블록 복사가 끝날 때까지 잠시 유지**된다.
* 따라서 중단 직후 수 초~수십 초간은 네트워크·디스크 I/O가 남아 있을 수 있다.

### 4) 클러스터 상태 관점: 불균형 잔존 및 일시적 Over-replicated 블록

* 중단 시점까지의 이동 결과만 반영되므로 클러스터는 부분적으로만 균형이 맞춰진 상태로 남는다.
* 복사가 끝난 직후 원본 삭제 전에 중단된 극소수 블록이 일시적으로 설정된 복제 계수보다 많아(`Over-replicated`)질 수 있으나, NameNode가 백그라운드에서 자동으로 초과 복제본을 정리하므로 수동 복구는 필요 없다.

### 5) 실무 운영 팁: 중단보다 '동적 대역폭 조절'을 먼저 고려하라

* 서비스 피크 타임에 Balancer 때문에 Spark·Hive·Tez 잡이 느려졌을 때, 무조건 프로세스를 내리기 전에 `hdfs dfsadmin -setBalancerBandwidth`로 대역폭만 낮춰 두는 것도 방법이다.
* 주간 피크에는 중단하고 야간/주말에만 돌리는 스케줄 운영을 한다면 반드시 **`hdfs --daemon stop balancer`**(정상 종료)를 사용해 `/system/balancer.id` 락 파일이 꼬이지 않게 관리한다.

---

## 6. 관련 문서

* [NameNode HA 구성](NameNode_HA.md)
* [네트워크 RX 에러로 인한 성능 저하](Tez_Job_Slowness_Network_RX.md)
