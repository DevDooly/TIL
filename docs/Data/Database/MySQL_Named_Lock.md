# MySQL 네임드 락 (Named Lock) 동작 원리와 실무 주의사항

**MySQL 네임드 락(Named Lock)**은 테이블이나 특정 행(Row)에 거는 InnoDB 락이 아니라, **사용자가 지정한 임의의 문자열(이름)에 대해 MySQL 서버 메모리에 거는 애플리케이션 레벨 분산 락(User-Level Lock)**이다.

별도의 Redis나 ZooKeeper를 구축하지 않고도 이미 사용 중인 MySQL만으로 다중 서버 환경의 동시성을 제어할 수 있어, 중소 규모 트래픽의 분산 락이나 배치 중복 실행 방지에 자주 활용된다.

---

## 1. 동작 원리와 주요 함수

네임드 락은 MySQL 서버의 메타데이터 락(Metadata Lock, MDL) 서브시스템을 통해 관리되며, **트랜잭션 단위가 아니라 세션(커넥션) 단위로 소유**된다.

* 트랜잭션이 `COMMIT`되거나 `ROLLBACK`되어도 **락은 자동으로 풀리지 않는다.**
* 명시적으로 `RELEASE_LOCK()`을 호출하거나, **해당 DB 커넥션이 완전히 종료될 때** 비로소 해제된다.

### 주요 SQL 함수

```sql
-- 1. 'order:1001' 이름으로 락 획득 시도 (최대 5초 대기)
SELECT GET_LOCK('order:1001', 5);

-- 2. 락 점유 여부 확인 (비어 있으면 1, 사용 중이면 0)
SELECT IS_FREE_LOCK('order:1001');

-- 3. 락을 소유한 세션의 Connection ID 조회 (없으면 NULL)
SELECT IS_USED_LOCK('order:1001');

-- 4. 락 해제
SELECT RELEASE_LOCK('order:1001');

-- 5. 현재 세션이 잡은 모든 네임드 락 일괄 해제 (MySQL 5.7.5+)
SELECT RELEASE_ALL_LOCKS();
```

### 반환값 정리

| 함수 | `1` | `0` | `NULL` |
| :--- | :--- | :--- | :--- |
| `GET_LOCK(name, timeout)` | 락 획득 성공 | 지정한 `timeout`(초) 내 획득 실패 | 오류 발생 (이름 길이 초과, 메모리 부족, 세션 강제 종료 등) |
| `RELEASE_LOCK(name)` | 정상 해제 완료 | 현재 세션이 소유한 락이 아님 (다른 세션 소유) | 해당 이름의 락 자체가 존재하지 않음 |

> [!NOTE]
> **MySQL 5.7.5+ 재진입(Re-entrant) 및 이름 규칙**
>
> * 한 세션이 여러 개의 서로 다른 이름 락을 동시에 소유할 수 있다.
> * 같은 세션이 이미 잡은 이름으로 `GET_LOCK()`을 다시 호출하면 카운트가 증가하며 성공(`1`)한다. 이 경우 잡은 횟수만큼 `RELEASE_LOCK()`을 호출해야 락이 완전히 풀린다.
> * 락 이름은 **최대 64자**로 제한되며, **대소문자를 구분하지 않는다**(`'Order:1'`과 `'order:1'`은 같은 락).

---

## 2. 언제 사용하는가?

### 1) Redis 없이 다중 서버 분산 락이 필요할 때
인프라에 Redis를 추가로 운영하기 부담스럽고, 초당 요청 수(TPS)가 아주 높지 않은 도메인(정산, 쿠폰 발급, 예약 확정 등)에서 여러 애플리케이션 서버의 동시 요청을 직렬화할 때 적합하다.

### 2) 비관적 락(`SELECT ... FOR UPDATE`)으로 잡기 어려운 대상을 보호할 때

* **아직 행(Row)이 없는 데이터의 중복 생성 방지**: 예) 사용자별 최초 1회 이벤트 참여, 멱등성(Idempotency) 키 최초 등록
* **여러 테이블에 걸친 복합 작업 직렬화**: 테이블마다 행 락을 걸면 데드락 위험이 커질 때, 상위 도메인 키(`user:42:settlement`) 하나로 진입 자체를 줄 세울 수 있다.
* **외부 API 호출이 포함된 임계 영역**: DB 행 락을 오래 잡으면 InnoDB 락 대기·인덱스 경합이 심해지지만, 네임드 락은 특정 테이블을 잠그지 않는다.

### 3) 다중 인스턴스 배치·스케줄러 중복 실행 방지
여러 대의 서버에 동일한 `@Scheduled` 작업이 떠 있을 때 `timeout`을 **`0`**으로 주면, 락을 먼저 잡은 1대만 즉시 실행하고 나머지는 대기 없이 건너뛰도록 구현할 수 있다.

```sql
-- 대기 시간 0초: 이미 다른 서버가 실행 중이면 즉시 0 반환 후 종료
SELECT GET_LOCK('batch:daily_settlement', 0);
```

### 락 전략별 비교

| 구분 | 비관적 락 (`FOR UPDATE`) | MySQL 네임드 락 (`GET_LOCK`) | Redis 분산 락 (Redisson) |
| :--- | :--- | :--- | :--- |
| **잠금 대상** | 테이블의 특정 행(Row) / 인덱스 | 임의의 문자열 이름 | Redis Key |
| **해제 시점** | 트랜잭션 `COMMIT`/`ROLLBACK` 시 자동 | `RELEASE_LOCK()` 또는 커넥션 종료 | `unlock()` 또는 TTL 만료 |
| **추가 인프라** | 없음 | 없음 | Redis 필요 |
| **적합한 트래픽** | 중~고 (단일 행 경합) | 저~중 (배치, 정산, 저빈도 분산 락) | 고 (선착순 이벤트, 대규모 동시성) |
| **핵심 위험** | 데드락, 락 대기 타임아웃 | **커넥션 풀 고갈**, 커넥션 누수 | Redis 장애 시 가용성, 네트워크 분단 |

---

## 3. 사용 시 반드시 주의해야 할 점

MySQL 네임드 락은 개념은 단순하지만, **커넥션 풀(HikariCP)과 Spring `@Transactional`을 함께 쓸 때 치명적인 장애로 이어지기 쉬운 함정**이 많다.

### 1) 비즈니스용 커넥션 풀과 반드시 분리해야 한다 (커넥션 풀 데드락)
네임드 락을 잡는 커넥션과 실제 비즈니스 쿼리를 실행하는 커넥션이 **같은 커넥션 풀(예: HikariCP 10개)**을 공유하면 **커넥션 풀 고갈 데드락**이 발생할 수 있다.

* 스레드 10개가 동시에 들어와 각각 커넥션 1개씩 잡고 `GET_LOCK`을 시도한다.
* 1개는 락을 얻고, 나머지 9개는 `GET_LOCK` 대기 상태로 커넥션을 점유한다.
* 락을 얻은 1개 스레드가 내부 `@Transactional(propagation = REQUIRES_NEW)`로 비즈니스 로직용 커넥션을 추가로 요청하지만, 풀에 남은 커넥션이 `0`이라 무한 대기에 빠진다.
* **해결**: **네임드 락 전용 `DataSource`(별도 커넥션 풀)**를 비즈니스용 `DataSource`와 물리적으로 분리한다.

### 2) 락 해제보다 트랜잭션 커밋이 먼저 끝나야 한다
트랜잭션 안에서 `GET_LOCK`과 `RELEASE_LOCK`을 같이 호출하면, **`RELEASE_LOCK`이 실행된 직후 아직 `COMMIT`되기 전에 다음 스레드가 락을 획득해 커밋 전 데이터(이전 재고 등)를 읽는 정합성 오류**가 발생한다.

```mermaid
sequenceDiagram
    participant T1 as 스레드 A
    participant Lock as 락 전용 커넥션
    participant DB as 비즈니스 트랜잭션
    participant T2 as 스레드 B

    T1->>Lock: 1. GET_LOCK('stock:1', 5) 획득
    T1->>DB: 2. 트랜잭션 시작 & 재고 차감
    T1->>DB: 3. COMMIT 완료 (반드시 해제 전!)
    T1->>Lock: 4. finally: RELEASE_LOCK('stock:1')
    T2->>Lock: 5. GET_LOCK('stock:1', 5) 획득 (최신 커밋 데이터 보장)
```

* **해결**: 락을 제어하는 퍼사드(Facade) 계층을 트랜잭션 바깥에 두고, **`락 획득 → 트랜잭션 시작 및 커밋 → finally에서 락 해제`** 순서를 강제한다.

### 3) 획득과 해제는 반드시 '동일한 물리 커넥션'에서 실행해야 한다
Spring Data JPA Repository에 `@Query(value = "SELECT GET_LOCK(...)", nativeQuery = true)` 형태로 네임드 락 메서드를 만들어 트랜잭션 없이 호출하면, **`GET_LOCK`과 `RELEASE_LOCK`이 서로 다른 커넥션을 빌려 실행되면서 락이 풀리지 않는다(`RELEASE_LOCK`이 `0` 반환).**

또한 예외가 발생해 `RELEASE_LOCK()`을 호출하지 못한 채 커넥션이 풀로 돌아가면, 그 커넥션이 닫힐 때까지 **좀비 락(Zombie Lock)**으로 남는다.

* **해결**: `try (Connection conn = lockDataSource.getConnection())`처럼 **하나의 `Connection` 객체를 직접 유지한 상태에서 `try ... finally`로 `RELEASE_LOCK()`을 호출**한다.

### 4) MySQL 부하 및 단일 장애점(SPOF) 주의
`GET_LOCK` 대기 중인 스레드는 DB 커넥션을 계속 물고 있다. 초당 수백~수천 건이 몰리는 선착순 트래픽에 네임드 락을 쓰면 MySQL `max_connections`가 금방 바닥나 서비스 전체 장애로 번진다. 트래픽이 큰 구간은 Redis 분산 락으로 옮겨야 한다.

### 5) Replication / 클러스터 환경에서는 Primary 노드 고정 필수
네임드 락은 단일 MySQL 서버 메모리에만 존재하며 바이너리 로그로 복제되지 않는다.

* Read/Write 분리 환경이라면 반드시 **Primary(Writer) 노드**로 라우팅해야 한다.
* **Galera Cluster, MySQL Group Replication(Multi-Primary)**처럼 쓰기 노드가 여러 개인 환경에서는 노드 간 네임드 락이 공유되지 않으므로 사용할 수 없다.

### 6) 락 이름 규칙과 타임아웃 설정

* 락 이름이 64자를 넘지 않도록 `domain:resource:id`처럼 짧고 명확한 접두사를 붙인다.
* `timeout`을 음수(무한 대기)로 두면 장애 시 스레드가 영원히 묶이므로, 반드시 **명시적인 초 단위 타임아웃(예: 3~5초)**을 지정하고 `0` 반환 시 재시도 또는 실패 응답을 처리한다.

---

## 4. Spring Boot + JDBC 올바른 구현 패턴

비즈니스 트랜잭션과 커넥션 풀을 분리해 안전하게 사용하는 최소 템플릿이다.

```java
public class NamedLockExecutor {

    private final DataSource lockDataSource; // 비즈니스 DataSource와 분리된 락 전용 풀

    public NamedLockExecutor(DataSource lockDataSource) {
        this.lockDataSource = lockDataSource;
    }

    public <T> T executeWithLock(String lockName, int timeoutSeconds, Supplier<T> action) {
        try (Connection conn = lockDataSource.getConnection()) {
            acquireLock(conn, lockName, timeoutSeconds);
            try {
                // action 내부에서 비즈니스 @Transactional 실행 및 커밋 완료
                return action.get();
            } finally {
                releaseLock(conn, lockName);
            }
        } catch (SQLException e) {
            throw new IllegalStateException("네임드 락 처리 중 DB 오류 발생: " + lockName, e);
        }
    }

    private void acquireLock(Connection conn, String lockName, int timeoutSeconds) throws SQLException {
        try (PreparedStatement ps = conn.prepareStatement("SELECT GET_LOCK(?, ?)")) {
            ps.setString(1, lockName);
            ps.setInt(2, timeoutSeconds);
            try (ResultSet rs = ps.executeQuery()) {
                if (!rs.next() || rs.getInt(1) != 1) {
                    throw new IllegalStateException("네임드 락 획득 실패 (timeout): " + lockName);
                }
            }
        }
    }

    private void releaseLock(Connection conn, String lockName) throws SQLException {
        try (PreparedStatement ps = conn.prepareStatement("SELECT RELEASE_LOCK(?)")) {
            ps.setString(1, lockName);
            ps.executeQuery();
        }
    }
}
```

---

## 5. 관련 문서

* [Locking Strategy (비관적 락 vs 낙관적 락)](Locking_Strategy.md)
* [Redis](Redis.md)
