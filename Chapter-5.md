<br>



# 05 연관관계 매핑 기초

<small>객체의 참조와 테이블의 외래 키를 매핑하는 것이 이 장의 목표</small>

<br>

#### 단방향 연관관계

연관관계 중에서 다대일(N:1) 관계

> ##### 예시 가정
>
> - 회원과 팀이 있다
> - 회원은 하나의 팀에만 소속될 수 있다
> - 회원과 팀은 다대일 관계

- ##### 객체 연관관계

  - 참고(주소)로 연관관계를 맺는다
  - **객체 그래프 탐색** : 객체는 참조를 사용해서 연관관계를 탐색할 수 있다
  - 회원 객체는 Member.team 필드(멤버 변수)로 팀 객체와 연관 관계를 맺는다
  - `회원 객체 -> 팀 객체` 는 **단방향 관계**
    - 회원은 필드를 통해 팀을 알 수 있지만, 팀은 회원을 알 수 없다

- #####  테이블 연관관계

  - 외래 키로 연관관계를 맺는다
  - **JOIN** : 데이터베이스는 외래 키를 사용해서 연관관계를 탐색할 수 있다 
  - 회원 테이블은 TEAM_ID **외래 키**로 팀 테이블과 연관관계를 맺는다
  - `회원 테이블 <-> 팀 테이블`은 **양방향 관계**
    - 회원 테이블은 TEAM_ID 외래 키를 통해 회원과 팀을 조인할 수 있고, 반대로 팀도 회원을 조회할 수 있다 ( **JOIN** )

- ##### 객체 연관관계와 테이블 연관관계의 가장 큰 차이

  - 참조를 통한 연관관계는 언제나 **단방향**
  - 객체간의 연관관계를 양방향으로 만들고 싶으면 반대쪽에도 필드를 추가해서 참조를 보관
  - **"서로 다른 단방향 관계 2개가 생긴다"**

<br>

#### 연관관계 매핑 어노테이션

---

##### @JoinColumn

- 외래 키를 매핑할 때 사용

- ##### 속성

  - **name** : 매핑할 외래 키 이름
  - **referencedColumnName** : 외래 키가 참조하는 대상 테이블의 컬럼명
  - **foreignKey(DDL)** : 외래 키 제약조건을 직접 지정할 수 있다 (테이블 생성 시만 사용)  
  - **unique, nullable, insertable, updatable, columnDefinition, table . . .**

---

##### @ManyToOne

- 다대일 관계에서 사용

- ##### 속성

  - **optional** : false로 설정하면 연관된 엔티티가 항상 있어야한다 (default : true)

  - **fetch** : 글로벌 패치 전략 설정

  - **cascade** : 영속성 전이 기능

  - **targetEntity** : 연관된 엔티티의 타입 정보를 설정 (컬렉션의 제네릭 같은 역할)

    ```java
    @OneTOMany
    private List<Member> members;
    
    @OneToMany(TargetEntity=Member.class)	// 타입 정보
    private List members;
    ```

<br>

#### 연관관계 사용

- ##### 저장

  - JPA는 참조한 팀의 식별자를 외래 키로 사용해서 적절한 등록 쿼리를 생성한다

    ```java
    Team team1 = new Team("team1", "팀1");
    em.persist(team1);
    
    Member member1 = new Member("member1", "회원1");
    member1.setTeam(team1);
    em.persist(member1);	// 연관관계 설정
    
    Member member2 = new Member("member1", "회원2");
    member2.setTeam(team1);
    em.persist(member2);	// 연관관계 설정
    
    /* JPA에서 엔티티를 저장할 때 연관된 모든 엔티티는 영속 상태여야한다 */
    ```

- ##### 조회

  - ###### 연관관계가 있는 엔티티를 조회하는 방법

    - 객체 그래프 탐색

      - 객체를 통해 연관된 엔티티를 조회

        ```java
        Member member1 = em.find(Member.class, "member1");
        Team team = member1.getTeam();		// 객체 그래프 탐색
        ```

    - 객체지향 쿼리 사용 <small>JPQL</small>

      ```java
      String jpql = "select m from Member m join m.team t where t.name=:teamName";
      
      List<Member> resultList = em.createQuery(jpql, Member.class)
          .setParameter("teamName", "팀1")
          .getResultList();		// 회원 리스트 검색
      ```

- ##### 수정

  - 수정을 위한 메소드는 따로 없다
  - 엔티티의 값만 변경해둔다면 (or 연관관계를 수정한다면), 트랜잭션을 커밋할 때 플러시가 일어나면서 변경 감지 기능이 작동 -> 데이터베이스에 자동 반영

- ##### 연관관계 제거

  ```java
  Member member1 = em.find(Member.class, "member1");
  member1.setTeam(null);		// 연관관계 제거
  ```

<br>

#### 양방향 연관관계

- 양방향의 장점 : 반대방향으로 객체 그래프 탐색 기능이 추가

- `mappedBy` 속성 : 양방향 매핑일 때 사용

  ```java
  /* 회원 엔티티 */
  public class Member{
      @ManyToOne
      @JoinColumn(name="TEAM_ID")
      private Team team;
  }
  	
  /* 팀 엔티티 */
  public class Team{
      @OneToMany(mappedBy="team")
      private List<Member> members = new ArrayList<>();
  }
  ```

  - `@OneToMany`뿐만 아니라 `mappedBy`까지 붙여주는 이유는?
    - **객체**는 양방향 연관관계를 가지는 것이 아니라 **단방향 연관관계 2개를 엮어서 양방향처럼 보이게 한다**. 그와 다르게 **테이블은 외래 키 하나로 두 테이블의 연관관계를 관리한다**
    - 엔티티를 양방향 연관관계로 설정하면 객체의 참조는 둘인데 외래 키는 하나여서 **둘 사이에 차이가 발생**
      - **연관관계의 주인** : 둘 사이의 차이로 인해 JPA에서는 두 객체 연관관계 중 하나를 정해서 테이블의 외래 키를 관리

<br>

- ##### 양방향 매핑의 규칙 : 연관관계의 주인

  - ##### 양방향 연관관계 매핑 시 지켜야 할 규칙

    - 두 연관관계 중 하나를 연관관계 주인으로 정해야한다
    - **연관관계의 주인**만이 데이터베이스 연관관계와 매핑되고 **외래 키를 관리**할 수 있다
    - **주인이 아닌 쪽**은 **읽기만 가능** :arrow_forward: `mappedBy`를 이용해 주인을 지정해줘야 한다

  - **연관관계의 주인** : 외래 키가 있는 곳

    - 비즈니스 로직상 더 중요하다고 연관관계의 주인으로 선택하면 안된다! -> 단순한 외래 키 관리자 의미 

    > 데이터베이스 테이블의 다대일, 일대다 관계에서는 항상 '다'쪽이 외래 키를 가진다
    >
    > 다 쪽인 `@ManyToOne`은 항상 연관관계의 주인이 되므로 mappedBy를 설정할 수 없다

<br>

#### 양방향 연관관계의 주의점

많이 하는 실수 :question: 연관관계의 주인에는 갑을 입력하지 않고 주인이 아닌 곳에만 값을 입력하는 것

1. 양방향 연관관계는 연관관계의 주인이 외래 키를 관리해서 주인이 아닌 방향은 값을 설정하지 않아도 데이터베이스에 외래 키 값이 정상 입력된다 

   ##### But, 객체 관점에서 양쪽 방향에 모두 값을 입력해주는 것이 가장 안전하다

2. **객체 연관관계를 변경할 때 기존의 관계를 제거한 후** 코드를 수정해야 한다
3. *무한루프*  & Lombok 주의 
   - 서로를 호출하면 무한루프에 빠지기 쉬우며 엔티티를 JSON으로 변환할 때나 롬복을 사용할 때 자주 발생
   - JSON 라이브러리들은 보통 무한루프에 빠지지 않도록 어노테이션이나 기능 제공

<br>