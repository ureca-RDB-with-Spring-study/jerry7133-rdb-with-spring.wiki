### ACID

ACID는 하나의 메커니즘이 아닙니다. 이는 각각 다른 방식으로 구현되는 네 가지 별개의 보장입니다.

#### 원자성

**What it means:** 트랜잭션은 전부 커밋되거나 아무런 흔적도 남기지 않습니다. 만약 10줄을 썼는데 7줄에서 에러가 난다면 1-7줄도 전부 사라져야 합니다.

**How it is implemented:**

*Undo log 방식(InnoDB):*
- 어떤 줄을 수정하기 전에 기존 값들을 undo log에 적습니다.
- 만약 트랜잭션이 취소되면(에러 혹은 명시적 롤백), undo log가 기존 값들을 복원하기 위해 반대 순서로 진행됩니다.
- 커밋된 트랜잭션은 그들의 undo log를 가비지 컬렉션에 넣습니다.

*WAL + no-steal / force 방식(conceptual):*
- **No-steal** — 변경된(uncommitted) 페이지들은 절대 디스크에 적히지 않습니다; 충돌은 흔적들을 자동으로 남기지 않습니다
- **Force** — 모든 변경된 페이지들은 커밋 시점에 적힙니다; 즉시 내구성이 보장됩니다.
- 순수 no-steal/force 방식은 실사용하기엔 너무 느립니다; 실제 시스템들은 steal/no-force를 undo+redo logs와 함께 사용합니다.

*PostgreSQL 방식(MVCC-based):*
- 새로운 버전의 행은 바로 힙에 저장됩니다(steal).
- 각 행의 버전 `xmin` 및 `xmax` 트랜잭션 아이디는 가시성을 결정합니다.
- 중단된 트랜잭션의 행은 아예 표시되지 않습니다(읽기 작업에 대한 실행 취소가 필요하지 않음). `VACUUM`은 공간을 되찾습니다.

**원자성이 보장하지 않는 것:**
- 원자성은 두 개의 트랜잭션이 서로 성공하지만 논리적으로 맞지 않는 데이터를 만드는 걸 방지하지 않습니다 - 이건 일관성과 격리가 담당하는 부분입니다.
- 트랜잭션이 빠르게 동작하는 걸 보장하지 않습니다.

#### 일관성

**What it means:** 모든 트랜잭션은 데이터베이스를 하나의 유효한 상태에서 다른 유효한 상태로 전환시킵니다. 유효성은 제약 조건(PK, FK, UNIQUE, CHECK, NOT NULL) 및 애플리케이션이 인코딩하는 모든 불변 조건에 의해 정의됩니다.
**The subtle point:** 일관성은 부분적으로는 db의 일이고 부분적으로는 어플리케이션의 일입니다.

- DB는 구조적 제약 조건을 강제로 적용합니다(FK 위반은 거부되고, NOT NULL은 자동으로 적용됩니다).
- 어플리케이션 레벨에서 불변 조건(계좌 잔액은 음수가 될 수 없다, 모든 원장 항목의 합계는 0이여야 한다)은 개발자의 책임입니다 - DB는 CHECK 제약 조건이나 트리거로 인코딩하지 않는 이상 알 수가 없습니다.

**일관성 vs. CAP 일관성:**
이 둘은 같은 단어지만 완전히 다른 개념입니다:
- ACID Consistency = 데이터베이스는 트랜잭션 후 정의된 제약 조건을 충족합니다.
- CAP Consistency = 분산 시스템에서는 모든 노드가 주어진 키에 대해 동일한(가장 최근의) 값을 반환합니다(선형화 가능성).

CAP Consistency은 제약 조건 강제 적용이 아니라 복제 최신성에 관한 것입니다.

**일관성을 깨는 것들:**
- 제약조건을 우회하는 어플리케이션 버그(외래 키 검사를 건너뛰는 원시 SQL 작성)
- `DEFER CONSTRAINTS` — PostgreSQL은 외래 키 검사를 트랜잭션 마지막으로 미룰 수 있습니다 - 유효하지만 위험함
- 하위 시스템에 미치는 영향을 고려하지 않고 제약 조건을 제거하는 스키마 마이그레이션

#### 격리

**What it means:** 동시에 실행되는 트랜잭션은 마치 순차적으로 실행되는 것처럼 행동합니다. 어떤 트랜잭션도 다른 트랜잭션의 중간 상태를 볼 수 없습니다.

**Why it matters:** 격리가 없다면 두 개의 동시에 일어난 `UPDATE account SET balance = balance - 100 WHERE id = 1` 작업이 둘 다 `balance = 1000`을 읽고, `900`으로 계산하고, `900`을 적을 수 있습니다 — 두 개의 작업 중 하나를 완전히 잃어버립니다.

**격리 스펙트럼:**

완전 직렬화는 정확하지만 속도가 느립니다. 실제 데이터베이스는 다양한 방식을 제공합니다:

```
Weakest                                    Strongest
    ├── READ UNCOMMITTED                      │
    ├── READ COMMITTED      ← most systems    │
    ├── REPEATABLE READ     ← MySQL default   │
    ├── SNAPSHOT ISOLATION  ← PostgreSQL SI   │
    └── SERIALIZABLE        ← PostgreSQL SSI  │
Strongest                                  Weakest
       performance                    cost →
```

**각 단계의 이상 현상:**

*Dirty read:* 다른 트랜잭션의 커밋되지 않아서 롤백 가능성이 있는 데이터를 읽을 수 있습니다.
```
T1: UPDATE orders SET status = 'shipped' WHERE id = 1  -- not committed yet
T2: SELECT status FROM orders WHERE id = 1  -- sees 'shipped' (dirty!)
T1: ROLLBACK  -- status never actually changed
T2: made a decision based on data that never existed
```
방지 방법: READ COMMITTED and above.

*Non-repeatable read:* 한 트랜잭션에서 같은 행을 두 번 읽었을 때 다른 값이 나올 수 있습니다.
```
T1: SELECT balance FROM accounts WHERE id = 1  -- reads 1000
T2: UPDATE accounts SET balance = 500 WHERE id = 1; COMMIT
T1: SELECT balance FROM accounts WHERE id = 1  -- reads 500 ← different!
```
방지 방법: REPEATABLE READ and above.

*Phantom read:* 같은 범위 쿼리를 날렸을 때 다른 행 수를 결과로 받을 수 있습니다.
```
T1: SELECT COUNT(*) FROM orders WHERE status = 'pending'  -- returns 5
T2: INSERT INTO orders (status) VALUES ('pending'); COMMIT
T1: SELECT COUNT(*) FROM orders WHERE status = 'pending'  -- returns 6 ← phantom!
```
방지 방법: SERIALIZABLE (and Snapshot Isolation for most cases).

*Write skew:* 두 개의 트랜잭션이 각각 겹치는 데이터를 읽고 겹치지 않는 데이터를 적어서 불변 조건을 위반합니다.
```
-- Invariant: at least one doctor must be on call
T1: SELECT COUNT(*) FROM oncall WHERE shift = 'night'  -- sees 2
T2: SELECT COUNT(*) FROM oncall WHERE shift = 'night'  -- sees 2
T1: DELETE FROM oncall WHERE doctor_id = 1 AND shift = 'night'  -- ok, 1 left
T2: DELETE FROM oncall WHERE doctor_id = 2 AND shift = 'night'  -- ok, 1 left (T2 thinks)
-- Both commit; 0 doctors on call — invariant violated!
```
방지 방법: SERIALIZABLE only (Snapshot Isolation does NOT prevent write skew).

*Lost update:*
```
T1: x = read(account)  -- reads 100
T2: x = read(account)  -- reads 100
T1: write(account, x + 50)  -- writes 150
T2: write(account, x + 30)  -- writes 130 (T1's update is lost!)
```
방지 방법: REPEATABLE READ (detects and aborts one transaction), or by `SELECT FOR UPDATE`.

**격리의 구현 방법:**

*락 기반 동시성 제어:*
- 읽기 공유 락(S); 쓰기 배타 락(X)
- Two-Phase Locking(2PL): 잠금 해제 전에 모든 잠금 획득
- Strict 2PL(most real systems): 커밋/중단 시에만 모든 잠금 해제
- 문제: 읽기가 쓰기를 막을 수 있음 - 반대도 가능; 높은 경합

*MVCC(Multi-Version Concurrency Control):*
- 쓰기는 기존 행을 덮어쓰는게 아닌 새로운 행 버전을 생성합니다.
- 읽기는 트랜잭션(혹은 문장)의 시작 시점에 DB의 스냅샷을 바라봅니다.
- 읽기는 절대 쓰기를 막지 않습니다. 쓰기도 절대 읽기를 막지 않습니다.
- PostgreSQL, Oracle, MySQL InnoDB, SQL Server에서 쓰입니다(snapshot isolation enabled).
- 비용: 여러 행 저장 공간 및 가비지 컬렉션 오버헤드

*Serializable Snapshot Isolation(SSI):* (PostgreSQL SERIALIZABLE)
- MVCC snapshots(읽기는 잠금하지 않습니다)와 함께 사용됩니다.
- 트랜잭션 간의 읽기/쓰기 종속성을 추적합니다.
- 실행을 직렬화할 수 없게 만드는 "위험한 구조"(의존성 그래프의 순환)를 감지합니다.
- 해당 주기에서 하나의 트랜잭션(의존성이 더 적은 트랜잭션)을 중단합니다.
- 스냅샷 격리 방식 대비 약 10~20%의 오버헤드 발생; 락 기반 직렬화 방식보다 훨씬 우수함

#### 지속성

**What it means:** DB가 `COMMIT`을 적용하면 데이터는 영구적입니다. 파워 다운, 커널 충돌, 메모리 킬러 등이 커밋 직후에 실행되더라도 데이터 유실을 일으킬 수 없습니다.

**How it is implemented:**

*Write-Ahead Logging(WAL):*
1. 데이터 페이지를 수정하기 전에 WAL 버퍼에 수정 기록(로그 항목)을 적습니다.
2. 커밋 시점에 WAL 버퍼를 디스크에 적습니다(`fsync` or `fdatasync`).
3. 클라이언트에 성공을 리턴합니다.
4. 나중에 (비동기적으로) 수정된 데이터 페이지를 플러시합니다.

충돌 시 회복 과정:
1. WAL에서 가장 최근의 유효한 체크포인트를 찾습니다.
2. WAL 레코드를 순방향으로 재생(재실행)하여 데이터 페이지에 반영되지 않은 모든 커밋된 변경 사항을 재구성합니다.
3. 충돌 발생 당시 진행 중이던 모든 트랜잭션을 (실행 취소 로그를 사용하여) 롤백합니다.

*fsync가 보장하는 것:*
- `fsync()`는 운영체제에게 쓰기 캐시를 물리적 저장 장치에 플러시하도록 지시합니다.
- 저장 장치는 쓰기 작업이 안정적인 저장소(SSD의 경우 DRAM → NAND 플래시 셀, HDD의 경우 쓰기 캐시 → 디스크 플래터)에 수행되고 있음을 확인합니다.
- 엔터프라이즈 컨트롤러의 배터리 백업 쓰기 캐시(BBWC)는 전원 공급이 중단되더라도 작동하므로 물리적 쓰기 전에 안전하게 승인을 처리할 수 있습니다.
- `innodb_flush_log_at_trx_commit = 0` 또는 `synchronous_commit = off`로 설정하면 내구성을 희생하는 대신 지연 시간이 발생합니다. 즉, 시스템 충돌 시 커밋이 손실될 수 있습니다.

*그룹 커밋:*
- 커밋할 때마다 WAL을 플러시하는 것은 비용이 많이 듭니다. 각 `fsync` 작업은 1~10ms가 소요될 수 있습니다.
- 그룹 커밋은 여러 동시 트랜잭션의 WAL 레코드를 단일 `fsync`로 일괄 처리합니다.
- PostgreSQL: `commit_delay` / `commit_siblings` 매개변수
- InnoDB: MySQL 5.6부터는 이 작업을 자동으로 수행합니다.
- 쓰기 동시 접속량이 많은 환경에서 I/O 부하를 획기적으로 줄여줍니다.

*지속성 vs 성능:*
```
synchronous_commit = on      → full durability, ~1-10ms commit latency (default)
synchronous_commit = remote_write → survive local crash, not remote crash
synchronous_commit = local   → survive local crash, replicas async
synchronous_commit = off     → data loss risk on crash, but ~< 1ms commit
```

---

### `@Transactional`

커넥션을 열고, 트랜잭션을 시작하고, 커밋하고, 에러가 생겼을 때 롤백하기 위해 예외 처리를 하는 코드들을 직접 JDBC 코드로 적는 것은 엄청나게 번거로운 일입니다. 스프링 부트의 `@Transactional`는 **AOP(Aspect-Oriented Programming)** 라는 디자인 패턴을 사용해서 이런 코드들을 안 보이게 해줍니다.

`@Transactional`을 `CustomerService` 안에 있는 메서드 위에 붙인다면 Spring은 단순히 그 코드를 실행하는 것이 아닙니다. 스프링은 service를 **Proxy**(런타임에 스프링이 생성하는 히든 클래스) 안에 감쌉니다.

**Proxy가 뒤에서 하는 작업들:**

``` Java
// What you write:
@Transactional
public void createCustomer(CustomerDto dto) {
    customerMapper.save(dto);
    orderMapper.createInitialOrder(dto.getId());
}

// What Spring actually executes (Simplified):
public void createCustomerProxy(CustomerDto dto) {
    Connection connection = dataSource.getConnection();
    connection.setAutoCommit(false); // 1. Start Transaction
    
    try {
        targetService.createCustomer(dto); // 2. Run your code
        connection.commit();               // 3. Commit if successful (Durability)
    } catch (RuntimeException e) {
        connection.rollback();             // 4. Roll back on error (Atomicity)
        throw e;
    } finally {
        connection.close();
    }
}
```

#### The Two Biggest `@Transactional` "Gotchas"

**1. "자기 소환" 함정** 
`@Transactional`이 함수 호출을 가로채기 위해 히든 프록시 클래스에 의존하고 있어서 클래스 외부에서 함수가 호출 되었을 때만 작동합니다(Controller가 Service를 호출할 때). 만약 `CustomerService` 안에 같은 `CustomerService` 안에 있는 `@Transactional` 메서드를 호출하는 비트랜잭션 메서드가 있다면, 프록시는 완전히 우회 돼서 트랜잭션이 작동하지 않습니다!

**2. 검사 예외 트랩**
기본적으로 스프링은 `NullPointerException` 이나 `RuntimeException` 같은 _Unchecked Exception_ 과 같은 검사되지 않은 예외(Unchecked Exception)가 발생할 경우에만 롤백을 트리거합니다. 만약 코드에서 `IOException`이나 `SQLException`과 같은 검사 예외(Checked Exception)가 발생하면, Spring은 이를 복구 가능한 비즈니스 오류로 간주하고 예외를 포착한 후 **트랜잭션을 그대로 커밋합니다!**

- _수정:_ 모든 에러에서 항상 롤백을 하고싶다면 `@Transactional(rollbackFor = Exception.class)`을 쓰세요!!

---

만약 `@Transactional` 메서드 안에서 다시 `@Transactional` 메서드를 호출하면 어떻게 될까요?

이 때는 **Transaction Propagation**에 의해서 처리됩니다. 어떻게 처리되는지 한 번 알아보죠

### 1. 기본: `Propagation.REQUIRED`

만약 아무 것도 없이 `@Transactional` 쓴다면 스프링은 기본으로 `REQUIRED`로 설정합니다.

- **규칙:** "만약 트랜잭션이 이미 있다면 거기 안으로 들어갈게요. 없다면 하나 만들겠습니다."
    
- **현실:** 외부 메서드와 내부 메서드가 같은 물리 커넥션을 사용하고 같은 `commit()` 혹은 `rollback()` 커맨드를 사용합니다.
    
- **위험:** 만약 내부 메서드가 예외를 던진다면 전체의 트랜잭션을 롤백합니다. 외부 메서드가 `try-catch`를 사용하여 예외 처리를 하더라도 외부 메서드는 커밋에 실패합니다.

### 2. 독립 행동: `Propagation.REQUIRES_NEW`

이것은 강제로 완전히 새롭고 독립적인 트랜잭션을 만들게 합니다.

- **규칙:** "트랜잭션이 이미 있던 없던 상관 없습니다. 일단 있던 거는 멈추고 새로 하나 만들고 나의 트랜잭션이 끝날때까지 다시 시작하면 안됩니다."
    
- **실제로 어떻게 동작하나:** 스프링은 실제로 커넥션 풀(HikariCP 등)에 가서 분리된 두 번째 커넥션을 가져오고, 새로운 트랜잭션을 거기서 생성합니다. 처음의 트랜잭션은 말 그대로 잠에 듭니다(정지됨).
    
- **강점:** 물리적으로 두 개의 커넥션이기 때문에 내부 트랜잭션은 외부 트랜잭션에 완전히 독립적으로 커밋 혹은 롤백을 할 수 있습니다.

**현실 시나리오오:**

`CheckoutService`는 주문을 처리하는 서비스입니다. 만약 결제가 실패한다면, 주문 생성을 롤백하고 싶지만, 고객 응대를 위해 `audit_logs` 테이블에 결제 실패한 기록을 저장해야합니다.

``` Java
@Transactional // Outer Transaction (Tx A)
public void processCheckout(OrderDto order) {
    try {
        paymentService.chargeCard(order); // Might throw an error
        orderMapper.save(order);
    } catch (PaymentFailedException e) {
        // If we get here, Tx A is going to roll back.
        // We call a REQUIRES_NEW method to safely log the error!
        auditLogService.logError(order.getId(), e.getMessage()); 
    }
}

// Inside AuditLogService:
@Transactional(propagation = Propagation.REQUIRES_NEW) // Inner Transaction (Tx B)
public void logError(int orderId, String error) {
    auditMapper.saveLog(orderId, error);
    // This will commit perfectly, even though Tx A is rolling back!
}
```

### 3. 선택 해제: `Propagation.NOT_SUPPORTED`

가끔은 무겁고 읽기 전용 작업을 트랜잭션 메서드 안에서 사용해야 할 때가 있지만, 그 때 동안 데이터베이스 트랜잭션 락을 계속 잡고 있지 않기를 원할 수 있습니다.

- **규칙:** "현재 트랜잭션을 일시정지하고, 내 코드를 아무 트랜잭션 없이 실행하고, 그리고 기존의 트랜잭션을 시작합니다."
    
- **실제로 어떻게 동작하나:** 스프링이 현재의 커넥션을 정지시킵니다. 내부 메서드는 auto-commit 모드를 사용해서 실행됩니다(모든 sql문이 즉시 커밋됨). 다 끝난다면 기존의 트랜잭션이 깨어납니다.

---

### Transaction Lifecycle

```sql
BEGIN;                          -- start transaction (also START TRANSACTION)
  UPDATE accounts SET balance = balance - 100 WHERE id = 1;
  UPDATE accounts SET balance = balance + 100 WHERE id = 2;
  -- Both updates or neither; they are atomic
COMMIT;                         -- make permanent

-- Or on error:
ROLLBACK;                       -- undo everything since BEGIN

-- Savepoints: partial rollback
BEGIN;
  INSERT INTO orders ...;
  SAVEPOINT after_order;
    INSERT INTO order_items ...;  -- might fail
  ROLLBACK TO SAVEPOINT after_order;  -- undo only order_items
  INSERT INTO order_items ...;  -- retry
COMMIT;
```

**Autocommit:** 대부분의 sql 클라이언트나 orm에서는 begin을 명시적으로 써주지 않으면 각 문이 각자의 트랜잭션을 가지고 있습니다(autocommit = on). 이 뜻은 여러 문이 결합된 작업이 있을 때 실패가 일어나면 DB를 반만 업데이트 할 수 있다는 뜻입니다. 따라서 원자성이 필요한 여러 문장이 있는 작업의 경우에는 항상 명시적 트랜잭션을 사용해 주어야 합니다.

### 주요 동시성 이상 현상(Anomalies)

- **Dirty Read:** 다른 트랜잭션이 커밋하지 않은 임시 데이터를 읽어오는 현상.
- **Non-repeatable Read:** 한 트랜잭션 내에서 같은 데이터를 두 번 읽었는데 그사이 다른 트랜잭션이 값을 수정/커밋하여 두 결과가 다르게 나오는 현상.
- **Phantom Read:** 한 트랜잭션 내에서 같은 조건으로 데이터를 조회했는데 다른 트랜잭션이 데이터를 삽입하여 안 보이던 유령(Phantom) 행이 나타나는 현상.
- **Write Skew:** 두 트랜잭션이 같은 데이터를 읽고 서로 다른 데이터를 수정할 때 발생하는 논리적 불일치.(예: 당직 의사 1명 유지 규칙 위반)
- **Lost Update:** 두 트랜잭션이 동시에 같은 데이터를 수정하여 한쪽의 수정 사항이 덮어씌워져 날아가는 현상.

### 트랜잭션 격리 수준(Isolation Levels)

#### **READ UNCOMMITTED**

- Dirty Read를 허용합니다.


#### READ COMMITTED (PostgreSQL default)

- 각 문장은 문장이 시작될 때까지 커밋 된 데이터들의 스냅샷을 보게 됩니다.
- 같은 트랜잭션의 두 개의 select 문은 만약 경쟁 상태의 트랜잭션에서 커밋된 다른 데이터를 볼 수도 있습니다(non-repeatable read가 가능합니다).
- dirty read를 예방합니다(절대 커밋 되지 않은 데이터를 보지 않습니다).
- 가장 많이 쓰이는 단계입니다; 동시성과 안전성의 균형이 잘 잡혀 있습니다.

#### REPEATABLE READ (MySQL InnoDB default)

- 각 트랜잭션은 트랜잭션이 시작할 시점의 데이터 스냅샷을 바라보게 됩니다(문장이 아닙니다).
- 동일한 트랜잭션 내에서 같은 쿼리 재사용은 항상 같은 결과를 보여줍니다.
- PostgreSQL에서는 이 레벨에서도 phantom read를 방지합니다(PostgreSQL의 MVCC 스냅샷에는 범위 잠금이 암묵적으로 포함되어 있기 때문입니다).
- MySQL에서는 이론적으로 phantom read가 일어날 수 있지만 실질적으로는 gap lock에 의해서 방지됩니다.

#### SERIALIZABLE (PostgreSQL SSI)

 - 가장 엄격한 수준
How SSI works:
1. 트랜잭션이 MVCC 스냅샷과 동시에 일어납니다(reader가 writer를 막지 않습니다).
2. The system tracks:
   - **읽기-쓰기 충돌**: T1은 T2가 나중에 수정한 내용을 읽었습니다.
   - **쓰기-읽기 충돌**: T2는 T1이 T2가 시작하기 전에 수정했던 내용을 읽었습니다.
1. 종속성 순환이 감지되면(직렬화 할 수 없는 실행을 나타냄), 트랜잭션이 다음 메시지와 함께 중단됩니다. `ERROR: could not serialize access due to read/write dependencies among transactions`
2. 어플리케이션은 중단된 트랜잭션을 다시 실행해야 합니다.

SSI는 정합성이 중요한 코드에서 안전하고 실용적입니다. 성능은 스냅샷 격리랑 비교해서 러프하게 10-20% 정도 오버헤드가 발생합니다.

### Locking

#### Lock Modes in PostgreSQL

```
ACCESS SHARE          -- taken by SELECT; compatible with all except ACCESS EXCLUSIVE
ROW SHARE             -- taken by SELECT FOR UPDATE/SHARE
ROW EXCLUSIVE         -- taken by INSERT, UPDATE, DELETE
SHARE UPDATE EXCLUSIVE-- taken by VACUUM, ANALYZE, CREATE INDEX CONCURRENTLY
SHARE                 -- taken by CREATE INDEX (non-concurrent)
SHARE ROW EXCLUSIVE   -- rarely used
EXCLUSIVE             -- rarely used
ACCESS EXCLUSIVE      -- taken by DROP, TRUNCATE, ALTER TABLE; blocks everything
```

**Lock compatibility matrix (X = incompatible / blocks):**

|                  | AS  | RS  | RE  | SUE | S   | SRE | E   | AE  |
| ---------------- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACCESS SHARE     |     |     |     |     |     |     |     | X   |
| ROW SHARE        |     |     |     |     |     |     | X   | X   |
| ROW EXCLUSIVE    |     |     |     | X   | X   | X   | X   | X   |
| ACCESS EXCLUSIVE | X   | X   | X   | X   | X   | X   | X   | X   |

중요: `ACCESS EXCLUSIVE`(`ALTER TABLE`, `DROP`, `TRUNCATE`)는 `SELECT` 문도 차단합니다. 이게 왜 자주 참조되는 테이블에서 DDL을 주의 깊게 사용해야 하는지 답이 됩니다.(순간 타임아웃 / 재시도 로직).

#### SELECT FOR UPDATE / FOR SHARE

```sql
-- FOR UPDATE: 업데이트를 위해 해당 행을 독점적으로 잠급니다.(다른 트랜잭션이 수정이나 잠글 수 없습니다.)
SELECT * FROM orders WHERE id = 42 FOR UPDATE;

-- FOR SHARE: 읽기 전용 공유 잠금을 겁니다. 다른 읽기 작업이 락을 걸 수 있습니다.(배타 락 X)
SELECT * FROM orders WHERE id = 42 FOR SHARE;

-- 기다리지 않고 바로 건너뜁니다(큐 작업에 유용)
SELECT * FROM jobs WHERE status = 'pending'
ORDER BY created_at
LIMIT 1
FOR UPDATE SKIP LOCKED;

-- 잠긴 행을 만나면 바로 실패합니다(기다리지 않음)
SELECT * FROM orders WHERE id = 42 FOR UPDATE NOWAIT;
```

**`SKIP LOCKED` for reliable job queues:**
```sql
-- Worker 프로세스: 원자적으로 작업 실행
BEGIN;
  SELECT id, payload FROM jobs
  WHERE status = 'pending'
  ORDER BY priority DESC, created_at ASC
  LIMIT 1
  FOR UPDATE SKIP LOCKED;  -- 잠겨 있는 작업은 그냥 건너 뜀

  UPDATE jobs SET status = 'processing', started_at = NOW() WHERE id = :id;
COMMIT;
-- 병렬 워커들이 동시적으로 작업을 진행할 수 있음
```
