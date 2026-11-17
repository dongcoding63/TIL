# 01. ORM

---

## 0. 개요

### ORM이란?

- ORM(Object-Relational Mapping, 객체 관계 매핑) : Java 객체와 관계형 데이터베이스 테이블을 서로 자동으로 변환해주는 기술
- 처음 등장한 곳 : [만들면서 배우는 클린 아키텍처 - 02. 계층의 문제점](../../books/만들면서-배우는-클린-아키텍처/02-계층의-문제점.md)

---

## 1. 왜 필요할까? : 객체-관계 불일치

- 객체와 테이블은 데이터를 표현하는 방식이 다르다.

| | Java 객체 | DB 테이블 |
|---|---|---|
| 연관 관계 | `order.getMember()` 참조 | `member_id` 외래 키 + JOIN |
| 상속 | `extends` | 개념 없음 |
| 같은지 비교 | `==`, `equals()` | 기본 키 값 |

### ORM이 없을 때 (JDBC)

- SQL을 직접 쓰고, 결과를 객체로 직접 옮겨 담아야 한다.
- 연관된 객체(member 등)는 쿼리를 또 날려서 직접 채워야 한다.

```java
public Order findOrder(Connection conn, Long orderId) throws SQLException {
    String sql = "SELECT id, status, member_id FROM orders WHERE id = ?";
    PreparedStatement ps = conn.prepareStatement(sql);
    ps.setLong(1, orderId);
    ResultSet rs = ps.executeQuery();
    rs.next();
    return new Order(rs.getLong("id"), rs.getString("status"));
}
```

### ORM을 쓸 때 (JPA)

- 클래스에 매핑 정보만 적어두면 SQL은 ORM이 만들어준다.

```java
@Entity
@Table(name = "orders")
public class Order {
    @Id @GeneratedValue
    private Long id;

    @Enumerated(EnumType.STRING)
    private OrderStatus status;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "member_id")
    private Member member;
}

Order order = orderRepository.findById(orderId).orElseThrow();
```

---

## 2. Java / Spring의 ORM

- JPA(Jakarta Persistence API) : ORM의 표준 명세(인터페이스)
- Hibernate : JPA의 구현체, Spring Boot의 기본값
- Spring Data JPA : JPA를 한 번 더 감싼 것, `JpaRepository` 인터페이스만 만들면 CRUD를 자동으로 제공
- MyBatis : SQL은 직접 쓰고 결과만 객체에 매핑하는 SQL 매퍼 -> 엄밀히는 ORM이 아니다

---

## 3. ORM의 핵심 기능

### 영속성 컨텍스트 (1차 캐시)

- 트랜잭션 안에서 조회한 엔티티를 메모리에 보관한다.
- 같은 id로 다시 조회하면 DB가 아니라 캐시에서 돌려준다.

### 변경 감지 (Dirty Checking)

- 엔티티의 필드만 바꾸면 트랜잭션이 끝날 때 ORM이 알아서 `UPDATE`를 날린다.

```java
@Transactional
public void cancel(Long orderId) {
    Order order = orderRepository.findById(orderId).orElseThrow();
    order.cancel(); // save() 호출 없이도 UPDATE 실행
}
```

#### 동작 원리 : 스냅샷 비교

1. 엔티티가 영속성 컨텍스트에 들어올 때(조회 또는 저장) 그 순간의 상태를 복사해 스냅샷으로 보관한다.
2. 플러시 시점에 현재 엔티티와 스냅샷을 필드 단위로 비교한다. (플러시가 언제 일어나는지는 아래 [플러시](#플러시-flush) 참고)
3. 달라진 엔티티가 있으면 `UPDATE` SQL을 만들어 쓰기 지연 SQL 저장소에 쌓는다.
4. 쌓인 SQL을 DB에 보낸다. 커밋 시점이었다면 이어서 트랜잭션을 커밋한다.

#### 변경 감지가 동작하는 조건

- 영속성 컨텍스트가 관리하는 영속 상태 엔티티에만 동작한다.
  - `new`로 직접 만든 객체(비영속)나 영속성 컨텍스트에서 떨어져 나온 객체(준영속)는 바꿔도 감지되지 않는다.
- 트랜잭션 안이어야 한다. 트랜잭션이 없으면 커밋도 플러시도 일어나지 않아 `UPDATE`가 나가지 않는다.

```java
// @Transactional 없음
public void cancelWithoutTx(Long orderId) {
    Order order = orderRepository.findById(orderId).orElseThrow();
    order.cancel(); // 커밋할 트랜잭션이 없으므로 UPDATE가 나가지 않는다
}
```

#### UPDATE 쿼리의 모양

- 기본적으로 바뀐 필드만이 아니라 엔티티의 모든 컬럼을 `UPDATE`한다.
  - 쿼리 모양이 항상 같아서 미리 만들어 두고 재사용할 수 있기 때문이다.
- 바뀐 컬럼만 `UPDATE`하고 싶으면 Hibernate의 `@DynamicUpdate`를 붙인다. 컬럼이 아주 많은 테이블에서 쓴다.

#### 변경 감지 vs `save()` (병합)

- 이미 영속 상태인 엔티티는 `save()`를 부를 필요가 없다.
- 준영속 엔티티를 `save()`하면 내부적으로 `merge()`가 호출되어, 넘긴 객체의 모든 필드로 DB 값을 덮어쓴다.
  - 값을 채우지 않은 필드는 `null`로 덮어써질 수 있다.
- 그래서 수정은 "조회 -> 필드 변경 -> 변경 감지" 흐름이 권장된다.

#### 읽기 전용 트랜잭션

- `@Transactional(readOnly = true)`를 붙이면 플러시를 하지 않고, Hibernate는 스냅샷도 만들지 않는다.
- 비교할 일이 없어 조회 성능이 좋아지고, 실수로 필드를 바꿔도 DB에 반영되지 않는다.

#### 주의할 점

- `save()` 없이도 `UPDATE`가 나가므로, 트랜잭션 안에서 의도치 않게 필드를 바꾸면 그대로 DB에 반영된다.
- 4절에서 도메인 서비스가 신경 써야 한다고 한 "변경 감지로 `UPDATE`가 언제 나가는지"가 이 부분이다.

### 플러시 (Flush)

- 영속성 컨텍스트에 쌓인 변경을 실제 SQL로 DB에 반영하는 것
- 클린 아키텍처 2장의 "캐시 플러싱"이 이것이다.
- 플러시가 일어나는 시점
  - 트랜잭션 커밋 직전
  - JPQL 쿼리 실행 직전 (쿼리 결과에 아직 반영 안 된 변경이 빠지지 않도록)
  - `em.flush()`를 직접 호출할 때

### 즉시 로딩 vs 지연 로딩

- 즉시 로딩(`EAGER`) : `Order`를 조회할 때 `Member`도 JOIN해서 함께 가져온다.
- 지연 로딩(`LAZY`) : `Member`는 프록시(가짜 객체)로 두었다가 실제로 사용할 때 쿼리를 날린다.
- 지연 로딩은 영속성 컨텍스트가 열려 있을 때만 동작한다. 컨텍스트가 닫힌 뒤 접근하면 `LazyInitializationException`이 발생한다. (Spring Boot는 OSIV가 기본으로 켜져 있어 컨트롤러에서도 동작한다)

---

## 4. ORM과 데이터베이스 중심 설계

- ORM 자체가 나쁜 것은 아니다. 문제는 JPA 엔티티를 그대로 도메인 모델로 쓸 때 생긴다.

```java
@Entity                                // 영속성 관심사
@Table(name = "orders")                // 영속성 관심사
public class Order {
    @ManyToOne(fetch = FetchType.LAZY) // 영속성 관심사
    private Member member;

    public void cancel() {             // 비즈니스 규칙
        if (status == OrderStatus.SHIPPED) throw new IllegalStateException();
        this.status = OrderStatus.CANCELED;
    }
}
```

- 한 클래스에 테이블 구조와 비즈니스 규칙이 섞인다 -> "어떤 행동이 필요한가"보다 "테이블이 어떻게 생겼나"를 먼저 생각하게 된다.
- 도메인 서비스가 비즈니스와 상관없는 일까지 신경 써야 한다.
  - `@Transactional` 범위, `LAZY` / `EAGER` 선택, 변경 감지로 `UPDATE`가 언제 나가는지 등
- 테이블 컬럼을 바꾸면 도메인 클래스가 바뀌고, 도메인을 바꾸려 해도 테이블 매핑이 발목을 잡는다.

> ORM은 객체와 테이블 사이의 변환을 대신해주는 편리한 도구지만, 엔티티를 도메인 모델로 그대로 쓰면 도메인이 데이터베이스에 묶인다.

### 해결 방향 (클린 아키텍처 뒷부분에서 다룰 내용)

