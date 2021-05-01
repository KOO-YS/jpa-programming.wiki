<br>



# 07 고급 매핑

<br>

#### 상속 관계 매핑

- 관계형 데이터베이스에는 객체지향 언어에서 다루는 상속이라는 개념이 없기 때문에 **슈퍼타입-서브타입 관계(Super-Type Sub-Type Relationship)**라는 모델링 기법이 **객체의 상속 개념과 가장 유사**하다

- ORM에서 이야기하는 상속 관계 매핑은 객체의 상속 구조와 데이터베이스의 슈퍼타입 서브타입 관계를 매핑하는 것이다 

- ##### 슈퍼타입 서브타입 논리 모델을 실제 물리 모델인 테이블로 구현하는 방법

  1. **각각의 테이블로 변환** 

     - 각각을 모두 테이블로 만들고 **조인**으로 조회

     - 엔티티 각각을 모두 테이블로 만들고 자식이 부모 테이블의 기본 키를 받아서 `기본키+외래키`로 사용하는 전략
     - 객체의 경우 타입 구분이 되지만, 테이블에는 타입을 구분하는 컬럼을 추가해야  한다

  2. **통합 테이블로 변환** 
     - 테이블을 하나만 사용해서 통합. 단일 테이블 전략
     
  3. **서브타입 테이블로 변환** 
  - 서브 타입마다 하나의 테이블을 만듦. 구현 클래스마다 테이블 전략

  

#### 조인 전략 (Joined Strategy)

- 엔티티 각각을 모두 테이블로 만들고 자식 테이블이 부모 테이블의 기본 키를 받아서 기본 키 + 외래 키로 사용하는 전략

- 객체는 타입으로 구분할 수 있지만 테이블은 타입의 개념이 없어서 **타입을 구분하는 컬럼을 추가해야한다** 

- ```java
  @Entity
  @inheritance(strategy = InheritanceType.JOINED) // 상속 매핑 부모 클래스에 사용 -> 매핑전략 : 조인
  @DiscriminatorColumn(name = "DTYPE")			// 부모 클래스에 구분 컬럼. 이 컬럼으로 저장된 자식 테이블을 구분 가능
  public abstract class Item {
      
      @Id @GeneratedValue
      @Column(name = "ITEM_ID")
      private Long id;
      
      ...
  }
  
  @Entity
  @DiscriminatorValue(name = "A")				// 엔티티를 저장할 때 구분 컬럼에 입력할 값을 지정
  public class Album extends Item {
      private String artist;
      ...
  }
  
  @Entity
  @DiscriminatorValue(name = "M")
  public class Movie extends Item {
      private String director;
      ...
  }
  
  @Entity
  @DiscriminatorValue("B")
  // 기본값으로 자식 테이블은 부모 테이블의 ID 컬럼명을 그대로 사용하는데, 만약 자식 테이블의 기본 키 컬럼명을 변경하고 싶을 때 사용
  @PrimaryKeyJoinColumn(name = "BOOK_ID")		// ID 재정의
  public class Book extends Item {
      private String author;
      ...
  }
  ```

- ##### 장점

  - 테이블이 정규화된다
  - 외래 키 참조 무결성 제약조건을 활용할 수 있다
  - 저장공간을 효율적으로 사용한다

- ##### 단점

  - 조회할 때 조인이 많이 사용되므로 성능이 저하될 수 있다
  - 조회 쿼리가 복잡하다
  - 데이터를 등록할 때 INSERT SQL을 두 번 실행한다

- ##### 특징

  - JPA 표준 명세에는 구분 컬럼을 사용하도록 하지만, 하이버네이트 포함 몇 구현체는 구분컬럼 `@DiscriminatorColumn` 없이도 동작한다

<br>

#### 단일 테이블 전략 (Single Table Strategy)

- 테이블을 하나만 사용

- 테이블 하나에 모든 것을 통합하므로 **구분 컬럼을 필수로 사용해야 한다**

- ```java
  @Entity
  @inheritance(strategy = InheritanceType.SINGLE_TABLE) 
  @DiscriminatorColumn(name = "DTYPE")
  public abstract class Item {
      
      @Id @GeneratedValue
      @Column(name = "ITEM_ID")
      private Long id;
      
      ...
  }
  
  @Entity
  @DiscriminatorValue(name = "A")		
  public class Album extends Item { ... }
  
  @Entity
  @DiscriminatorValue(name = "M")
  public class Movie extends Item { ... }
  
  @Entity
  @DiscriminatorValue("B")
  public class Book extends Item { ... }
  
  ```

- ##### 장점

  - 조인이 필요 없으므로 일반적으로 조회 성능이 빠르다
  - 조회 쿼리가 단순하다

- ##### 단점

  - 자식 엔티티가 매핑한 컬럼은 모두 null을 허용해야 한다
  - 단일 테이블에 모든 것을 저장하므로 테이블이 커질 수 있다

- ##### 특징

  - 구분 컬럼을 꼭 사용해야 한다. 따라서 `@DiscriminatorColumn`을 꼭 설정해야 한다
  - `@DiscriminatorValue`를 저장하지 않으면 기본으로 엔티티 이름을 사용한다

<br>

#### 구현 클래스마다 테이블 전략 (Table-per-Concrete-Class Strategy)

- 자식 엔티티마다 테이블을 만들고, 자식 테이블 각각에 필요한 컬럼이 모두 있다

- ```java
  @Entity
  @Inheritance(strategy = InheritanceType.TABLE_PER_CLASS)
  public abstract class Item {
      
      @Id @GeneratedValue
      @Column(name = "ITEM_ID")
      private Long id;
      ...
  }
  
  @Entity
  @DiscriminatorValue(name = "A")		
  public class Album extends Item { ... }
  
  @Entity
  @DiscriminatorValue(name = "M")
  public class Movie extends Item { ... }
  
  @Entity
  @DiscriminatorValue("B")
  public class Book extends Item { ... }
  ```

- ##### 장점

  - 서브 타입을 구분해서 처리할 때 효과적
  - not null 제약조건을 사용할 수 있다

- ##### 단점

  - 여러 자식 테이블을 함께 조회할 때 성능이 느림 (SQL에 UNION을 사용해야 한다)
  - 자식 테이블을 통합해서 쿼리하기 어렵다
  - *일반적으로 추천하지 않는 전략*

- ##### 특징

  - 구분 컬럼을 사용하지 않는다

<br>

#### @MappedSuperclass

- **부모 클래스는 실제 테이블과 매핑하지 않고**, 부모 클래스를 상속받는 자식 클래스에게 매핑 정보만 제공하고 싶으면 `@MappedSuperclass`를 사용하면 된다

- ```java
  /*
  * 객체들이 주로 사용하는 공통 매핑 정보를 정의
  */
  @MappedSuperclass
  public abstract class BaseEntity {
      
      @Id @GeneratedValue
      private Long id;
      private String name;
      ...
  }
  
  @Entity		
  public class Member extends BaseEntity { 
  	// ID, NAME 상속
      ... // 기타 필드
  }
  
  @Entity		
  public class Seller extends BaseEntity { 
  	// ID, NAME 상속
      ... // 기타 필드
  }
  ```

- `@AttributeOverrides`, `@AttributeOverride` : 부모로부터 물려받은 매핑 정보 재정의

- `@AttributeOverrides` ,`@AttributeOverride` : 연관관계 재정의

- ##### 특징

  - 테이블과 매핑되지 않고 자식 클래스에 엔티티의 매핑 정보를 상속하기 위해 사용
  - `@MappedSuperclass`로 지정한 클래스는 엔티티가 아니므로 em.find()나 JPQL에서 사용할 수 없다
  - 이 클래스를 직접 생성해서 사용할 일은 거의 없으므로 추상 클래스로 만드는 것을 권장
  - 테이블과 관계 없이 단순히 엔티티가 공통으로 사용하는 매핑 정보를 모아주는 역할

<br>

#### 복합 키와 식별 관계 매핑

<br>

##### 식별 관계 vs 비식별 관계

- 데이터베이스 테이블 사이에 관계는 외래 키가 기본 키에 포함되는지 여부에 따라 식별 관계와 비식별 관계로 구분

- ##### 식별관계 (Identifying Relationship)

  - 부모 테이블의 기본 키를 내려받아서 **자식 테이블의 기본 키 + 외래 키**로 사용하는 관계

- ##### 비식별관계 (Non-Identifying Relationship)

  - 부모 테이블의 기본 키를 받아서 **자식 테이블의 외래 키**로만 사용하는 관계 
  - **필수적 비식별 관계(Mandatory)** : 외래 키에 NULL을 허용하지 않는다. 연관관계를 필수적으로 맺어야 한다
  - **선택적 비식별 관계(Optional)** : 외래 키에 NULL을 허용한다. 연관관계를 맺을지 말지 선택할 수 있다

 <br>

#### 복합 키 : 비식별 관계 매핑

- 기본 키를 구성하는 **식별자 필드가 하나** : 보통 자바의 기본 타입을 사용하므로 필드로 비교 가능

- 기본 키를 구성하는 **식별자 필드가 2개 이상** : 별도의 식별자 클래스와 `equals`와 `hashCode`를 구현해서 **동등성 비교**가 필요 

- ##### @IdClass

  - ##### @IdClass 식별자 클래스의 조건

    - **식별자 클래스의 속성명**과 **엔티티에서 사용하는 식별자의 속성명**이 같아야 한다
    - Serializable 인터페이스를 구현해야 한다
    - equals, hashCode를 구현해야 한다
    - 기본 생성자가 있어야 한다
    - 식별자 클래스는 public이어야 한다

- ##### @EmbeddedId

  - ```java
    /*
    * 식별자 클래스 선언
    */
    @Embeddable
    public class ParentId implements Serializable {
     	@Column(name = "PARENT_ID1")
        private String id1;
        
        @Column(name = "PARENT_ID2")
        private String id2;
        
        // equals & hashCode
    }
    
    /*
    * 엔티티에 식별자 클래스 적용
    */
    @Entity
    public class Parent {
        @EmbeddedId			// 식별자 클래스를 기본 키에 직접 매핑
        private ParentId id;
        
        ...
    }
    ```

  - ##### @EmbeddedId 식별자 클래스 조건

    - **@Embeddable 어노테이션**을 붙여주어야 한다
    - Serializable 인터페이스를 구현해야 한다
    - equals, hashCode를 구현해야 한다
    - 기본 생성자가 있어야 한다
    - 식별자 클래스는 public이어야 한다

 <br>

#### 복합 키 : 식별 관계 매핑

- ##### @IdClass

  - 식별자 매핑인 `@Id`와 연관관계 매핑인 `@ManyToOne` -> (`@JoinColumn`)을 같이 사용하면 된다

  - ```java
    // 부모
    @Entity
    public class Parent {
        @Id @Column(name = "PARENT_ID")
        private String id;
    }
    
    // 자식
    @Entity
    @IdClass(ChildId.class)
    public class Child {
        
        @Id 								// 식별자 매핑
        @ManyToOne						
        @JoinColumn(name = "PARENT_ID")		// 연관관계 매핑
        // -> 식별관계는 기본 키와 외래 키를 같이 매핑해야 한다
        public Parent parent;
        
        @Id @Column(name = "CHILD_ID")
        private String childId;
    }
    
    // 자식의 ID
    public class ChildId implements Serializable {
        private String parent;
        private String childId;
    }
    ```

- ##### @EmbeddedId

  - `@MapsId`를 사용해야 한다 

  - @MapsId

    - 외래키와 매핑한 연관관계를 기본 키에서도 매핑하겠다는 뜻
      - @MapsId의 속성 값은 @EmbeddedId를 사용한 식별자 클래스의 기본 키 필드를 지정

  - ```java
    // 부모
    @Entity
    public class Parent {
        @Id @Column(name = "PARENT_ID")
        private String id;
    }
    
    // 자식
    @Entity
    @IdClass(ChildId.class)
    public class Child {
        
        @EmbeddedId
        private ChildId id;
        
        @MapsId("parentId")				// @IdClass와 다르게 @Id 대신 @MapsId를 사용
        @ManyToOne
        @JoinColumn(name = "PARENT_ID")
        public Parent parent;
    }
    
    // 자식의 ID
    @Embeddable
    public class ChildId implements Serializable {
        private String parentId;		// @MapsId("parentId")로 매핑
        private String childId;
    }
    ```


<br>

#### 일대일 식별 관계

- 일대일 식별 관계는 자식 테이블의 기본 키 값으로 부모 테이블의 기본 키 값만 사용한다 -> 부모 테이블의 기본 키가 복합 키가 아니면 자식 테이블의 기본 키는 복합키로 구성하지 않아도 된다

- ```java
  // 부모
  @Entity
  public class Board {
      @Id @GeneratedValue
      @Column(name = "BOARD_ID")
      private Long id;
      
      @OneToOne (mappedBy = "board")
      private BoardDetail boardDetail;
  }
  // 자식
  @Entity
  public class BoardDetail {
      @Id
      private Long boardId;
      
      @MapsId
      @OneToOne
      @JoinColumn(name = "BOARD_ID")
      private Board board;  
  }
  ```

  <br>

##### 식별, 비식별 관계의 장단점

- ##### 데이터베이스 설계 관점에서는 비식별 관계를 선호

  - 식별 관계는 기본 키를 자식 테이블로 전파하면서 자식 테이블의 기본 키 컬럼이 늘어나고, 조인할 때 SQL이 복잡해지고 기본 키 인덱스가 불필요하게 커진다
  - 식별 관계는 2개 이상의 컬럼을 합해서 복합 기본 키를 만들어야 하는 경우가 많다
  - 식별 관계를 사용할 때 기본 키로 비즈니스 의미가 있는 자연 키 컬럼을 조합해야 하는 경우가 많다. 반면 **비식별 관계는 비즈니스와 전혀 관계 없는 대리 키를 주로 사용**한다.   

- ##### 객체 관계 매핑의 관점에서도 비식별 관계를 선호

  - 일대일 관계 제외 식별 관계는 2개 이상의 컬럼을 묶은 복합 기본 키를 사용해야하고, **별도의 복합 기본 키 클래스를 추가로 만들어야 한다**
  - 비식별 관계의 기본 키는 주로 대리 키를 사용하는데 JPA는 `@GenerateValue`처럼 편리한 대리키 생성 방법을 제공한다

<br>

> ##### *비식별 관계를 사용하고 기본 키는 Long 타입의 대리 키 사용을 추천한다*

<br>

#### 조인 테이블

- 데이터베이스 테이블의 연관관계를 설계하는 방법

  - 조인 컬럼 사용 (외래 키)
  - 조인 테이블 사용 (테이블 사용)

- `@JoinColumn` : 객체와 테이블을 매핑할 때 조인 컬럼

- `@JoinTable` : 조인 테이블 매핑

- ###### 일대일 조인 테이블

- ###### 다대일 조인 테이블

- ###### 다대다 조인 테이블

<br>

#### 엔티티 하나에 여러 테이블 매핑

- `@SecondaryTable` : 한 엔티티에 여러 테이블을 매핑

- ```java
  @Entity
  @Table(name = "BOARD")		// board(boardId) 매핑
  @SecondaryTable(name = "BOARD_DETAIL",	// board_detail(content) 매핑
                 pkJoinColumns = @PrimaryKeyJoinColumn(name = "BOARD_DETAIL_ID"))
  public class Board {
      
      @Id @GeneratedValue
      @Column(name = "BOARD_ID")
      private Long id;
      
      @Column(table = "BOARD_DETAIL")		// BOARD_DETAIL 테이블의 컬럼과 매핑
      private String content;
      
      // 테이블을 지정하지 않으면 기본 테이블 BOARD에 매핑
      private String title;
  }
  ```

- **@SecondaryTable.name** : 매핑할 다른 테이블 이름

- **@SecondaryTable.pkJoinColumns** : 매핑할 다른 테이블의 기본 키 컬럼 속성

- *테이블당 엔티티를 각각 만들어서 일대일 매핑하는 방법을 권장 -> 최적화가 어려움*

