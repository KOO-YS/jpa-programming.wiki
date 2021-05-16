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
- SQL을 추상화했기 때문에 **특정 데이터베이스에 의존적이지 않다** -> *데이터베이스 방언만 변경*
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
  - **단일 값 연관 경로** : *묵시적으로 내부 조인 발생*. 계속 탐색할 수 있다
  - **컬렉션 값 연관 경로** : *묵시적으로 내부 조인 발생*. 더는 탐색할 수 없다. 단 FROM 절에서 조인을 통해 별칭을 얻으면 별칭으로 탐색 가능

