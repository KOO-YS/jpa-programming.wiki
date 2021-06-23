<br>



# 15 고급 주제와 성능 최적화

<br>

#### 예외 처리

- JPA의 표준 예외들은 `javax.persistence.Persistence.PersistenceException`의 자식 클래스

  - 이 예외 클래스는 `RuntimeException`의 자식이고 언체크 예외이다

- ###### JPA 표준 예외의 종류

  - 트랜잭션 롤백을 표시하는 예외 
    - :warning: 심각한 예외이므로 복구해선 안된다
    - 이 예외가 발생하면 트랜잭션을 강제로 커밋해도 트랜잭션이 커밋되지 않고 대신에 `javax.persistence.RollbackException` 예외가 발생
  - 트랜잭션 롤백을 표시하지 않는 예외
    - 개발자가 트랜잭션을 커밋할지 롤백할지 판단하면 된다

<br>



##### 스프링 프레임워크의 JPA 예외 변환

- 서비스 계층에서 JPA의 예외를 직접 사용하면 JPA에 의존하게 된다.

- 스프링 프레임워크는 이런 문제를 해결하려고 데이터 접근 계층에 대한 예외를 추상화해서 개발자에게 제공한다

- JPA 예외를 스프링 프레임워크가 제공하는 추상화된 예외로 변경하려면 `PersistenceExceptionTranslationPostProcessor`를 스프링 빈으로 등록하면 된다

- @Repository 어노테이션을 사용한 곳에 예외 변환 AOP를 적용해서 JPA 예외를 스프링 프레임워크가 추상화한 예외로 변환해준다

  - xml config

    ```xml
    <bean class="org.springframework.dao.annotation.PersistenceExceptionTranslationPostProcessor" />
    ```

  - java config

    ```java
    @Bean 
    public PersistenceExceptionTranslationPostProcessor exceptionTranslation() {
        return new PersistenceExceptionTranslationPostProcessor();
    }
    ```

- ##### 트랜잭션 롤백 시 주의사항

  - 트랜잭션을 롤백하는 것은 데이터베이스의 반영사항만 롤백하는 것이지 수정한 자바 객체까지 원상태로 복구해주지는 않는다

  - 엔티티 조회하고 수정하는 중 문제가 있어서 트랜잭션을 롤백하면 **데이터베이스의 데이터는 원래대로 복구**되지만, **객체는 수정된 상태로 영속성 컨텍스트에 남아있다**

     :arrow_forward: 새로운 영속성 컨텍스트를 생성해서 사용하거나 `EntityManager.clear()`를 호출해서 영속성 컨텍스트를 초기화한 다음 사용한다

  - ##### 스프링 프레임워크는 예방 차원으로 영속성 컨텍스트의 범위에 따라 다른 방법을 사용

    - 트랜잭션당 영속성 컨텍스트 전략

      - 문제가 발생하면 트랜잭션 AOP 종료 시점에 트랜잭션을 롤백하면서 영속성 컨텍스트도 함께 종료하므로 문제가 발생하지 않는다

    - 영속성 컨텍스트의 범위를 트랜잭션 범위보다 넓게 사용해서 여러 트랜잭션이  하나의 영속성 컨텍스트를 사용할 때 문제 발생 (ex. OSIV)

      - 트랜잭션을 롤백해서 영속성 컨텍스트에 **이상이 발생해도,** 다른 트랜잭션에서 **해당 영속성 컨텍스트를 그대로 사용**하는 문제가 있다 

        :arrow_forward: 트랜잭션 롤백시 영속성 컨텍스트를 초기화( `EntityManager.clear()` )해서 ​잘못된 영속성 컨텍스트를 사용하는 문제를 예방

<br>



#### 엔티티 비교

- **1차 캐시** : 엔티티 인스턴스 데이터를 사용할 때 저장하는 곳
  
  - 영속성 컨텍스트를 더 정확히 이해하기 위해서는 1차 캐시의 가장 큰 장점인 **애플리케이션 수준의 반복 가능한 읽기**를 이해해야 한다. -> 동등성 비교가 아닌 정말 주소값이 같은 인스턴스를 반환한다 
  
- ##### 영속성 컨텍스트가 같을 때 엔티티 비교

  - 테스트 클래스에 `@Transactional`가 선언되어 있으면, 테스트는 트랜잭션 안에서 시작하므로 테스트의 범위와 트랜잭션의 범위가 같다.

  - 같은 트랜잭션 범위에 있으면 같은 영속성 컨텍스트를 사용한다

  - ###### 영속성 컨텍스트가 같을 때, 엔티티를 비교하는 3가지 조건

    - 동일성 (==)
    - 동등성 (equals())
    - 데이터베이스 동등성 ( 데이터베이스`@Id` 식별자가 같다 )

---

- ##### 영속성 컨텍스트가 다를 때 엔티티 비교

  - 테스트 클래스에 `@Transactional`이 없고 서비스에만 `@Transactional`이 있으면 트랜잭션 범위와 영속성 컨텍스트 범위를 가지게 된다

  - 같은 테스트 메소드 내부이더라도 service 계층의 메소드를 각각 사용한다면 이는 다른 인스턴스로 구분된다

    - 서비스 계층에서 트랜잭션이 시작되고 커밋되면서 영속성 컨텍스트가 플러시된다. 이때 영속성 컨텍스트가  종료되고 엔티티 인스턴스는 준영속 상태가 된다
    - 다시 같은 엔티티를 조회해도 새로운 트랜잭션&영속성 컨텍스트가 생성되며 다른 엔티티 인스턴스를 가져온다

  - ###### 영속성 컨텍스트가 다를 때, 엔티티를 비교하는 조건

    - **동일성 (==)가 실패한다**
    - 동등성 (equals())  *** 엔티티를 비교할 때 비즈니스 키를 활용한 동등성 비교 권장*
    - 데이터베이스 동등성 ( 데이터베이스`@Id` 식별자가 같다 )

<br>

<br>



#### 프록시 심화 주제

프록시는 원본 엔티티를 상속받아서 만들어지기 때문에 원본과 교체되어도 클라이언트의 비즈니스 로직을 수정하지 않아도 된다.

- 원본 엔티티와 프록시 각각 엔티티를 조회하면 동일성이 보장될까?

  ```java
  @Test
  public void 영속성컨텍스트와프록시() {
      Member member = new Member("member1", "회원1");
      em.persist(member);
      em.flush();
      em.clear();
      
      // 프록시로 조회
      Member refMember = em.getReference(Member.class, "member1");
      // 원본 엔티티로 조회
      Member findMember = em.find(Member.class, "member1");
      
      Assert.assertTrue(refMember == findMember);		// SUCCESS
  }
  ```

  - 둘을 다른 인스턴스라고 생각할 수 있지만 이렇게 되면 영속성 컨텍스트가 영속 엔티티의 동일성을 보장하지 못하는 문제 발생

  - 그래서 영속성 컨텍스트는 **프록시로 먼저 조회된 엔티티**에 대해서 
    같은 엔티티를 찾는 요청이 들어오면 원본 엔티티가 아닌 **처음 조회된 프록시를 반환**한다

  - **원본 엔티티로 먼저 조회**하면 영속성 컨텍스트는 원본 엔티티를 이미 가지기 때문에
    프록시를 조회하면 **그대로 원본 엔티티를 반환**

    > ###### 영속성 컨텍스트는 자신이 관리하는 영속 엔티티의 동일성을 보장

-  프록시의 타입 비교

  - 프록시는 원본 엔티티를 상속 받아서 만들어지므로 프록시로 조회한 엔티티의 타입을 비교할 때는 `instanceof`를 사용해야 한다

    ```java
    // 부모 클래스와 자식 클래스의 동일성 비교한 것
    Assert.assertFalse(Member.class == refMember.getClass());	// false
    
    // 타입 비교엔 instanceof 사용
    Assert.assertTrue(refMember instanceof Member);		// true
    ```

- 프록시 동등성 비교

  - 엔티티의 동등성을 비교하려면 비즈니스 키를 사용해서 `equals()` 메소드를 오버라이딩하고 비교

    - 비교 대상이 원본 엔티티가 아닌 프록시면 문제가 발생할 수 있다

  - ###### 프록시를 비교할 때 주의점

    - `==` 비교가 아닌 `instanceof` 사용
    - **멤버 변수에 직접 접근**이 아닌 **접근자(getter)를 사용**
      - 필드를 비교할 때 프록시는 실제 데이터를 가지고 있지 않기 때문 

- 상속관계와 프록시

  - 프록시를 부모 타입으로 조회하면 부모의 타입을 기반으로 프록시가 생성되는 문제 발생
    - instanceof 연산 사용 불가
    - 하위 타입으로 다운캐스팅 불가
  - 해결 방법
    - JPQL로 대상 직접 조회 -> 자식 타입을 직접 조회해서 필요한 연산을 하면 다형성 활용 가능
    - 프록시 벗기기 `unProxy(item)` : 원본 엔티티의 동일성 비교가 실패

- ##### 비지터 패턴 `Visitor_pattern`

  - 장점
    - 프록시에 대한 걱정 없이 안전하게 원본 엔티티에 접근
    - instanceof와 타입캐스팅 없이 코드를 구현할 수 있다
    - 알고리즘과 객체 구조를 분리해서 구조를 수정하지 않고 새로운 동작 추가
  - 단점
    - 너무 복잡하고 더블 디스패치를 사용하기 때문에 이해 어렵
    - 객체 구조가 변경되면 모든 Visitor 수정해야함

<br>

#### 성능 최적화

##### N + 1 문제 해결

- 페치 조인 사용
  - 페치 조인은 SQL 조인을 사용해서 연관된 엔티티를 함께 조회하므로 N+1 문제가 발생하지 않는다
- 하이버네이트 @BatchSize
  - `org.hibernate.annotations.BatchSize` 
  - 연관된 엔티티를 조회할 때 지정한 size만큼 SQL의 IN 절을 사용해서 조회
  - 즉시 로딩 설정 시, SQL `SELECT * FROM ORDERS WHERE MEMBER_ID IN (?, ?, ?, ?, ? -> size=5)`로 나눠서 n/5번 실행
  - 지연 로딩 설정 시, 지연 로딩된 엔티티를 최초 사용하는 시점에 SQL 사용 후 미리 로딩해두고 size+1번째 데이터부터 추가 SQL 실행
- 하이버네이트 @Fetch(FetchMode.SUBSELECT)
  - `@org.hibernate.annotations.Fetch(FetchMode.SUBSELECT)` 
  - 연관된 데이터를 조회할 때 서브쿼리를 사용해서 N+1 문제를 해결

---

##### 읽기 전용 쿼리의 성능 최적화

영속성 컨텍스트가 있다면 1차 캐시부터 변경 감지까지 얻을 수 있는 혜택이 많지만, **변경 감지를 위해 스냅샷 인스턴스를 보관하므로 더 많은 메모리를 사용**

읽기 전용으로 엔티티를 조회하면 메모리 사용량을 최적화할 수 있다

- 스칼라 타입으로 모든 필드 조회

  - 스칼라 타입은 영속성 컨텍스트가 관리하지 않는다

- 읽기 전용 쿼리 힌트 사용

  - `org.hibername.readOnly`로 엔티티 읽기 전용으로 조회
  - 스냅샷이 없으므로 수정 사항은 반영되지 않는다

- 읽기 전용 트랜잭션 사용

  - `@Transactional(readOnly = true)`
  - 설정하면 스프링 프레임워크가 하이버네이트 세션의 플러시 모드를 MANUAL로 설정하고, 강제로 플러시를 호출하지 않는 이상 플러시가 일어나지 않는다

- 트랜잭션 밖에서 읽기

  - 조회가 목적일때만 사용
  - 스프링 : `@Transactional(propagation = Propagation.NOT_SUPPORTED)`
  - 트랜잭션을 사용하지 않는다

- 가장 효과적인 방법 = 읽기 전용 트랜잭션 & 읽기 전용 쿼리 힌트 동시 사용

  ```java
  @Transactional(readOnly = true)
  public List<DataEntity> findDatas() {
      return em.createQuery("select d from DataEntity d", DataEntity.class)
          .setHint("org.hibernate.readOnly", true)
          .getResultList();
  }
  ```

---

##### 배치 처리

- JPA 등록 배치

  - 수많은 엔티티를 등록할 때 주의할 점은 영속성 컨텍스트에 엔티티가 계속 쌓이지 않도록 일정 단위마다 영속성 컨텍스트의 엔티티를 DB에 플러시, 초기화해야 한다 -> 메모리 부족 오류 염려

    ```java
    EntityManager em = entityManagerFactory.createEntityManager();
    EntityTransaction tx = em.getTransaction();
    tx.begin();
    
    for(int i=0; i<100000; i++){
        Item item = new Item("item"+i);
        em.persist(product);
        
        // 일정 단위마다 flush & clear
        if(i % 100 == 0 ) { 
        	em.flush();
        	em.clear();
        }
    }
    
    tx.commit();
    em.close();
    ```

    

- JPA 페이징 배치 처리

  - 한 번에 pageSIze건씩 페이징 쿼리로 조회하면서 비즈니스 로직 처리. 페이지 단위마다 영속성 컨텍스트를 플러시하고 초기화

    ```java
    EntityManager em = entityManagerFactory.createEntityManager();
    EntityTransaction tx = em.getTransaction();
    tx.begin();
    
    int pageSize = 100;
    for(int i=0; i<10; i++) {
    	List<Product> resultList = em.createQuery("select i from Item i", Item.class)
            .setFirstResult(i*pageSize)
            .setMaxResults(pageSize)
            .getResultList();
        
        // 비즈니스 로직 실행
        for(Item item : resultList) {
            item.setA($$$$);
        }
        em.flush();
        em.clear();
    }
    
    tx.commit();
    em.close();
    ```

- 하이버네이트 scroll 사용

  - JPA는 JDBC 커서를 지원하지 않고 하이버네이트 세션을 사용해야 한다

    ```java
    EntityManager em = entityManagerFactory.createEntityManager();
    EntityTransaction tx = em.getTransaction();
    Session session = em.unwrap(Session.class);		// 하이버네이트 세션을 구한다
    
    tx.begin();
    ScrollableResults scroll = session.createQuery("select i from Item i")
        .setCacheMode(CacheMode.IGNORE)		// 2차 캐시 기능 끈다
        .scroll(ScrollMode.FORWARD_ONLY);
    
    int count = 0;
    while(scroll.next()) {
        Item i = (Item) scroll.get(0);
        i.setA(i.getA + 1);
        
        count++;
        if (count % 100 == 0) {
            session.flush();		// 플러시
            session.clear();		// 영속성 컨텍스트 초기화
        }
    }
    	
    tx.commit();
    em.close();
    ```

- 하이버네이트 무상태 세션 사용
  - 영속성 컨텍스트를 만들지 않고 2차 캐시도 사용하지 않는다
  - 엔티티를 수정하려면 무상태 세션이 제공하는 update() 메소드를 직접 호출해야 한다

<br>

##### 하이버네이트 SQL 쿼리 힌트 사용

- 데이터베이스 벤더에게 제공하는 SQL 힌트를 사용하려면 하이버네이트를 직접 사용해야 한다
- `addQueryHint(hint)`

<br>



##### 트랜잭션을 지원하는 쓰기 지연과 성능 최적화

- 트랜잭션을 지원하는 쓰기 지연과 JDBC 배치
  - JDBC가 제공하는 SQL 배치 기능을 사용해 SQL을 모아서 한꺼번에 DB에 보낸다
  - SQL 배치는 같은 SQL일 때만 유효하다
- 트랜잭션을 지원하는 쓰기 지연과 애플리케이션 확장성
  - 쓰기 지연 기능은 데이터베이스의 테이블 row에 lock이 걸리는 시간을 최소화해서 동시에 더 많은 트랜잭션을 처리할 수 있는 장점이 있다
