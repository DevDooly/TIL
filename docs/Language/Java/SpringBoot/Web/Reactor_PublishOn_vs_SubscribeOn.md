# Project Reactor (Spring WebFlux): Mono의 `publishOn` vs `subscribeOn`

`Mono`는 Java 표준 API가 아니라 **Project Reactor(`reactor-core`)**에서 제공하는 리액티브 타입(`0..1`개 데이터 방출)이며, **Spring WebFlux**의 핵심 기반이다.

`publishOn`과 `subscribeOn`은 모두 리액티브 스트림이 실행될 스레드 풀(`Scheduler`)을 지정·전환하는 연산자지만, **신호의 방향과 체인 내 위치 규칙**이 다르다.

---

## 1. 핵심 차이 요약

| 구분 | `subscribeOn(Scheduler)` | `publishOn(Scheduler)` |
| :--- | :--- | :--- |
| **제어 대상** | **스트림 구독 및 소스(Source) 실행 스레드** (Upstream 포함 전체) | **호출된 지점 이후(Downstream) 연산자 실행 스레드** |
| **신호 방향** | 구독 신호(`subscribe`)가 **아래 → 위**로 전파될 때 적용 | 데이터 신호(`onNext`/`onError`/`onComplete`)가 **위 → 아래**로 흐를 때 적용 |
| **체인 내 위치** | **위치와 무관**하게 체인 맨 위 소스 실행 스레드에 영향 | **위치에 민감** — 선언된 줄 바로 아래 연산자부터 스레드 변경 |
| **여러 번 호출 시** | **가장 위(소스에 가장 가까운) `subscribeOn`**이 최종 소스 스레드를 결정 | **만날 때마다** 그 아래쪽 스레드가 새 스케줄러로 계속 전환됨 |
| **주 사용처** | 블로킹 I/O 소스(JDBC, 파일 읽기 등)를 `boundedElastic` 스레드에서 시작할 때 | 논블로킹 응답을 받은 뒤 무거운 연산이나 후처리만 별도 스레드 풀로 넘길 때 |

---

## 2. 동작 방식 (구독은 위로, 데이터는 아래로)

Reactor 체인은 **구독(`subscribe`)은 아래에서 위로 전파**되고, **데이터 방출(`onNext`)은 위에서 아래로 흐른다.**

```mermaid
flowchart TB
    subgraph Flow["Mono 실행 체인 (위: Source → 아래: Subscriber)"]
        S["1. Mono.fromCallable(blockingDbQuery)\n[boundedElastic 스레드에서 실행]"]
        M1["2. map(step1)\n[boundedElastic 스레드]"]
        PO["3. publishOn(Schedulers.parallel())\n--- 여기서부터 아래쪽 스레드 전환 ---"]
        M2["4. map(step2)\n[parallel 스레드]"]
        SO["5. subscribeOn(Schedulers.boundedElastic())\n(구독 시점 스레드를 맨 위 Source까지 전파)"]
        SUB["6. subscribe()\n[parallel 스레드에서 결과 수신]"]
    end

    S --> M1 --> PO --> M2 --> SO --> SUB
```

* `subscribeOn`이 5번 줄(아래쪽)에 있어도 구독 신호가 1번 `fromCallable`까지 거슬러 올라가므로 **1번 소스와 2번 `map`이 `boundedElastic` 스레드에서 실행**된다.
* 3번 `publishOn(parallel)`을 통과하는 순간 스레드가 바뀌어 **4번 `map`과 6번 `subscribe` 콜백은 `parallel` 스레드에서 실행**된다.

---

## 3. 코드 예제로 보는 동작 차이

### 1) `publishOn`만 사용한 경우
`publishOn` 이전은 `subscribe()`를 호출한 스레드(`main`)에서 돌고, `publishOn` 이후부터 지정한 스케줄러로 전환된다.

```java
Mono.fromCallable(() -> {
        log("1. Source"); // [main]
        return "hello";
    })
    .map(v -> {
        log("2. Before publishOn"); // [main]
        return v.toUpperCase();
    })
    .publishOn(Schedulers.boundedElastic())
    .map(v -> {
        log("3. After 1st publishOn"); // [boundedElastic-1]
        return v + "!";
    })
    .publishOn(Schedulers.parallel())
    .subscribe(v -> log("4. Subscribe: " + v)); // [parallel-1]
```

### 2) `subscribeOn`을 여러 번 사용한 경우
`subscribeOn`이 여러 개 있어도 **소스에 가장 가까운(맨 위의) `subscribeOn`**이 데이터 생성과 이후 흐름의 스레드를 결정한다.

```java
Mono.fromCallable(() -> {
        log("1. Source"); // [boundedElastic-1] ← 소스에 가장 가까운 첫 번째 subscribeOn 승리
        return "data";
    })
    .subscribeOn(Schedulers.boundedElastic())
    .map(v -> {
        log("2. Map"); // [boundedElastic-1]
        return v;
    })
    .subscribeOn(Schedulers.parallel()) // 아래쪽 subscribeOn은 위쪽을 덮어쓰지 못함
    .subscribe(v -> log("3. Subscribe")); // [boundedElastic-1]
```

### 3) 실무 표준 조합 (`subscribeOn` + `publishOn`)
Spring WebFlux(Netty Event Loop) 환경에서 불가피하게 블로킹 DB(JDBC)를 호출한 뒤, CPU 연산을 분리하는 패턴이다.

```java
public Mono<OrderSummary> getOrderSummary(long orderId) {
    return Mono.fromCallable(() -> blockingJdbcRepository.findById(orderId))
        .subscribeOn(Schedulers.boundedElastic()) // 블로킹 JDBC 호출을 전용 탄력 스레드 풀로 격리
        .publishOn(Schedulers.parallel())         // 이후 CPU 집약적 변환·집계는 parallel 풀에서 처리
        .map(this::calculateSummary);
}
```

---

## 4. 실무에서 자주 하는 실수 3가지

1. **`Mono.just(blockingCall())`에 `subscribeOn`을 붙이는 실수**
   * `Mono.just(repo.findById(id))`는 체인을 조립(Assembly)하는 시점에 이미 **호출 스레드(Netty Event Loop 등)에서 `repo.findById(id)`를 즉시 실행**한다. 그 뒤에 `.subscribeOn(Schedulers.boundedElastic())`을 붙여도 블로킹은 이미 끝난 뒤다.
   * 반드시 **`Mono.fromCallable(() -> repo.findById(id))`** 또는 **`Mono.defer(...)`**로 실행을 구독 시점까지 지연시켜야 `subscribeOn`이 정상 동작한다.
2. **블로킹 I/O에 `Schedulers.parallel()`을 사용하는 실수**
   * `Schedulers.parallel()`은 CPU 코어 수만큼만 고정된 스레드를 가지므로 CPU 연산 전용이다. JDBC·파일 I/O·동기 HTTP 호출 같은 블로킹 작업은 반드시 **`Schedulers.boundedElastic()`**을 사용해야 한다.
3. **`WebClient` 등 논블로킹 소스에 불필요한 `subscribeOn`을 붙이는 실수**
   * `WebClient`, `R2DBC`, `Reactive Redis`처럼 자체적으로 논블로킹 I/O 스레드(Netty Event Loop)에서 응답을 방출하는 소스는 응답 시점에 자신의 스레드로 전환된다. 이런 소스에 `subscribeOn`을 붙여도 응답 이후 연산은 Netty I/O 스레드에서 실행되므로, 응답 후 스레드를 바꾸려면 `subscribeOn`이 아니라 **`publishOn`**을 써야 한다.

---

## 5. 관련 문서

* [Spring WebFlux (Reactive Stack)](SpringWebFlux.md)
* [Tomcat vs Netty 상세 비교](../Tomcat_vs_Netty.md)
* [Netty 환경에서 Blocking 코드/라이브러리를 찾는 방법](../Finding_Blocking_Operations.md)
