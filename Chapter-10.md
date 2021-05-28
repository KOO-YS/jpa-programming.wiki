<br>



# 10 객체지향 쿼리 언어

<br>

<small>

JPA는 복잡한 검색 조건을 사용해서 엔티티 객체를 조회할 수 있는 다양한 쿼리 기술을 지원한다

- 객체지향 쿼리 소개
- JPQL
- Criteria
- QueryDSL
- 네이티브 SQL
- 객체지향 쿼리 심화

</small>

<br>

#### 객체지향 쿼리 소개

가장 단순하게 엔티티를 검색하는 방법

- `EntityManager.find()` : 식별자로 조회
- 객체 그래프 탐색

*좀 더 현실적이고 복잡한 검색 방법이 필요*

<br>

데이터는 데이터베이스에 있으므로 SQL로 필요한 내용을 최대한 걸러서 조회한다. 하지만 ORM을 사용하면 데이터베이스 테이블이 아닌 엔티티 객체를 대상으로 개발하므로 검색도 테이블이 아닌 엔티티 객체를 대상으로 하는 방법이 필요하다 :arrow_forward: **JPQL**

##### JPQL의 특징

- 테이블이 아닌 객체를 대상으로 검색하는 객체지향 쿼리
- SQL을 추상화해서 특정 데이터베이스 SQL에 의존하지 않는다

> ###### SQL이 데이터베이스 테이블을 대상으로 하는 데이터 중심의 쿼리라면, 
>
> ###### JPQL은 엔티티 객체를 대상으로 하는 객체지향 쿼리이다
>
> :arrow_forward: JPQL을 사용하면 JPA는 이 JPQL을 분석한 다음 적절한 SQL을 만들어 데이터베이스를 조회하고, 조회 결과로 엔티티 객체를 생성해서 반환한다

<br>

##### JPA가 제공하는 다양한 검색 방법들

- 공식 지원 기능
  - **JPQL** (Java Persistence Query Language)
  - **Criteria 쿼리** : JPQL을 편하게 작성하도록 도와주는 API, 빌더 클래스 모음
  - **네이티브 SQL** : JPA에서 JPQL 대신 직접 SQL을 사용할 수 있다
- 비공식 지원 기능
  - **QueryDSL** : Criteria 쿼리처럼 JPQL을 편하게 작성하도록 도와주는 빌더 클래스 모음. 비표준 오픈 프레임워크
  - **JDBC 직접 사용, MyBatis 같은 SQL Mapper 프레임워크 사용** : 필요하면 JDBC 직접 사용 가능

<br>

#### JPQL 소개

- **엔티티 객체를 조회하는 객체지향 쿼리**
- 문법은 SQL과 비슷하고 ANSI 표준 SQL이 제공하는 기능을 유사하게 지원
- SQL을 추상화했기 때문에 **특정 데이터베이스에 의존적이지 않다** -> *데이터베이스 방언 변경으로 간단 해결*
- SQL보다 간결하다

<br>

###### JPQL 간단 예제

```java
// 엔티티
@Entity(name = "Member")
public class Member {
    @Column(name = "name")
    private String username;
    // ...
}

// JPQL : 회원이름이 kim인 엔티티 조회
String jpql = "select m from Member as m where m.username = 'kim'";
// createQuery(실행할 jpql, 반환할 엔티티 클래스 타입)
List<Member> resultList = entityManager.createQuery(jpql, Member.class).getResultList();
```

<br>

#### Criteria 쿼리 소개

- JPQL을 생성하는 빌더 클래스
- 장점 : 문자가 아닌 메소드 코드로 JPQL을 작성할 수 있다
  - JPQL의 문법 오타 방지 :arrow_forward: **컴파일 시점에 오류 발견 가능**
  - IDE에서 자동완성 지원
  - 동적 쿼리 작성 간편 

###### Criteria 간단 예제

```java
// Criteria
CriteriaBuilder db = em.getCriteriaBuilder();
CriteriaQuery<Member> query = cb.createQuery(Member.class);

// 루트 클래스 (조회를 시작할 클래스)
Root<Member> m = query.from(Member.class);

// 쿼리 생성
CriteriaQuery<Member> cq = query.select(m).where(cb.equal(m.get("username"), "kim"));
List<Member> resultList = em.createQuery(cq).getResultList();
```

- `m.get("username")` 부분도 코드로 작성하고 싶다면 메타 모델(MetaModel) 사용

  - 자바의 **어노테이션 프로세서** 기능을 사용하여 어노테이션을 분석해서 클래스를 생성할 수 있다  

  - JPA는 **어노테이션 프로세서**를 이용해 엔티티 클래스로부터 Criteria 전용 클래스를 생성하는데 이를 **메타 모델**이라 한다

    ```java
    // 메타 모델 사용 전
    m.get("username");
    // 메타 모델 사용 후
    m.get(Member_.username);
    ```

> ##### Criteria가 가진 장점이 많지만, 복잡하고 장황한 단점이 치명적

<br>

#### QueryDSL 소개

- Criteria처럼 JPQL 빌더 역할을 한다. 오픈소스 프로젝트
- 장점 
  - 코드 기반이면서 단순하고 사용하기 쉽다
  - 작성 코드가 JPQL과 비슷하여 한눈에 들어온다

###### QueryDSL 간단 예제

```java
// 준비
JPAQuery query = new JPAQuery(em);
QMember member = QMember.member;	// 어노테이션 프로세서를 사용해서 QueryDSL 쿼리 전용 클래스 생성

// 쿼리, 결과 조회
List<Member> members = query.from(member).where(member.username.eq("kim")).list(member);
```

<br>

#### 네이티브 SQL 소개

- JPA에서 SQL을 직접 사용할 수 있는 기능
- [특정 데이터베이스에 의존하는 기능, SQL은 지원하지만 JPQL에선 지원하지 않는 기능]을 사용해야 할 경우 사용
- **단점** : 특정 데이터베이스에 의존하는 SQL을 작성해야 한다는 것 -> **데이터베이스 변경시 네이티브 SQL도 수정**

###### 네이티브 SQL 간단 예제

```java
String sql = "SELECT ID, AGE, TEAM_ID, NAME FROM MEMBER WHERE NAME = 'kim'";
List<Member> resultList = entityManager.createNativeQuery(sql, Member.class).getResultList();
```

<br>

#### JDBC 직접 사용, 마이바티스 같은 SQL 매퍼 프레임워크 사용

- 드물지만 JDBC 커넥션에 직접 접근하고 싶을 경우엔 JPA가 직접 커넥션을 획득하는 API가 존재하지 않으므로 **JPA 구현체가 제공하는 방법을 사용**

  - 하이버네이트의 JDBC Connection 획득 방법

    ```java
    Session session = entityManager.unwrap(Session.class);		// 하이버네이트 Sessino을 구한다
    session.doWork(new Work(){
       	@Override
        public void execute(Connection connection) throws SQLException {
            // work...
        }
    });
    ```

- JDBC나 마이바티스를 JPA와 함께 사용하면 영속성 컨텍스트를 적절한 시점에 강제로 플러시해야 한다
  - JDBC, SQL Mapper 모두 JPA를 우회해서 데이터베이스에 접근을 하는 데, 문제는 **JPA를 우회하는 SQL에 대해서는 JPA가 전혀 인식을 못한다**. 
- 일관성을 유지하기 위해 JPA를 우회해서 SQL을 실행하기 직전에 **영속성 컨텍스트를 수동으로 플러시**해서 데이터베이스와 영속성 컨텍스트를 동기화하면 된다

<br>

#### JPQL

- ###### JPQL의 특징

  - 객체지향 쿼리 언어 -> 테이블 대상 쿼리가 아닌 엔티티 객체를 대상으로 쿼리
  - JPQL은 SQL을 추상화해서 특정 데이터베이스 SQL에 의존하지 않는다
  - JPQL은 결국 SQL로 변환된다

- ###### JPQL 문법

  - SQL과 전체 구조가 비슷

    ```sql
    select문 :: =
    	select절
    	from절
    	[where절]
    	[groupby절]
    	[having절]
    	[orderby절]
    	
    	
    update문 :: = update절 [where절]
    delete문 :: = delete절 [where절]
    ```

  - SELECT m FROM Member AS m where m.username = 'Hello'

  - 대소문자 구분 방식

    - 엔티티와 속성 : 구분
    - JPQL 키워드 : 구분 X

  - 엔티티 명 : 클래스 명이 아닌 엔티티 명을 사용하는 것을 주의

  - **별칭은 필수로 사용해야한다**

<br>

#### TypeQuery, Query

- 작성한 JPQL을 실행하려면 쿼리 객체를 만들어야 한다
- TypeQuery : 반환할 타입을 명확하게 지정 가능
- Query : 반환 타입을 명확하게 지정 불가능

###### TypeQuery, Query 간단 예제

```java
// TypeQuery
TypeQuery<Member> query = em.createQuery("SELECT m FROM Member m", Member.class);
List<Member> resultList = query.getResultList();

// Query
Query query = em.createQuery("SELECT m.username, m.age from Member m");
List resultList = query.getResultList();	// Object List
```

- 결과 조회
  - `query.getResultList()` : 결과를 리스트로 반환. 만약 결과가 없으면 빈 컬렉션을 반환
  - `query.getSingleList()` : 결과가 정확히 하나일 때 사용
    - `javax.persistence,NoResultException` : 결과가 없을 때 예외 발생
    - `javax.persistence.NonUniqueResultException` : 결과가 1개보다 많을 때 예외 발생

<br>

#### 파라미터 바인딩

- JDBC는 위치 기준 파라미터 바인딩만 지원하지만 **JPQL은 이름 기준 파라미터 바인딩도 지원**한다

- ##### 이름 기준 파라미터 (Named parameters)

  - 파라미터를 이름으로 구분하는 방법. 앞에 :를 사용

    ```java
    String userNameParam = "User1";
    
    TypeQuery<Member> query = em.createQuery("SELECT m FROM Member m where m.username = :username", Member.class);		// 이름 기준 파라미터 정의
    
    query.setParameter("username", ysernameParam);		// 이름으로 파라미터 바인딩
    List<Member> resultList = query.getResultList();
    ```

- ##### 위치 기준 파라미터 (Positional parameters)

  - 위치 인덱스 값 순서로 파라미터 바인딩. 인덱스틑 1부터 시작

    ```java
    List<Member> members = 
        em.createQuery("SELECT m FROM Member m where m.username = ? 1", Member.class)
        .setParameter(1, usernameParam)
        .getResultList();
    ```

<br>

#### 프로젝션

- SELECT 절에 조회할 대상을 지정

- ```
  SELECT {프로젝션 대상} FROM
  ```

- 프로젝션 대상  

  - 엔티티

    - 컬럼을 하나하나 나열해서 조회해야 하는 SQL과는 차이가 있다
    - 조회한 엔티티는 영속성 컨텍스트에서 관리한다

  - 임베디드 타입

    - 임베디드 타입은 조회의 시작점이 될 수 없다
    - 임베디드 타입은 엔티티 타입이 아닌 값 타입 -> 직접 조회한 임베디드 타입은 영속성 컨텍스트에서 관리되지 않는다

  - 스칼라 타입(숫자, 문자, 기본 데이터 타입)

    - 통계 쿼리는 주로 스칼라 타입으로 조회한다

  - ###### NEW 명령어

    - 특정 필드들을 프로젝션 해서 타입을 지정할 수 없으므로 TypeQuery를 사용할 수 없는 대신 Object[]로 반환받았다. 실제 애플리케이션 개발시에는 Object[]를 직접 사용하지 않고 의미 있는 객체로 변환해서 사용

      ```java
      TypeQuery<UserDTO> query = em.createQuery("SELECT new jpabook.jpql.UserDTO(m.username, m.age) FROM Member m", UserDTO.class);
      
      List<UserDTO> resultList = query.getResultList();
      ```

    - SELECT 다음 new 명령어를 사용하면 반환받을 클래스를 지정할 수 있는데 이 클래스의 생성자에 JPQL 조회 결과를 넘겨줄 수 있다

    - ###### NEW 명령어 사용 주의점

      - 패키지 명을 포함한 전체 클래스 명 입력
      - 순서와 타입이 일치하는 생성자 필요

<br>

##### 페이징 API

- 데이터베이스마다 페이징 처리 SQL 문법이 다르기에 JPA는 페이징을 API로 추상화했다

- `setFirstResult(int startPosition)` : 조회 시작할 위치 (0부터 시작) 

- `setMaxResults(int maxResult)` : 조회할 데이터 수

  ```java
  TypeQuery<Member> query =
      em.createQuery("SELECT m FRON Member m ORDER BY m.username DESC", Member.class);
  
  query.setFirstResult(10);	// 11번째부터 시작
  query.setMaxResults(20);	// 총 20건의 데이터 조회 (11 ~ 30번 데이터 조회)
  query.getResultList();
  ```

- 페이징 SQL을 더 최적화하고 싶다면 JPA가 제공하는 페이징 API가 아닌 네이티브 SQL을 직접 사용해야 한다

<br>

##### 집합과 정렬

- 집합 : 집합함수와 함께 통계 정보를 구할때 사용

  | 함수     | 설명                                                   |
  | -------- | ------------------------------------------------------ |
  | COUNT    | 결과 수를 구한다                                       |
  | MAX, MIN | 최대, 최소 값을 구한다. 문자, 숫자, 날짜 등에 사용한다 |
  | AVG      | 평균값을 구한다. 숫자타입만 사용할 수 있다             |
  | SUM      | 합을 구한다. 숫자타입만 사용할 수 있다.                |

- ###### 집합 함수 사용 시 참고사항

  - NULL 값은 무시하므로 통계에 잡히지 않는다. (DISTINCT가 정의되어 있어도 무시된다)
  - 만약 값이 없는데 SUM, AVG, MAX, MIN 함수를 사용하면 NULL 값이 된다. COUNT는 0이 된다
  - DISTINCT를 집합 함수 안에 사용해서 중복된 값을 제거하고 나서 집합을 구할 수 있다
  - DISTINCT를 COUNT에서 사용할 때 임베디드 타입은 지원하지 않는다

- ###### GROUP BY, HAVING

  - GROUP BY : 통계 데이터를 구할 때 특정 그룹끼리 묶어준다
  - HAVING : GROUP BY로 그룹화한 통계 데이터를 기준으로 필터링

- ###### 정렬 ORDER BY

  - 결과 정렬

<br>

#### JPQL 조인

- SQL 조인과 기능은 같고 문법만 약간 다르다

- ###### 내부 조인

  - **특징** : 연관 필드를 사용->  `Member m INNER JOIN m.team`

    ```java
    String teamName = "TeamA";
    String query = "SELECT m FROM Member m INNER JOIN m.team t WHERE t.name = :teamName";
    
    List<Member> members = em.createQuery(query, Member.class)
        .setParameter("teamName", teamName)
        .getResultList();
    ```

- ###### 외부 조인

  - 기능상 SQL의 외부 조인과 같다

    ```java
    SELECT m
        FROM Member m LEFT (OUTER) JOIN m.team t
    ```

- ###### 컬렉션 조인

  - 일대다 관계나 다대다 관계처럼 컬렉션을 사용하는 곳에서 조인하는 것

- ###### 세타 조인

  - WHERE 절을 사용해서 세타 조인을 할 수 있다(내부 조인만 지원)

  - **전혀 관계없는 엔티티**도 조인할 수 있다

    ```sql
    select count(m) from Member m, Team t
        where m.username = t.name
    -- 회원 이름이 팀 이름과 똑같은 사람의 수
    ```

<br>

#### 페치 조인

- JPQL에서 성능 최적화를 위해 제공하는 기능

- **연관된 엔티티나 컬렉션을 한 번에 같이 조회**하는 기능

- `join fetch`

- **페치 조인 문법** : `페치 조인 ::= [LEFT [OUTER] | INNER ] JOIN FETCH 조인경로`

- ###### 엔티티 페치 조인

  - `select m from Member m join fetch m.team`
  - join 다음에 fetch라 적혀있고, 이런 방식으로 연관된 엔티티나 컬렉션을 함께 조회한다
  - 일반적인 JPQL 조인과는 다르게 m.team 다음에 별칭이 없는데 **페치 조인은 별칭을 사용할 수 없다** -> *하이버네이트는 허용*
  - 





> #### 376 ~ 382 추가 보충하기 🍖

<br>

#### 경로 표현식 (Path Expression)

- 점을 찍어 그래프를 탐색하는 것

- ###### 용어

  - 상태 필드 (state field) : 단순히 값을 저장하기 위한 필드 (필드 or 프로퍼티)

  - 연관 필드 (association filed) : 연관관계를 위한 필드, 임베디드 타입 포함 (필드 or 프로퍼티)

    - **단일 값 연관 필드** : @ManyToOne, @OneToOne, 대상이 엔티티인 경우
    - **컬렉션 값 연관 필드** : @OneToMany, @ManyToMany, 대상이 컬렉션인 경우

    ```java
    @Entity
    public class Member {
        @Id @GeneratedValue
        private Long id;
        
        @Column(name = "name")
        private String username;		// 상태필드
        private Integer age;			// 상태필드
        
        @ManyToOne(..)
        private Team team;		// 연관필드(단일 값)
        
        @OneToMany(..)
        private List<Order> orders;	// 연관필드(컬렉션 값) 
    }
    ```

- ###### 특징

  - **상태 필드 경로** : 경로 탐색의 끝. 더는 탐색할 수 없다

    ```
    select m.username, m.age from Member m
    ```

  - **단일 값 연관 경로** : *묵시적으로 내부 조인 발생*. 계속 탐색할 수 있다

    ```
    // JPQL
    select o.member from Order  -> inner join이 일어난다
    
    // Query
    select m.*
    from Orders o
    	inner join Member m on o.member_id = m.id

  - **컬렉션 값 연관 경로** : *묵시적으로 내부 조인 발생*. 더는 탐색할 수 없다. 단 FROM 절에서 조인을 통해 별칭을 얻으면 별칭으로 탐색 가능

    ```
    select t.members from Team t			// 성공 -> 컬렉션까지는 경로탐색 가능
    select t.members.username from Team t	// 실패 -> 컬렉션에서의 경로탐색은 불가
    // 만약 컬렉션에서 경로탐색을 하고싶다면?
    select m.username from Team t join t.members m	// 성공 -> m으로 컬렉션에 새로운 별칭이 등장하고 이 별칭으로부터 경로 탐색 가능
    ```

- ###### 경로 탐색을 사용한 묵시적 조인 시 주의사항

  - **항상 내부 조인**
  - 컬렉션은 경로 탐색의 끝. -> 컬렉션 내부 경로 탐색이 필요하다면 명시적으로 조인해서 **별칭**을 얻어야 한다
  - 경로 탐색은 주로 SELECT, WHERE 절에서 사용하지만 묵시적 조인으로 인해 SQL의 FROM절에 영향을 준다
  - 묵시적 조인은 한눈에 파악하기 힘드므로 **되도록 명시적 조인을 추천**

  <br>

- ###### 서브 쿼리 지원 

  - 서브쿼리는 WHERE, HAVING 절에서만 사용가능. SELECT, FROM 절 불가능 -> (하이버네이트 HQL 제외)

- ###### 조건식

  - ###### 타입 표현

    | 종류        | 설명                                                         | 예제                                                         |
    | ----------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
    | 문자        | 작은 따옴표로 구분<br />작은 따옴표를 문자에 표현하고 싶으면 '' 연속 두개 사용 | 'hello',<br />'she''s'                                       |
    | 숫자        | L(Long)<br />D(Double)<br />F(Float)                         | 10L<br />10D<br />10F                                        |
    | 날짜        | DATE {d 'yyyy-mm-dd'}<br />TIME {t 'hh-mm-ss'}<br />DATETIME {ts 'yyyy-mm-dd hh:mm:ss.f'} | {d '2020-02-02'}<br />{t '10-11-11'}<br />{ts '2020-12-12 01-12-12.123'} |
    | Boolean     | TRUE, FALSE                                                  |                                                              |
    | Enum        | 패키지명을 포함한 전체 이름 사용                             | jpabook.MemberType.Admin                                     |
    | 엔티티 타입 | 엔티티의 타입을 표현<br />주로 상속과 관련해 사용            | TYPE(m) = Member                                             |

  - **경로탐색연산** 연산자의 **우선순위가 가장 높다**

- ###### 컬렉션 식

  - 컬렉션에만 사용하는 특별한 기능으로 컬랙션은 컬렉션 식 이외에 다른 식을 사용할 수 없다
  - 빈 컬렉션 비교 식 : `{컬렉션 값 연관 경로} IS [NOT] EMPTY`
  - 컬렉션의 멤버 식 : `{엔티티나 값} [NOT] MEMBER [OF] {컬렉션 값 연관 경로}`

- ###### 스칼라 식

  - 숫자, 문자, 날짜, case, 엔티티 타입 같은 가장 기본적인 타입들
    - 수학 식, 문자 함수, 수학 함수, 날짜 함수

<br>

##### 다형성 쿼리

- JPQL로 부모 엔티티를 조회하면 그 자식 엔티티도 함께 조회한다

  ```java
  @Entity
  @Inheritance(stategy = InheritanceType.SINGLE_TABLE)	// 단일 테이블 전략
  @DiscriminatorColumn(name = "DTYPE")
  public abstract class Item { ... }
  
  @Entity
  @DiscriminatorValue("B")
  public class Book extends Item { 
  	private String author;
  }
  ```

- 다음과 같이 조회하면 Item의 자식도 함께 조회된다

  ```java
  List resultList = em.createQuery("select i from Item i").getResultList();
  ```

- TYPE : 엔티티의 상속 구조에서 조회 대상을 특정 자식 타입으로 한정할 때 주로 사용

- TREAT : JPA 2.1에 추가. 자바의 타입 캐스팅처럼 상속 구조의 부모를 특정 자식 타입으로 다룰 때 사용

  ```
  // JPQL 
  select i from Item i where treat(i as Book).author = 'kim'
  
  // SQL
  select i.* from Item i
  where 
  	i.DTYPE = 'B'
  	and i.author = 'kim'
  ```

<br>

##### 사용자 정의 함수 호출

- 문법 : `function_invocation::=FUNCTION(function_name {, function_arg}*)`

- 하이버네이트 구현체를 사용하면, **방언 클래스를 상속해서 구현**하고 사용할 데이터베이스 함수를 미리 등록해야한다

  ```java
  public class MyH2Dialect extends H2Dialect /* 방언 클래스 상속*/{
      public MyH2Dialect() {
          // 데이터베이스 함수 미리 등록
          registerFunction( "group_concat", new StandardSQLFunction
                          ("group_concat", StandardBasicTypes.STRING));
      }
  }
  ```

- `hibernate.dialect` in persistence.xml 에 해당 방언을 등록해야한다.

  ```xml
  <property name="hibernate.dialect" value="hello.MyH2Dialect" />
  ```

- `select group_concat(i.name) from Item i` 과 같이 축약해서 사용 가능

<br>

##### 기타 주의사항

- enum은 = 비교연산만 지원
- 임베디드 타입은 비교를 지원하지 않는다
- JPA 표준으로는 `''`를 길이가 0인 빈 문자열로 인정하지만, DB에 따라 NULL을 사용할 수도 있으니 주의
- NULL 정의
  - 조건을 만족하는 데이터가 하나도 없으면 NULL
  - NULL은 알 수 없는 값 -> 모든 수학적 계산 결과는 NULL
  - **NULL == NULL는 알 수 없다**
  - **NULL is null은 사용 가능**

<br>

##### 엔티티 직접 사용

##### 기본 키 값

- **객체 인스턴스**는 **참조값**으로 식별 & **테이블 로우**는 **기본 키 값**으로 식별
- JPQL에서 엔티티 객체를 직접 사용하면 **SQL로 변환**될 때 해당 엔티티의 **기본 키**를 사용한다
  - JPQL의 m -> SQL의 m.id
- 물론 JPQL에서 엔티티 대신 기본 키 값을 사용해도 같은 결과를 낼 수 있다

##### Named 쿼리 : 정적쿼리

###### JPQL 쿼리의 종류

- 동적 쿼리
  - `em.createQuery("select ..")`처럼 문자로 완성해서 직접 넘기는 것
  - 런타임에 특정 조건에 따라 JPQL을 동적으로 구성 가능
- 정적 쿼리
  - Named 쿼리 : 미리 정의한 쿼리에 이름을 부여해서 필요할 때 사용할 수 있다
    - Named 쿼리는 애플리케이션 로딩 시점에 JPQL 문법을 체크하고 미리 파싱해둔다
      -  오류 빨리 확인 가능
      - 사용하는 시점에 파싱된 결과를 재활용하므로 성능상 이점
      - Named 쿼리는 변하지 않는 정적 SQL이 생기므로 데이터베이스 조회 성능 최적화 도움
      - `@NamedQuery` 어노테이션을 사용해서 자바 코드 작성 or XML 문서에 작성 가능

<br>

### Criteria

- JPQL을 자바 코드로 작성하도록 도와주는 빌더 클래스 API

```java
// JPQL : select m from Member m

CriteriaBuilder cb = em.getCriteriaBuilder();	// Criteria 쿼리 빌더는 EntityManager나 EntityManagerFactory에서 얻을 수 있다

// Criteria 생성, 반환 타입 지정 가능
CriteriaQuery<Member> cq = cb.createQuery(Member.class);

Root<Member> m =cq.from(Member.class);	// 조회의 시작점이란 의미로 쿼리 루트라고 한다
cq.select(m);		// select 절 생성

TypeQuery<Member> query = em.createQuery(cq);
List<Member> members = query.getResultList();
```

- Tuple : Criteria에서 Map과 비슷한 튜플이라는 특별한 반환 객체를 제공한다
  - 튜플을 사용하려면 `cb.createTupleQuery()` or `cb.createQuery(Tuple.class)`로 Criteria를 생성해야 한다
  - 튜블은 튜플의 검색 키로 사용할 튜플 전용 별칭을 필수로 할당해야 한다 -> 선언해둔 튜플 별칭으로 데이터를 조회할 수 있다

- ###### Criteria 메타 모델 API

  - Criteria는 코드 기반이므로 컴파일 시점에 오류를 발견할 수 있고 `m.get("age")`같이 필드명 부분 등은 문자다. 그러므로 오타가 있더라도 컴파일 시점에 에러를 발견하지 못한다
  - 이런 부분까지 코드로 작성하려면 메타 모델 API를 사용하면 된다
  - 직접 작성하지 않고 코드 자동 생성기가 엔티티 클래스를 기반으로 메타 모델 클래스를 만들어 준다
    - 하이버네이트 구현체를 사용하면 `org.hibernate.jpamodelgen.JPAMetaModelEntityProcessor`를 사용하면 된다
    - 코드 생성기는 모든 엔티티 클래스를 찾아 **"엔티티명_(언더라인).java"** 모양의 메타 모델 클래스를 생성해준다

<br>

>### :heavy_exclamation_mark: 
>
>JPA Criteria는 너무 장황하고 복잡하다.
>
>반면에 비슷한 역할을 하는 QueryDSL은 코드기반이라는 장점을 가지고 있으면서 단순하다.
>
>또한, 결과 코드가 JPQL과 비슷해서 직관적으로 이해할 수 있다. 

<br>

### QueryDSL

- JPA Criteria를 대체할 수 있는 오픈소스 프로젝트

- 처음에는 HQL(하이버네이트 쿼리언어)을 코드로 작성할 수 있도록 해주는 프로젝트로 시작해서 지금은 JPA, JDO, JDBC, Lucene, Hibernate Search, 몽고DB, 자바 컬렉션등을 다양하게 지원 -> 특히 쿼리 데이터를 조회하는 기능에 특화

  ---

- ###### 기본 Q 생성

  - 쿼리 타입은 사용하기 편리하게 기본 인스턴스를 보관하고 있다
  - 만약 같은 엔티티 조인 or 서브쿼리에 사용하면 같은 별칭이 사용되므로 별칭을 직접 지정하도록 한다

- ###### 검색 조건 쿼리

  ```java
  JPAQuery query = new JPAQuery(em);
  QItem item = QItem.item;
  List<Item> list = query.from(item)
      .where(item.name.eq("좋은 상품")).and(item.price.gt(20000))
      .list(item);	// 조회할 프로젝션 지정
  ```

- ###### 결과 조회

  - 쿼리 작성이 끝나고 결과 조회 메소드를 호출하면 실제 데이터베이스를 조회한다
  - 보통 uniqueResult() <small> (결과 한 개 or null) </small> or list() <small> (결과 하나 이상 or empty collection) </small> 를 사용
  - 파라미터로 프로젝션 대상을 넘겨준다
  - 결과 조회 API는 `com.mysema.query.Projectable`에 정의

- ###### 프로젝션과 결과 반환

  - **프로젝션** : select 절에 **조회 대상**을 지정하는 것
    - 프로젝션 대상이 하나 : `query.from(item).list(item.name -> 하나)`
    - 여러 컬럼 반환과 튜플 
      - `com.mysema.query.Tuple` 내부 타입 사용
      - `query.from(item).list(item.name, item.price)` or `query.from(item).list(new QTuple(item.name, item.price))`

- ###### 빈 생성

  - 쿼리 결과를 엔티티가 아닌 특정 객체로 받고 싶으면 빈 생성(Bean Polulation) 기능을 사용
  - `com.mysema.query.types.Projections`를 사용해 다양하게 객체 생성 가능
    - 프로퍼티 접근 : `Projections.bean()`
    - 필드 직접 접근 : `Projections.fields()` 
    - 생성자 사용 : `Projections.constructor()`

- ###### 동적 쿼리

  - `com.mysema.query.BooleanBuilder` : 특정 조건에 따른 동적 쿼리 생성 

    ```java
    SearchParam param = new SearchParam();
    param.setName("이름");
    param.setPrice(10000);
    
    QItem item = QItem.item;
    
    BooleanBuilder builder = new BooleanBuilder();		// 조건 생성
    if(StringUtils.hasText(param.getName())) {
        builder.and(item.name.contains(param.getName()));
    }
    if(param.getPrice() != null) {
        builder.and(item.price.gt(param.getPrice()));
    }
    List<Item> result = query.from(item)
        .where(builder)		// 조건 적용
        .list(item);
    ```

- ###### 메소드 위임 (Delegate methods)

  - 쿼리 타입에 검색 조건을 직접 정의
    1. 정적 메소드 만들고 `@com.mysema.query.annotations.QueryDelegate` 어노테이션 속성으로 기능 적용 엔티티 지정
    2. 정적 메소드 1번째 파라미터 -> 대상 엔티티의 쿼리 타입, 나머지 -> 필요한 파라미터
    3. 쿼리타입의 메소드로써 사용

<br>

### 네이티브 SQL

- JPA는 특정 데이터베이스에 종속적인 기능은 지원하지 않기에 다양한 방법을 지원

  - ###### 특정 데이터베이스만 사용하는 함수

    - JPQL에서 네이티브 SQL 함수 호출
    - 하이버네이트의 경우, 데이터베이스 방언에 각 데이터베이스에 종속적인 함수들 정의 or 직접 함수 정의 가능

  - ###### 특정 데이터베이스만 지원하는 SQL 쿼리 힌트

    - 하이버네이트 포함 몇몇 JPA 구현체들이 지원

  - ###### 인라인 뷰<small>(From절에서 사용하는 서브쿼리)</small>, UNION, INTERSECT

    - 하이버네이트 지원 X, 일부 JPA 구현체 지원

  - ###### 스토어 프로시저

    - JPQL에서 스토어드 프로시저 호출 가능

  - ###### 특정 데이터베이스만 지원하는 방법

    - 특정 데이터베이스에 너무 종속적인 방법은 지원하지 않는다 -> 네이티브 SQL 사용



> :label: 다양한 이유로 JPQL을 사용할 수 없을 때 JPA는 SQL을 직접 사용할 수 있는 네이티브 SQL을 제공
>
> <br>
>
> ##### 네이티브 SQL vs JDBC API
>
> - 네이티브 SQL을 사용하면 엔티티를 조회할 수 있고 JPA가 지원하는 영속성 컨텍스트의 기능을 그대로 사용 가능
> - 반면에 JDBC API를 직접 사용하면 단순히 데이터의 나열을 조회할 뿐

<br>

##### 네이티브 SQL 사용

```java
// 결과 타입 정의 
public Query createNativeQuery(String sqlString, Class resultClass);

// 결과 타입을 정의할 수 없을 때 & 여러 값을 조회할 때
public Query createNativeQuery(String sqlString);

public Query createNativeQuery(String sqlString,
                              String resultSetMapping);		// 결과 매핑 사용
```

- `createNativeQuery(sql, resultClass)` : SQL 문자열만 직접 사용할 뿐이지 JPQL을 사용할 때와 같다

- 조회한 엔티티도 영속성 컨텍스트에서 관리

- **스칼라 값을 조회**했을 때는 영속성 컨텍스트가 관리하지 않는다

- `@SqlResultSetMapping` : 엔티티와 스칼라 값을 함께 조회하는 것처럼 **매핑이 복잡해질 떄 결과 매핑을 사용** 

  ```java
  /**
  	결과 매핑 사용
  */
  // 두 번째 파라미터로 결과 매핑 정보의 이름 사용	
  Query nativeQuery = createNativeQuery(sql, "memberWithOrderCount");	
  
  /* --------------------------------------------------- */
  
  /**
  	결과 매핑 정의
  */
  @Entity
  @SqlResultMapping(name = "memberWithOrderCount",
                   entities = {@EntityResult(entityClass = Member.class)},
                   columns = {@ColumnResult(name = "ORDER_COUNT")}
  )
  public class Member { ... }
  ```

- ##### 결과 매핑 어노테이션 

  - `@SqlResultSetMapping`

    | 속성     | 기능                                          |
    | -------- | --------------------------------------------- |
    | name     | 결과 매핑 이름                                |
    | entities | @EntityResult를 사용해서 엔티티를 결과로 매핑 |
    | columns  | @ColumnResult를 사용해서 컬럼을 결과로 매핑   |

  - `@EntityResult`

    | 속성                | 기능                                                  |
    | ------------------- | ----------------------------------------------------- |
    | entityClass         | 결과로 사용할 엔티티 클래스를 지정                    |
    | fields              | @FieldResult를 사용해서 결과 컬럼을 필드와 매핑       |
    | discriminatorColumn | 엔티티와 인스턴스 타입을 구분하는 필드(상속에서 사용) |

  - `@FieldResult`

    | 속성   | 기능               |
    | ------ | ------------------ |
    | name   | 결과를 받을 필드명 |
    | column | 결과 컬럼명        |

  - `@ColumnResult`

    | 속성 | 기능        |
    | ---- | ----------- |
    | name | 결과 컬럼명 |

<br>

#### Named 네이티브 SQL

- JPQL처럼 네이티브 SQL도 Named 네이티브 SQL을 사용해서 정적 SQL을 작성할 수 있다

- ###### 속성

  | 속성 (* == 필수) | 기능                                                         |
  | ---------------- | ------------------------------------------------------------ |
  | name *****       | 네임드 쿼리 이름                                             |
  | query *****      | SQL 쿼리                                                     |
  | hints            | 벤더 종속적인 힌트 <small>(SQL 힌트가 아닌 JPA 구현체의 힌트)</small> |
  | resultClass      | 결과 클래스                                                  |
  | resultSetMapping | 결과 매핑 사용                                               |

- 네이티브 SQL은 보통 JPQL로 작성하기 어려운 복잡한 SQL 쿼리를 작성하거나 SQL을 최적화해서 데이터베이스 성능을 향상할 때 사용
- 네이티브 SQL도 JPQL을 사용할 때와 마찬가지로 Query, TypeQuery(Named 네이티브 쿼리 한정)를 반환한다

#### <br> 스토어드 프로시저

- DB 내부에 저장된 일련의 SQL 명령문들을 **하나의 함수**처럼 실행하기 위한 쿼리의 집합

```sql
-- 구분 문자 -> SQL문에서 시작과 끝을 정의하기 위해 사용한다
DELIMITER	//

CREATE PROCEDURE proc_multiply (INOUT inParam INT, INOUT, outParam INT)
BEGIN
	SET outParam = inParam * 2;
END //
```

```java
// 스토어드 프로시저를 사용 
StoredProcedureQuery spq = em.createStoredProcedureQuery("proc_multiply");

// 프로시저에서 사용할 파라미터를 순서, 타입, 파라미터 모드 순으로 정의
spq.registerStoredProcedureParamter(1, Integer.class,
                                   ParameterMode.IN);
spq.registerStoredProcedureParamter(2, Integer.class,
                                   ParameterMode.OUT);

spq.setParameter(1, 100);
spq.execute();

Integer out = (Integer)spq.getOutputParameterValue(2);

```

- `@NamedStoredProcedureQuery` : 이름을 부여해서 사용하는 네임드 스토어드 프로시저

<br>

#### 객체지향 쿼리 심화

##### 벌크 연산

- `executeUpdate()` : 여러 데이터를 한 번에 수정하거나 삭제하는 연산 -> 벌크 연산으로 영향받은 엔티티 건수를 반환한다
- 단, 영속성 컨텍스트를 무시하고 데이터베이스에 직접 쿼리하는 점 주의
  - 벌크 연산 직후 엔티티를 사용한다면, `em.refresh()`를 사용해 데이터베이스에서 엔티티를 다시 조회한다
- 가장 실용적인 해결책은 **벌크 연산을 가장 먼저 실행하는 것**
- **벌크 연산 수행 후 영속성 컨텍스트 초기화**
  - 이후 엔티티를 조회할 때 벌크 연산이 적용된 데이터베이스에서 엔티티 조회

##### 영속성 컨텍스트와 JPQL

- JPQL로 조회한 엔티티와 영속성 컨텍스트

  - JPQL로 조회한 엔티티가 영속성 컨텍스트에 이미 있으면 JPQL로 데이터베이스에서 **조회한 결과를 버리고 대신에 영속성 컨텍스트에 있는 엔티티를 반환한다**

    ###### :question: 왜 새로 조회한 엔티티 대신 기존에 사용하던 영속성 컨텍스트의 엔티티를 사용할까?

    	-  영속성 컨텍스트에 수정 중인 데이터가 사라질 수 있으므로 위험하다 ( **영속 상태인 엔티티의 동일성 보장** )

