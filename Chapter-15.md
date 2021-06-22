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

