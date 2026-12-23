# RabbitMQ Fanout Exchange, Kafka 대비 장단점, 그리고 메시지 유실 방지

RabbitMQ는 AMQP 기반의 대표적인 메시지 브로커다. 이 문서는 브로드캐스트 패턴에 쓰이는 **Fanout Exchange의 동작 방식**, **Apache Kafka와 비교했을 때의 장단점**, 그리고 실무에서 가장 자주 언급되는 **RabbitMQ의 메시지 유실 원인과 구간별 방지 전략**을 정리한다.

---

## 1. RabbitMQ Fanout Exchange란?

RabbitMQ에서 Producer는 메시지를 Queue에 직접 넣지 않고 **Exchange**로 보낸다. Exchange는 타입(`Direct`, `Topic`, `Headers`, `Fanout`)에 따라 메시지를 어떤 Queue로 보낼지 결정한다.

**Fanout Exchange**는 그중 가장 단순한 브로드캐스트(Broadcast) 방식이다.

* **Routing Key를 완전히 무시**한다.
* 해당 Exchange에 **바인딩(Binding)된 모든 Queue로 동일한 메시지를 복제해 전달**한다.

```mermaid
flowchart LR
    P["Producer<br/>(주문 완료 이벤트 발행)"] --> E["Fanout Exchange<br/>(order.created.fanout)"]
    E --> Q1["Queue A (이메일 발송)"]
    E --> Q2["Queue B (알림톡 발송)"]
    E --> Q3["Queue C (정산·통계 적재)"]
```

### 주요 활용 사례

* **이벤트 브로드캐스트(Pub/Sub)**: 주문 완료, 회원 탈퇴, 설정 변경처럼 하나의 이벤트를 여러 독립 서비스가 동시에 받아 각자 처리해야 할 때.
* **실시간 알림·캐시 무효화**: 여러 애플리케이션 인스턴스마다 전용 임시 Queue를 Fanout Exchange에 바인딩해 로컬 캐시 갱신 신호를 전파할 때.

### Fanout 사용 시 특징

* 바인딩된 Queue가 하나도 없는 상태에서 메시지를 발행하면 브로커가 메시지를 즉시 버린다.
* 기본 Queue 기준으로는 **구독(바인딩) 시점 이후에 발행된 메시지**만 받는다. 뒤늦게 붙은 서비스가 과거 메시지를 처음부터 다시 읽는(Replay) 기능은 제공하지 않는다.

---

## 2. Kafka 대비 RabbitMQ의 장점과 단점

| 비교 항목 | RabbitMQ | Apache Kafka |
| :--- | :--- | :--- |
| **핵심 모델** | 스마트 브로커 · 덤 컨슈머 (Queue 기반) | 덤 브로커 · 스마트 컨슈머 (분산 로그 기반) |
| **라우팅** | Exchange(`Direct`/`Topic`/`Fanout`/`Headers`)로 브로커 단 정교한 분기 | Topic/Partition 단위 단순 구조 |
| **메시지 수명** | 소비(`ACK`) 완료 시 즉시 삭제 (기본 Queue) | 설정된 보존 기간(Retention) 동안 디스크 보관 · 재처리 가능 |
| **처리량(Throughput)** | 수만 TPS 수준 (안전 옵션 켤수록 감소) | 수십만~수백만 TPS (순차 디스크 I/O · Zero-Copy) |
| **개별 메시지 제어** | 개별 `ACK`/`NACK`, 우선순위 큐, DLX 재시도 용이 | 파티션 오프셋 단위 커밋 (개별 메시지 재처리 번거로움) |

### RabbitMQ의 장점

1. **강력하고 유연한 라우팅**: Exchange와 Binding 조합만으로 조건별 분기, 브로드캐스트(Fanout), 패턴 매칭(Topic)을 애플리케이션 코드 변경 없이 브로커에서 처리한다.
2. **낮은 지연 시간과 세밀한 개별 메시지 제어**: 메시지 하나마다 `ACK` / `NACK` / `Reject`가 가능해, 실패한 특정 건만 DLX(Dead Letter Exchange)로 격리하거나 우선순위 큐(Priority Queue)·지연 큐(TTL + DLX)를 구현하기 좋다.
3. **작업 큐(Work Queue) 패턴에 최적화**: 하나의 큐에 여러 워커 컨슈머를 붙여 `prefetch` 설정으로 부하를 고르게 나누기 쉽다.
4. **낮은 초기 운영 부담**: 기본 제공되는 Management Web UI가 직관적이며, 중소 규모 트래픽에서는 Kafka 클러스터보다 구축·운영이 단순하다.

### RabbitMQ의 단점

1. **대용량 스트리밍 처리량 한계**: 브로커가 라우팅·상태·ACK를 모두 추적하므로 초당 수십만 건 이상의 대용량 이벤트 파이프라인에서는 Kafka에 비해 성능이 크게 떨어진다.
2. **과거 메시지 재처리(Replay) 불가 (기본 Queue)**: 컨슈머가 `ACK`한 메시지는 큐에서 삭제되므로 장애 복구 시 "어제 오후 2시 데이터부터 다시 소비" 같은 작업이 불가능하다. *(RabbitMQ 3.9+의 `Streams` 큐 타입을 쓰면 로그 기반 재처리가 가능하지만, 일반 Classic/Quorum Queue와는 용도가 다르다.)*
3. **큐 적체 시 급격한 성능 저하**: 컨슈머 장애로 큐에 메시지가 수백만 건 쌓이면 메모리 압박과 디스크 페이징이 발생해 브로커 전체 응답이 느려진다.
4. **엄격한 순서 보장 제약**: 하나의 큐에 컨슈머가 여러 개 붙으면 병렬 소비 과정에서 처리 순서가 뒤바뀐다. 순서를 지키려면 단일 컨슈머나 `Single Active Consumer`로 제한해야 해 병렬성이 떨어진다.

---

## 3. RabbitMQ의 메시지 유실 가능성과 방지 전략

**"RabbitMQ는 메시지 유실 가능성이 있다"**는 말은 사실이다. 특히 **기본 설정 그대로 사용하면 `Producer → Broker → Consumer` 3개 구간 모두에서 유실이 발생할 수 있다.**

```mermaid
flowchart LR
    P["Producer"] -->|"① 전송 실패 / 라우팅 누락"| B["RabbitMQ Broker"]
    B -->|"② 재시작 / 노드 장애"| B
    B -->|"③ autoAck 후 처리 중 크래시"| C["Consumer"]
```

### 구간별 유실 원인과 해결책

| 유실 구간 | 발생 원인 | 방지 대책 |
| :--- | :--- | :--- |
| **① Producer → Broker** | 기본 `basicPublish`는 전송 결과를 기다리지 않아 네트워크 단절 시 실패를 모름. 또한 Exchange에 매칭되는 Queue가 없으면 조용히 폐기됨 | **Publisher Confirms** 활성화 + **`mandatory=true` (Return Callback)** 또는 **Alternate Exchange(AE)** 설정 |
| **② Broker 내부** | 기본 Queue(`durable=false`)·메시지(`delivery_mode=1`)는 메모리에만 저장되어 브로커 재시작 시 소실. 디스크 영속화(`delivery_mode=2`)를 켜도 `fsync` 직전 크래시나 구형 Classic Mirrored Queue의 네트워크 분단(Split-brain) 시 유실 가능 | **Queue `durable=true`** + **Message `delivery_mode=2`(Persistent)** 적용 + 프로덕션 고가용성에는 Raft 합의 기반 **Quorum Queue** 사용 |
| **③ Broker → Consumer** | `autoAck=true`일 때 브로커가 메시지를 보내자마자 삭제하므로, 컨슈머가 로직 처리 도중 예외·OOM으로 죽으면 메시지 소실 | **`autoAck=false` (Manual ACK)** 설정 후 비즈니스 처리 완료 시점에 `basicAck` 호출. 실패 건은 `basicNack(requeue=false)` + **DLX(Dead Letter Exchange)**로 격리 |

### 실무 적용 시 핵심 체크포인트

1. **Classic Mirrored Queue 대신 Quorum Queue 사용**:
   * 과거 RabbitMQ에서 유실 이슈가 가장 많이 보고된 원인 중 하나가 Classic Mirrored Queue의 비동기 복제와 Split-brain이었다.
   * RabbitMQ 3.8+부터 도입된 **Quorum Queue**(RabbitMQ 4.0에서는 Classic Mirrored Queue 완전 제거)는 Raft 합의 알고리즘으로 과반수 노드에 복제된 뒤 Confirm을 내려주므로 브로커 노드 장애 시 유실 위험을 크게 줄인다.
2. **안전성과 성능의 트레이드오프**:
   * Publisher Confirms + Persistent + Quorum Queue + Manual ACK를 모두 켜면 유실 가능성은 극도로 낮아지지만, 디스크 `fsync`와 노드 간 합의 비용 때문에 처리량이 눈에 띄게 줄어든다.
   * 로그·단순 알림처럼 일부 유실이 허용되는 트래픽과 결제·주문처럼 절대 유실되면 안 되는 트래픽의 큐 정책을 분리하는 것이 좋다.
3. **최소 한 번 전달(At-least-once)과 컨슈머 멱등성**:
   * 위 안전장치를 모두 켜면 유실 대신 **중복 전달**이 발생할 수 있다(예: 컨슈머가 DB 저장 후 `basicAck`를 보내기 직전 네트워크가 끊기면 브로커가 재전달).
   * 따라서 컨슈머는 동일한 메시지 ID가 두 번 들어와도 결과가 같도록 **멱등성(Idempotency)**을 반드시 보장해야 한다.

---

## 4. 관련 문서

* [RabbitMQ vs Kafka](RabbitMQ%20그리고%20Kafka.md)
* [AMQP](AMQP.md)
* [Kafka Dead Letter Queue (DLQ)](Kafka/Kafka_DLQ_Guide.md)
