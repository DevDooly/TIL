# 모의 카나리 (Synthetic Canary Monitoring)

**모의 카나리(Synthetic Canary)**는 실제 사용자가 서비스를 이용하기 전에 **가상의 사용자 시나리오를 주기적으로 자동 실행해 API·웹 서비스의 장애나 응답 지연을 먼저 감지하는 모니터링 기법**이다. AWS에서는 **Amazon CloudWatch Synthetics Canary**로 제공하며, 흔히 **합성 모니터링(Synthetic Monitoring)**의 대표 구현체로 쓰인다.

이름은 과거 탄광에서 유독가스를 사람보다 먼저 감지하기 위해 데려가던 새인 **카나리아(Canary)**에서 유래했다.

---

## 1. 동작 구조와 핵심 기능

단순한 `HTTP 200` 헬스체크(Ping)는 서버 프로세스가 떠 있는지만 확인할 뿐, 로그인 API 오류나 프론트엔드 렌더링 실패 같은 실제 사용자 장애를 잡지 못한다. 모의 카나리는 외부 관점에서 실제 사용자 흐름 전체를 주기적으로 검증한다.

```mermaid
flowchart LR
    Scheduler["스케줄러\n(1분 ~ 5분 주기)"] --> Runner["모의 카나리 실행기\n(Playwright / Puppeteer / Selenium)"]
    Runner -->|"1. 로그인 → 조회 → 결제 API 호출"| Service["운영 서비스\n(DNS · CDN · LB · API · DB)"]
    Service -->|"2. 응답 코드 · 지연 시간 · DOM 결과"| Runner
    Runner -->|"3-A. 정상 지표 기록"| Metrics[("메트릭 저장소\n(CloudWatch / Prometheus)")]
    Runner -->|"3-B. 실패 시 증적 저장"| Artifacts[("실패 아티팩트\n(스크린샷 · HAR · 콘솔 로그)")]
    Metrics -->|"임계치 초과 / 실패"| Alert["알람 발송\n(Slack · PagerDuty · 자동 롤백)"]
```

* **사용자 여정 재현**: Node.js(Playwright/Puppeteer)나 Python(Selenium) 스크립트로 로그인, 검색, API 호출, 화면 렌더링까지 실제 트랜잭션을 순서대로 수행한다.
* **무트래픽 구간 감시**: 새벽 시간대처럼 실제 유저 트래픽이 없어 APM 지표가 조용한 시간에도 장애를 즉시 감지한다.
* **실패 증적 자동 수집**: 오류 발생 시점의 화면 스크린샷, 네트워크 요청/응답 기록(HAR), 브라우저 콘솔 로그를 S3 같은 저장소에 남겨 원인 파악 시간을 줄인다.
* **안전한 카나리 업데이트 (모의 실행 / Dry Run)**: AWS CloudWatch Synthetics 등에서는 운영 중인 카나리 스크립트나 런타임 버전을 변경할 때 프로덕션 모니터링에 바로 반영하지 않고, **모의 실행(Dry Run)**으로 문법 오류와 의존성 호환성을 먼저 검증하는 기능을 제공한다.

---

## 2. 카나리 배포 · 트래픽 미러링과의 차이

실무에서 "카나리"라는 용어는 **상시 모니터링**과 **배포 전략** 양쪽에서 모두 쓰이므로 역할을 구분해 이해해야 한다.

| 구분 | 모의 카나리 (Synthetic Canary) | 카나리 배포 (Canary Deployment) | 트래픽 미러링 (Shadow Testing) |
| :--- | :--- | :--- | :--- |
| **목적** | **24시간 장애·성능 감시 (모니터링)** | **신규 버전 점진적 출시 (배포 전략)** | **실트래픽 복제로 신규 버전 무영향 검증** |
| **트래픽 출처** | 가상(모의) 스크립트가 주기적으로 생성 | **실제 사용자 트래픽**의 일부(예: 1% → 10%) | 실제 요청을 복제(Mirror)하되 응답은 폐기 |
| **사용 시점** | 평시 상시 운영 | 새 버전 릴리스 시점 | 카나리 배포 직전 사전 검증 단계 |
| **대표 도구** | AWS CloudWatch Synthetics, Datadog Synthetics, Grafana k6 | [Argo Rollouts](ArgoCD/Examples.md), Istio, Nginx | Istio Traffic Mirroring, Envoy, GoReplay |

---

## 3. 실무 활용 시나리오와 주의사항

### 효과가 큰 활용 사례

1. **외부 네트워크 경로 검증**: 내부 Pod 헬스체크는 정상이지만 DNS 레코드 오류, 방화벽 차단, CDN 캐시 이상, TLS 인증서 만료로 외부 사용자가 접속하지 못하는 장애를 잡아낸다.
2. **카나리 배포 자동 롤백 트리거**: 새 버전을 5%만 배포한 상태에서 모의 카나리 스크립트가 핵심 API 오류를 감지하면 배포 파이프라인이 자동으로 이전 버전으로 롤백하도록 연결한다.
3. **핵심 SLA 지표 추적**: 결제·인증 같은 핵심 경로의 응답 시간(Latency)과 가용률(Availability)을 일정한 기준선으로 장기 추적한다.

### 운영 시 주의사항

* **테스트 데이터 오염 방지**: 모의 카나리가 생성·결제 같은 쓰기(Write) API를 호출할 때는 전용 테스트 계정과 격리된 테넌트를 사용하거나, 시나리오 마지막에 생성한 데이터를 정리(Cleanup)해야 운영 지표와 DB가 오염되지 않는다.
* **호출 주기와 비용 균형**: 헤드리스 브라우저(Playwright 등)를 1분마다 실행하면 단순 API 호출보다 컴퓨팅 비용이 높다. 단순 엔드포인트 생존 확인은 경량 HTTP 카나리로 두고, 브라우저 렌더링 검증은 5~10분 주기로 분리하는 편이 효율적이다.

---

## 4. 관련 문서

* [ArgoCD 실전 사용 예시 (Argo Rollouts 카나리 배포)](ArgoCD/Examples.md)
* [고가용성 (High Availability, HA)](../ComputerScience/Architecture/High_Availability.md)
* [fsGroup·SGID와 Java readiness 초기화 (격리 카나리 검증 사례)](../Troubleshooting/FsGroup_Setgid_Java_Readiness.md)
