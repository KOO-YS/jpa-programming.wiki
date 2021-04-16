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

  

