## 서브쿼리

### 1. Scalar Subquery (단일 밸류)

스칼라 서브쿼리는 가장 단순한 형태입니다. 스칼라는 수학에서 단일 차원의 값입니다. SQL에서는 스칼라 서브쿼리가 정확히 한 row, 한 column만 반환하는 쿼리입니다.

만약 해당하는 행이 없다면, null을 반환합니다. 만약 한 행보다 많은 row나 column을 반환하면 db는 런타임 에러를 뱉습니다.


**어디에 쓰나요:** 일반적으로 `WHERE` 절에서 필터용으로 사용하거나 `SELECT` 절에서 계산된 값으로 나타낼 때 사용합니다.

**예시:** 평균 가격보다 큰 모든 상품을 찾고 싶습니다.

``` SQL
SELECT product_id, name, price 
FROM products 
WHERE price > (
    SELECT AVG(price) FROM products -- This is the Scalar Subquery
);
```

**옵티마이저가 어떻게 처리할까요:**

이 서브쿼리는 상관 관계가 없기 때문에(아우터 쿼리에 의존하지 않습니다) 옵티마이저가 효율적으로 작성해줍니다.

1. 이너 서브쿼리를 가장 우선 한 번만 실행합니다.
2. 평균 가격을 계산합니다.
3. 메모리에 그 값을 캐싱합니다.
4. 이후 아우터 쿼리를 `WHERE price > 5000`로 바꾸고 실행합니다. 매우 효과적입니다.

---

### 2. 인라인 뷰 / 파생 테이블 (The Virtual Table)

인라인 뷰(MySQL 파생 테이블)은 `FROM`절 안에 직접 위치한 서브쿼리입니다. 하나의 값을 반환하는 대신, 쿼리의 실행 동안 일시적인 테이블처럼 동작하는 전체의 result set을 반환합니다.

**어디에 쓰나요:** 다른 테이블과 조인하기 전에 미리 집계를 해야하는 경우나 여러 단계의 필터링을 실행해야 할 때 사용합니다.

**예시:** 고객의 리스트를 보고 싶은데 그들의 모든 주문 수를 같이 보고 싶습니다.

``` SQL
SELECT c.name, order_summary.total_orders
FROM customers c
JOIN (
    SELECT customer_id, COUNT(order_id) AS total_orders
    FROM orders
    GROUP BY customer_id
) AS order_summary ON c.customer_id = order_summary.customer_id;
```

**옵티마이저가 어떻게 처리할까요(The Evolution):**

- **과거 버전(MySQL 5.6과 그 이전):** db가 우선 이너쿼리를 물리적으로 수행하고 디스크에 일시적인 숨김 테이블에 결과를 작성하고, 그 파일을 아우터 쿼리와 함께 조인해서 계산합니다. 이 방법은 디스크 I/O가 발생하기에 심각하게 느렸습니다.
- **현대 방식 (파생 테이블 병합):** 현대 옵티마이저는 임시 파일에 적는 것이 시간낭비라는 것을 알고 있습니다. 그래서 서브쿼리 평탄화를 수행합니다. 옵티마이저는 인라인 뷰를 바로 아우터 쿼리의 실행 계획에 수학적으로 묶어버리고 하나의 원활한 `JOIN` with a `GROUP BY`로 만들어서 일시적인 디스크 쓰기를 완벽하게 예방합니다!

---

### 3. 상관서브쿼리

이것은 가장 위험하지만 파워풀한 유형의 서브쿼리입니다.

상관서브쿼리는 아우터 쿼리의 열에 참조를 가지고 있는 서브쿼리입니다. 바깥쪽의 데이터에 연관되어 있기에 한 번만 실행될 수 없습니다.

**예시:** 위에 작성한 인라인 뷰 쿼리와 정확하게 같은 로직을 `SELECT` list 안에 상관서브쿼리를 써서 작성해보겠습니다.

``` SQL
SELECT c.name, 
       (SELECT COUNT(*) 
        FROM orders o 
        WHERE o.customer_id = c.customer_id) AS total_orders -- The correlation is here!
FROM customers c;
```

**옵티마이저가 어떻게 처리할까요(The Nightmare Scenario):**

저번 주에 봤던 이중 포문처럼 도는 루프 조인이 기억나시나요? 상관서브쿼리는 정확하게 그것과 같은 방식으로 동작합니다.

1. db가 우선 1번 고객을 읽습니다.
2. 아우터 쿼리를 일시중지하고, 서브쿼리에 `ID = 1`를 넘겨주고 `COUNT(*)`을 실행합니다.
3. 2번 고객으로 넘어갑니다.
4. `ID = 2`를 서브쿼리로 넘겨주고 다시 `COUNT(*)`를 실행합니다.

만약 고객이 1,000,000만큼 있으면 db는 이너쿼리를 1,000,000번을 실행하게됩니다. 만약 `o.customer_id`에 인덱스가 없다면 이 쿼리는 백만 번의 풀 스캔을 실행하느라 재앙 같은 시스템 정지를 일으킬 겁니다.

### 마지막 질문: Joins vs. Subqueries?

SQL이 처음 나왔을 때 개발자들은 sql이 그냥 영어처럼 읽혀서 서브쿼리를 주로 사용했습니다.

하지만 요즘은 개발자들의 황금률은 `가능하면 서브쿼리보다 조인을 사용해라`가 되었습니다.

관계대수는 기본적으로 데이터들을 곱하고 필터링하기 위해 디자인 되었습니다(Joins). `JOIN`을 적으면 쿼리 옵티마이저에게 Hash Join, Index Nested Loop, Full Scan 중 어떤 게 수학적으로 저렴한 것인지 선택할 자유를 주는 것입니다.

서브쿼리(특히 상관 서브쿼리)를 작성하면 데이터베이스가 쿼리를 특정하고 엄격한 절차적 순서로 실행하도록 강제하게 되어 디스크 I/O 오류를 방지하는 옵티마이저의 기능을 약화시키게 됩니다.

---

## 서브쿼리 평탄화

서브쿼리를 사용한 쿼리를 작성할 때 사람들은 순차적으로 동작할 것이라 생각합니다. 하지만 관계형 데이터베이스들은 순차적 로직을 싫어합니다. 그들은 모든 걸 데이터의 집합으로 상호작용하는 관계 대수를 기반으로 동작합니다.

서브쿼리 평탄화는 사람들이 작성한 순차적 SQL을 받아서 수학적으로 하나의 거대한 `JOIN` 실행으로 만들어서 가장 저렴한 실행 절차를 찾을 수 있도록 합니다.

여기에서 어떻게 평탄화가 일어나는지 살펴보고 위에서 살펴본 2번과 3번의 최적화된 쿼리를 찾아보겠습니다.

### 서브쿼리 평탄화의 메커니즘

옵티마이저가 서브쿼리를 만났을 때 질문을 하나 던집니다: _"최종 결과를 바꾸지 않고 이걸 `JOIN`으로 재작성할 수 있을까?"_

만약 가능하다면 쿼리를 평탄화합니다. 왜냐면 `JOIN`이 옵티마이저에게 실행 순서를 재조정할 수 있는 자유를 주기 때문입니다. 만약 서브쿼리를 강제한다면, 데이터베이스에게 사람이 작성한 순서와 똑같이 진행하도록 강제하는 거고 이건 Disk I/O에 치명적일 수 있습니다.

크게 두 가지 방법의 평탄화가 있습니다:

#### 1. 파생 테이블 병합(인라인 뷰 평탄화)


만약 `SELECT`를 `FROM`절 안에 적는다면, 과거 디비들은 일시적이고 보이지 않는 테이블을 디스크에 작성하고 채운 뒤에 쿼리를 실제로 날렸습니다.

**현대의 평탄화**는 서브쿼리 내의 테이블들을 받아서 main `FROM`절에 당겨오고, 일시적인 파일은 완전히 무시하고 넘어갑니다.

#### 2. 상관서브쿼리 비상관화

만약 상관서브쿼리를 적는다면 db는 퍼포먼스 상 시한폭탄인 걸 알고 있습니다. 옵티마이저는 좋은 대수관계를 사용해 `WHERE inner.id = outer.id` 관계를 파악하고 `INNER JOIN` 혹은 `LEFT JOIN`을 보이지 않는 곳에서 변환합니다.

---

### 2 & 3번 예제의 베스트 쿼리

이전의 내용에서 2번과 3번 예제는 둘 다 정확히 같은 목표를 가지고 있습니다: 고객들의 리스트를 주문 횟수와 함께 찾고 싶다.

이전에 어떻게 짰는지 다시 한 번 보겠습니다:

**Example 2 (Inline View):**

``` SQL
SELECT c.name, order_summary.total_orders
FROM customers c
JOIN (
    SELECT customer_id, COUNT(order_id) AS total_orders
    FROM orders
    GROUP BY customer_id
) AS order_summary ON c.customer_id = order_summary.customer_id;
```

**Example 3 (Correlated Subquery):**

``` SQL
SELECT c.name, 
       (SELECT COUNT(*) 
        FROM orders o 
        WHERE o.customer_id = c.customer_id) AS total_orders 
FROM customers c;
```

#### 궁극의 솔루션: JOIN + GROUP BY

이 쿼리를 적는 가장 좋은 방법은 - 이 방식은 옵티마이저가 "평탄화" 작업을 전혀 하지 않아도 됩니다. 왜냐하면 이미 관계형 대수와 완벽하게 정렬되어 있기 때문입니다. - **`LEFT JOIN`과 `GROUP BY`를 사용한 평탄한 쿼리입니다.**

``` SQL
SELECT c.name, COUNT(o.order_id) AS total_orders
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name;
```

### 왜 이게 최고의 쿼리일까요?

**1. 옵티마이저에게 최고의 자유도:**

`FROM`절에 모든 테이블들이 같은 레벨로 올라가 있기 때문에, 옵티마이저는 `customers`와 `orders`에 있는 인덱스들을 볼 수 있고 자유롭게 최고의 알고리즘을 고를 수 있습니다(Hash Join, Index Nested Loop, etc.).

**2. 숨겨진 일시적인 테이블 없음:**

예제 2번에서 만약 옵티마이저가 쿼리 평탄화를 실패한다면(`GROUP BY`로직이 옵티마이저가 병합하기에 너무 복잡할 수 있습니다.) `order_summary`를 디스크에 물리적으로 작성할 것입니다. 하지만 표준 `JOIN`은 일시적인 테이블이 중간 단계에서 작성되지 않는 것을 보장합니다.

**3. "Row-by-Row" 리스트 없음:**

예제 3번에서 구버전 MySQL (pre-8.0)을 쓰고 있다면 옵티마이저는 서브쿼리 비상관화에 실패할 수도 있습니다. 만약 그렇게 된다면 `COUNT(*)`을 수백만 번 실행하게 될 것입니다. `JOIN` 문법은 이런 row-by-row 실행을 일어나지 않도록 수학적으로 보장합니다.

**4. `LEFT JOIN` 안전망:**

`INNER JOIN` 대신 `LEFT JOIN`을 사용한 것에 주목하세요. 만약 고객이 있지만 주문한 적이 없다면, `COUNT(o.order_id)`은 자연스럽게 `0`을 반환합니다. 만약 `INNER JOIN`을 사용했다면 결과에서 주문이 없는 고객은 완전히 빠져버리게 됩니다.

### `GROUP BY`

`c.customer_id`과 `c.name`을 둘 다 그룹화 한 것을 눈치 채셨을 수도 있습니다.

엄격한 SQL 기준에서는 만약 하나의 컬럼(`c.name`)을 선택한다면 무조건 `GROUP BY`절 안에 있어야합니다. 하지만 `customer_id`가 기본 키인 경우 데이터베이스는 `name`이 해당 키에 함수적으로 종속되어 있음을 알고 있으므로 경우에 따라 `GROUP BY c.customer_id`만으로도 충분할 수 있습니다. 두 가지 모두 작성하는 것은 MySQL, PostgreSQL 및 Oracle에서 구문 오류 없이 SQL이 완벽하게 실행되도록 보장하는 모범 사례입니다.

---

좋은 테스트 코드를 짜는 것은 유지보수하기 좋은 소프트웨어와 업데이트하기 두려운 소프트웨어를 나누는 기준선이 됩니다.

많은 개발자들이 테스트 코드의 목적이 코드가 동작한다는 것을 증명하는 것이라고 생각합니다. 그것은 반만 맞는 생각입니다. 훌륭한 테스트의 진정한 목적은 **살아있는 문서**이자 **보험** 역할을 하는 것입니다. 즉, 6개월 후에 당신이나 다른 사람이 코드를 변경했을 때 문제가 발생하면 시스템이 즉시 알려주는 것입니다.

여기서는 `고객` 도메인을 실제 테스트 환경으로 사용하여 진정으로 "좋은" 테스트 코드를 만드는 요소들의 구조를 살펴보겠습니다.

---

### 좋은 테스트의 3가지 기준

1. **Given-When-Then 구조를 사용합니다(BDD):** 좋은 테스트는 마치 스토리가 있는 것처럼 읽혀집니다. A good test reads like a story. 데이터를 세팅하고(Given), 특정한 함수를 실행하고(When), 결과를 검증합니다(Then).
2. **완벽하게 독립적입니다:** 테스트는 실행하기 전에 다른 테스트에 의존하면 안됩니다. 각각의 테스트는 순서 상관 없이 돌릴 수 있어야 합니다.
3. **프레임워크가 아닌 행동을 테스트합니다:** 스프링 부트가 어떻게 JSON을 파싱하는지, MyBatis가 어떻게 쿼리를 실행하는지 증명하기 위해 테스트를 작성하면 안됩니다. 작성한 로직이 어떻게 동작하는지 증명하기 위해서 테스트를 작성해야합니다.


Spring Boot에서는 테스트를 세가지 레이어로 나눕니다: The Service (Unit), the Web (Controller), and the Database (Integration).

---

### Layer 1: 유닛테스트(Testing the Service)

서비스 레이어에는 비즈니스 로직이 들어가 있습니다. 좋은 유닛 테스트는 매우 빨라야합니다(milliseconds). 그러기 위해서는 목 객체를 사용해서 데이터베이스 사용을 철저히 차단해야합니다. 여기서는 데이터베이스가 실행 중인지 신경 쓰지 않습니다; 오직 서비스가 데이터를 적절하게 핸들링하는지에만 집중합니다.

여기에 **JUnit 5** and **Mockito**를 활용해서 좋은 테스트를 작성하는 방법이 있습니다:

``` Java
package com.example.mall.service;

import com.example.mall.dto.CustomerDto;
import com.example.mall.mapper.CustomerMapper;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.sql.Timestamp;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.BDDMockito.given;
import static org.mockito.Mockito.verify;

@ExtendWith(MockitoExtension.class)
class CustomerServiceTest {

    @Mock
    private CustomerMapper customerMapper; // Fake the database connection

    @InjectMocks
    private CustomerService customerService; // Inject the fake mapper into the real service

    @Test
    @DisplayName("Should return a customer DTO when a valid ID is provided")
    void getCustomersById_Success() {
        // 1. GIVEN (The Setup)
        int targetId = 1;
        CustomerDto mockCustomer = new CustomerDto(1, "Alice", "alice@test.com", "pass123", "Seoul", new Timestamp(System.currentTimeMillis()));
        
        // Tell the fake mapper what to do when asked
        given(customerMapper.getCustomerById(targetId)).willReturn(mockCustomer);

        // 2. WHEN (The Action)
        CustomerDto result = customerService.getCustomersById(targetId);

        // 3. THEN (The Verification)
        assertThat(result).isNotNull();
        assertThat(result.getName()).isEqualTo("Alice");
        
        // Verify that the service actually called the mapper exactly once
        verify(customerMapper).getCustomerById(targetId);
    }
}
```

**왜 이게 좋은 코드일까요:** `@DisplayName`를 사용해서 어떤 일이 일어나고 있는지 정확히 설명해줍니다. Given-When-Then 포맷을 정확히 따르고 있습니다. AssertJ(`assertThat`)를 사용해서 기존 JUnit asserts보다 자연스럽게 읽힙니다.

---

### Layer 2: 웹 테스트(Testing the Controller)

컨트롤러를 테스트하는 것은 까다롭습니다. HTTP 리퀘스트, URL 경로, JSON 직렬화 등을 테스트하고 싶지만, 톰캣 서버와 데이터베이스까지는 너무 오래 걸려서 테스트하고 싶지 않습니다.

스프링이 그래서 `@WebMvcTest`를 만들어줬습니다. 이건 오직 웹 계층만 띄워주어서 HTTP 리퀘스트를 시뮬레이션할 수 있게 해줍니다.

``` Java
package com.example.mall.controller;

import com.example.mall.dto.CustomerDto;
import com.example.mall.service.CustomerService;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

import java.sql.Timestamp;

import static org.mockito.BDDMockito.given;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(CustomerController.class) // Only load the web components!
class CustomerControllerTest {

    @Autowired
    private MockMvc mockMvc; // Tool to simulate HTTP requests

    @MockBean
    private CustomerService customerService; // Mock the layer below

    @Test
    @DisplayName("GET /cust/{id} should return 200 OK and customer JSON")
    void findCustomer_ReturnsJson() throws Exception {
        // GIVEN
        CustomerDto mockDto = new CustomerDto(5, "Bob", "bob@test.com", "secret", "Busan", new Timestamp(System.currentTimeMillis()));
        given(customerService.getCustomersById(5)).willReturn(mockDto);

        // WHEN & THEN
        mockMvc.perform(get("/cust/5")
                .accept(MediaType.APPLICATION_JSON))
                .andExpect(status().isOk()) // Expect HTTP 200
                .andExpect(jsonPath("$.name").value("Bob")) // Check JSON payload
                .andExpect(jsonPath("$.email").value("bob@test.com"));
    }
}
```

**왜 이게 좋은 코드일까요:** HTTP 라우팅을 완벽하게 격리했습니다. 만약 어떤 사람이 갑자기 URL 매핑을 `@GetMapping("/cust/{id}")`에서 `@GetMapping("/api/customers/{id}")`로 바꾼다면 이 테스트는 즉시 실패하고 프론트한테서 받은 API 명세를 깼다고 알아차릴 수 있게 해줍니다.

---

### Layer 3: 데이터 테스트(Testing MyBatis)

목은 좋지만 결국에는 실제 SQL을 테스트해야 할 때가 옵니다. 만약 잘못된 조인이나 sql 내의 오타가 있다면 목 객체는 지켜주지 못합니다.

이것을 위해 `@MybatisTest`(`mybatis-spring-boot-starter-test` 의존성)을 사용해야합니다. 이것은 디비 설정과 매퍼들만 불러옵니다. 기본적으로 모든 인서트나 업데이트들을 테스트 마지막에 롤백 시켜줘서 디비를 깨끗하게 유지시켜줍니다!

``` Java
package com.example.mall.mapper;

import com.example.mall.dto.CustomerDto;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.mybatis.spring.boot.test.autoconfigure.MybatisTest;
import org.springframework.beans.factory.annotation.Autowired;

import java.sql.Timestamp;

import static org.assertj.core.api.Assertions.assertThat;

@MybatisTest // Loads the MyBatis context and automatically rolls back transactions
class CustomerMapperTest {

    @Autowired
    private CustomerMapper customerMapper;

    @Test
    @DisplayName("Should successfully insert a customer and retrieve them by ID")
    void saveAndGetCustomer() {
        // GIVEN
        CustomerDto newCustomer = new CustomerDto(99, "Charlie", "char@test.com", "pass", "Jeju", new Timestamp(System.currentTimeMillis()));
        
        // WHEN
        customerMapper.save(newCustomer);
        CustomerDto fetchedCustomer = customerMapper.getCustomerById(99);

        // THEN
        assertThat(fetchedCustomer).isNotNull();
        assertThat(fetchedCustomer.getName()).isEqualTo("Charlie");
    }
}
```

테스트를 이렇게 세 개의 계층으로 나눔으로써 테스트가 실패할 때 문제가 되는 곳이 어딘지 정확히 알 수 있게 해줍니다. 만약 서비스 테스트가 실패하면 자바 로직이 잘못된 것이고, 매퍼 테스트가 실패하면 SQL이 잘못 작성된 것입니다.