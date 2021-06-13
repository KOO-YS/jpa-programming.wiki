<br>



# 12 스프링 데이터 JPA

<br>

**스프링 데이터 JPA** : 스프링 프레임워크에서 JPA를 편리하게 사용할 수 있도록 지원하는 프로젝트

CRUD를 처리하기 위한 공통 인터페이스를 제공하고, 레파지토리를 개발할 때 인터페이스만 작성하면 실행 시점에서 스프링 데이터 JPA가 구현 객체를 동적으로 생성해서 주입해준다

**데이터 접근 계층을 개발할 때 구현 클래스 없이 인터페이스만 작성해도 개발을 완료할 수 있다**

<br>



- `org.springframework.data.jpa.repository.JpaRepository` 인터페이스에서 CRUD를 처리하기 위한 공통 메소드 제공
- 일반적인 CRUD 메소드는 JpaRepository가 공통으로 제공
  - 각 엔티티에 대해서 직접 작성한 메소드도 스프링 데이터 JPA가 메소드 이름을 분석해서 JPQL을 실행 

<br>



#### 스프링 데이터 프로젝트

- 스프링 데이터 JPA는 스프링 데이터 프로젝트의 하위 프로젝트 중 하나이다
- 다양한 데이터 저장소에 대한 접근을 추상화해서 개발자 편의를 제공하고 지루하게 반복하는 데이터 접근 코드를 줄여준다

<br>



#### 공통 인터페이스 기능

- 스프링 데이터 JPA를 사용하는 가장 간단한 방법은 JpaRepository 인터페이스를 상속 받는 것
- JpaRepository Interface Layers
  - Repository
    - CrudRepository
      - PagingAndSortingRepository
        - **JpaRepository** : 상단의 인터페이스의 기능 + 스프링 데이터 JPA가 제공하는 특화 기능

- JpaRepository 인터페이스 주요 메소드
  - save(S) : 새로운 엔티티는 저장하고 이미 있는 엔티티는 수정한다
  - delete(T) : 엔티티 하나를 삭제. 내부에서 `EntityManager.remove()`를 호출
  - findOne(ID) : 엔티티 하나를 조회. 내부에서 `EntityManager.find()` 호출 
  - getOne(ID) : 엔티티를 프록시로 조회. 내부에서 `EntityManager.getReference()` 호출 
  - findAll(...) : 모든 엔티티 조회. 정렬이나 페이징 조건을 파라미터로 제공 가능

<br>



#### 쿼리 메소드 기능

- 인터페이스에 메소드만 선언하면 해당 메소드의 이름으로 적절한 JPQL 쿼리를 생성해 실행

- ##### 쿼리 메소드 기능 3가지

  - 메소드 이름으로 쿼리 생성

    - [공식 문서에서 제공되는 쿼리 생성 규칙](https://docs.spring.io/spring-data/jpa/docs/2.6.x-SNAPSHOT/reference/html/#jpa.query-methods.query-creation)

  - 메소드 이름으로 JPA NamedQuery 호출

    - `@NamedQuery` 어노테이션을 활용하거나 XML에 쿼리를 정의할 수 있다

      ```java
      @Entity
      @NamedQuery(name = "Member.findByUsername",
                 query = "select m from Member where m.username = :username")
      public class Member {
          ...
      }
      ```

      ```xml
      <named-query name="Member.findByUsername">
      	<query><CDATA[
                   select m from Member where m.username = :username
          ]/></query>
      </named-query>
      ```

    - 선언한 `도메인클래스.메소드이름`으로 Named 쿼리를 찾아 실행

  - @Query 어노테이션을 사용해서 레파지토리 인터페이스에 쿼리 직접 정의

    - 네이티브 SQL을 사용하려면 `Query` 어노테이션에 `natoveQuery = true`를 설정한다

      ```java
      public interface MemberRepository extends JpaRepository<Member, Long>{
          @Query(value = "SELECT * FROM MEMBER WHERE USERNAME = ?0",
                nativeQuery = true)
      }
      ```


<br>



###### 반환 타입

스프링 데이터 JPA는 유연한 반환 타입을 지원

- 조회 결과가 없을 때
  - 컬렉션 : 빈 컬렉션을 반환
  - 1건 : null 반환
- 1건을 반환 타입으로 지정
  - 결과가 2건 이상인 경우 : `javax.persistence.NonUniqueResultException` 예외 발생
  - 결과가 없는 경우 : `javax.persistence.NoResultException` 예외 발생

<br>



###### 페이징과 정렬

- 정렬 기능 : `org.springframework.data.domain.Sort`
- 페이징 기능(내부에 정렬 포함) : : `org.springframework.data.domain.Pageable`

<br>



###### 힌트

- `org.springframework.data.jpa.repository.QueryHints` 어노테이션 : JPA 쿼리 힌트 사용

```java
@QueryHints(value= {
    @QueryHint(name = "org.hibernate.readOnly", value = "true")}, forCounting = true) // forCounting : 추가 호출 페이징을 위한 count 쿼리에 쿼리 힌트 적용할지 여부
Page<Member> findByName(String name, Pagable pageable);
```

<br>



###### Lock

쿼리 시 락을 걸려면 `org.springframework.data.jpa.repository.Lock` 어노테이션을 사용

<br>



###### 명세

- 검색조건 조합. 참이나 거짓으로 평가
- where(), and(), or(), not()

```java
public class OrderSpecification {
  public static Specification<Order> memberName(final String memberName) {
    return new Specification<Order>() {
      public Predicate toPredicate(Root<Order> root, CriteriaQuery<?> query, CriteriaBuilder builder) {
        if(StringUtils.isEmpty(memberName)) return null;

        Join<Order, Member> m = root.join("member", JoinType.INNER);	// 회원과 조인

        return builder.equal(m.get("name"), memberName);
      }
    };
  }

  public static Specification<Order> isOrderStatus(final String memberName) {
    return new Specification<Order>() {
      public Predicate toPredicate(Root<Order> root, CriteriaQuery<?> query, CriteriaBuilder builder) {
        return builder.equal(root.get("status"), OrderStatus.ORDER);
      }
    };
  }
}
```

<br>



##### 사용자 정의 레파지토리 구현

스프링 데이터 JPA를 레파지토리로 개발하면 **인터페이스만 정의하고** 구현체는 만들지 않는다

하지만 다양한 이유로 메소드를 직접 구현해야 할 때가 존재한다 

1. 사용자 정의 인터페이스 생성
   - 이름 규칙 자유
2. 사용자 정의 인터페이스를 구현할 클래스 생성
   - 클래스 이름 규칙 : `repository 인터페이스 이름 + Impl` -> 인식 가능

<br>



##### 도메인 클래스 컨버터 기능

- HTTP 파라미터로 넘어온 엔티티의 아이디로 엔티티 객체를 찾아서 바인딩해준다

- 예시

  - before

    ```java
    @Controller
    public class MemberController {
     
        @Autowired MemberRepository memberRepository;
     
        @RequestMapping("member/memberUpdateForm")
        public String memberUpdateForm(@RequestParam("id") Long id, Model model) {
     
            Member member = memberRepository.findOne(id);
            model.addAttribute("member", member);
            return "member/memberSaveForm";
        }
    }
    ```

  - after : 회원 엔티티와 관련된 레파지토리를 사용해서 엔티티를 찾는다

    ```java
    @Controller
    public class MemberController {
     
        @RequestMapping("member/memberUpdateForm")
        public String memberUpdateForm(@RequestParam("id") Member member 
                                       /*회원 id를 받지만 도메인 클래스 컨버터가 중간에 동작해서 아이디를 회원 엔티티 객체로 변환해서 넘겨준다*/,
                                       Model model) {
     
            model.addAttribute("member", member);
            return "member/memberSaveForm";
        }
    }
    ```

  > :bacon: 도메인 클래스 컨버터를 통해 넘어온 회원 엔티티를 컨트롤러에서 직접 수정해도 실제 DB에 반영되지 않는다. -> 영속성 컨텍스트 관련 동작 방식
