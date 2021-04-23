<br>



# 06 다양한 연관관계 매핑

<br>

##### 엔티티의 연관관계를 매핑할 때 고려사항

- 다중성
  - 다대일, 일대다, 일대일, 다대다
- 단방향, 양방향 
  - 단방향 : 객체 관계에서 한 쪽만 참조한다
  - 양방향 : 서로 참조
- 연관관계의 주인

<br>

#### 다대일

- 데이터베이스 테이블의 일(1),다(N) 관계에서 외래 키는 항상 **다**쪽에 있다
- 따라서 객체 양방향 관계에서 연관관계의 주인은 항상 **다**쪽이다
- 양방향 연관관계는 항상 서로를 참조해야 한다

#### 일대다

- 일대다 관계는 엔티티를 하나 이상 참조할 수 있으므로 자바 컬렉션인 Collection, List, Set, Map 중에 하나를 사용해야 한다 

- ##### 일대다 단방향 매핑의 단점

  - 매핑한 객체가 관리하는 외래 키가 다른 테이블에 있다
  - 엔티티를 매핑한 테이블이 아닌 다른 테이블의 외래 키를 관리해야 한다

#### 일대일

- 일대일 관계는 주 테이블이나 대상 테이블 둘 중 어느 곳이나 외래 키를 가질 수 있다
  - 주 테이블에 외래 키
    - 객체지향 개발자들이 선호
    - **장점** : 주 테이블이 외래 키를 가지고 있으므로 주 테이블만 확인해도 대상 테이블과 연관관계가 있는지 알 수 있다
  - 대상 테이블에 외래 키
    - 전통적인 데이터베이스 개발자들이 선호
    - **장점** : 일대일에서 일대다로 변경할 때 테이블 구조를 그대로 유지 가능

#### 다대다

- 관계형 데이터베이스는 정규화된 테이블 2개로 다대다 관계를 표현할 수 없다

- 다대다 -> 일대다, 다대일 관계로 풀어내는 연결 테이블을 사용한다

- ##### [다대다] `@ManyToMany` 

  (Member : Product 연결) 

  ```java
  @ManyToMany
  @JoinTable(name = "MEMBER_PRODUCT",
            joinColumns = @JoinColumn(name = "MEMBER_ID"),
            inverseJoinColumns = @JoinColumn(name = "PRODUCT_ID"))
  private List<Product> products = new ArrayList<Product>();
  ```

  - `@JoinTable.name` : 연결 테이블 지정
  - `@JoinTable.joinColumns` : 현재 방향인 **회원**과 매핑할 조인 컬럼 정보를 지정
  - `@JoinTable.inverseJoinColumns` : 반대 방향인 **상품**과 매핑할 조인 컬럼 정보 지정

- 연결 테이블에 컬럼을 추가하면 더이상 `@ManyToMany`를 사용할 수 없다 -> 추가 컬럼이 필요한 경우 **매핑하는 연결 엔티티를 만들어야 한다**

- ##### [다대다] `@IdClass` 

  ```java
  @Entity
  @IdClass(MemberProductId.class)
  public class MemberProduct {
      @Id
      @ManyToOne
      @JoinColumn(name = "MEMBER_ID")
      private Member member;		// MemberProductId.member와 연결
  
  	@Id
      @ManyToOne
      @JoinColumn(name = "PRODUCT_ID")
      private Product product;		// MemberProductId.product와 연결
      
      // 추가 필드
  }
  /* 식별자 클래스 */
  public class MemberProductId implements Serialzable {
      private String member;
      private String product;
      
      // hashCode, equals ...
  }
  ```

  - `@Id`(기본 키) + `@JoinColumn`(외래 키) 한꺼번에 매핑

  - ##### `@IdClass` 복합 기본 키 설정

    - JPA에서 복합 키를 사용하려면 **식별자 클래스**를 지정하면 된다

      - ##### 복합키를 위한 식별자 클래스 특징

        - Serializable을 구현해야 한다
        - equals와 hashCode 메소드를 구현해야 한다
        - 기본 생성자가 있어야 한다
        - public 클래스이어야 한다
        - `@IdClass`를 사용하는 방법 외에 `@EmbeddedId`를 사용하는 방법도 있다

  - ##### 대리 키

    - 복잡한 복합 키 대신 사용할 수 있는 기본 키 생성 전략
    - **연결 엔티티를 생성**해 
      - **대리 키를 Long 값**으로 사용하고
      - 연결할 **두 엔티티의 기본키를 외래키로 참조**한다 

- ##### 다대다 연관관계 정리

  - **식별 관계** : 받아온 식별자를 **(기본키 + 외래키)**로 사용
  - **비식별 관계** :  **받아온 식별자는 외래키**로만 사용하고, **새로운 식별자를 추가**