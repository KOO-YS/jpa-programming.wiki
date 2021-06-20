<br>



# 14 컬렉션과 부가 기능

<br>

###### JPA가 지원하면 컬렉션의 종류와 중요한 부가 기능

- **컬렉션** : 다양한 컬렉션과 특징을 설명
- **컨버터** : 엔티티의 데이터를 변환해서 데이터베이스에 저장
- **리스너** : 엔티티에서 발생한 이벤트를 처리
- **엔티티 그래프** : 엔티티를 조회할 때 연관된 엔티티들을 선택해서 함께 조회

<br>



#### 컬렉션

- JPA는 자바에서 기본으로 제공하는 Collection, List, Set, Map 컬렉션을 지원한다

- ##### 컬렉션을 사용할 수 있는 경우

  - `@OneToMany`, `@ManyToMany`를 사용해서 일대다나 다대다 엔티티 관계를 매핑할 때
  - `@ElementCollection`을 사용해서 값 타입을 하나 이상 보관할 때

- ##### 자바 컬렉션 인터페이스 특징

  - Collection : 자바가 제공하는 **최상위 컬렉션**. 하이버네이트는 중복을 허용하고 순서를 보장하지 않는다고 가정
  - Set : 중복을 허용하지 않는 컬렉션. 순서를 보장하지 않는다
  - List : 순서가 있는 컬렉션. 순서 보장, 중복 허용
  - Map : Key, Value 구조로 되어 있는 특수한 컬렉션

<br>



#### JPA와 컬렉션

- 하이버네이트는 엔티티를 영속 상태로 만들 떄 컬렉션 필드를 하이버네이트에서 준비한 컬렉션으로 감싸서 사용

  ```java
  @Entity
  public class Team {
      @Id
      private String id;
      
      @OneToMany
      @JoinColumn
      private Collection<Member> members = new ArrayList<Member>();
      ...
  }
  
  //--------
  
  Team team = new Team();
  
  System.out.println("before persist "+team.getMembers().getClass());
  // -> class java.util.ArrayList
  
  em.persist(parent);
  
  System.out.println("after persist "+team.getMembers().getClass());
  // -> class org.hibernate.collection.internal.PersistentBag -> 하이버네이트가 제공하는 타입
  ```

  - 하이버네이트는 컬렉션을 효율적으로 관리하기 위해 엔티티를 영속 상태로 만들 때 원본 컬렉션을 감싸고 있는 내장 컬렉션을 생성해서 이 내장 컬렉션을 사용하도록 참조를 변경한다
  - 하이버네이트가 제공하는 내장 컬렉션은 원본 컬렉션을 감싸고 있어서 레퍼 컬렉션으로도 부른다

- ##### 하이버네이트 내장 컬렉션과 특징

  | 컬렉션 인터페이스   | 내장 컬렉션    | 중복 허용 | 순서 보관 |
  | ------------------- | -------------- | --------- | --------- |
  | Collection, List    | PersistenceBag | O         | X         |
  | Set                 | PersistenceSet | X         | X         |
  | List + @OrderColumn | PersistentList | O         | O         |

<br>

- Collection, List

  - 엔티티를 추가할 때 중복된 엔티티가 있는지 비교하지 않고 단순히 저장만 하면 된다.
  - 엔티티를 추가해도 지연 로딩된 컬렉션을 초기화하지 않는다

- Set

  - 중복을 허용하지 않으므로 add() 메소드로 객체를 추가할 때 마다 equals() 메소드로 같은 객체가 있는지 비교한다
  - Set은 엔티티를 추가할 때 중복된 엔티티가 있는지 비교해야 하기 때문에 엔티티를 추가할 때 지연 로딩된 컬렉션을 초기화한다

- List + @OrderColumn

  - List 인터페이스에 @OrderColumn을 추가하면 순서가 있는 특수한 컬렉션으로 인식

  - 순서가 있다 == 데이터베이스에 순서 값을 저장해서 조회할 때 사용한다는 의미

  - ###### @OrderColumn의 단점

    - List를 변경하면 연관된 많은 위치 값을 변경해야 한다
    - 중간에 순서 값이 없으면 조회한 List에는 NULL 값이 보관된다 -> 컬렉션 순회 시, 에러 발생

- @OrderBy

  - 데이터베이스의 ORDER BY절을 사용해서 컬렉션을 정렬한다 -> 순서용 컬럼을 매핑하지 않아도 된다

  - 모든 컬렉션에 사용 가능

    ```java
    @Entity
    public class Team {
        ...
        
        @OneToMany(mappedBy = "team")
        @OrderBy("username desc, id asc")	// 엔티티 필드를 대상
        private Set<Member> members = new HashSet<>();
            
    }
    ```

  - 하이버네이트는 Set에 @OrderBy를 적용해서 결과를 조회하면 순서를 유지하기 위해 HashSet 대신에 LinkedHashSet을 내부에서 사용한다

- ###### @Converter

  - 엔티티의 데이터를 변환해서 데이터베이스에 저장할 수 있다

    > **예시**
    >
    > 자바의 boolean 타입을 저장
    >
    > 데이터베이스에선 방언에 따라 다르지만 저장될 때 0 또는 1인 숫자로 저장된다.
    >
    > 그런데, 데이터베이스에 숫자 대신 문자로 Y 또는 N으로 저장하고 싶다면 컨버터를 사용하면 된다
    >
    > DB
    >
    > ```sql
    > CREATE TABLE MEMBER {
    > 	ID VARCHAR (255) NOT NULL,
    > 	...
    > 	VIP VARCHAR(1) NOT NULL,
    > 	...
    > }
    > ```
    >
    > Java
    >
    > ```java
    > @Entity
    > public class Member {
    >     @Id
    >     private String username;
    >     
    >     // 클래스 레벨에도 설정 가능 (attributeName 속성을 이용해서 어떤 필드에 컨버터를 적용할지 명시 필요)
    >     @Convert(converter=BooleanToYNConverter.class)
    >     private boolean vip;
    >     
    > }
    > 
    > /**
    > 	데이터베이스에 저장되기 직전에 BooleanToYNConverter 컨버터가 동작한다
    > */
    > @Converter
    > public class BooleanToYNConverter implements AttributeConverter<Boolean, String>
    > 								/* AttributeConverter<현재타입, 변환할 타입> 지정*/ {
    >     
    >     // 엔티티의 데이터를 데이터베이스 컬럼에 저장할 데이터로 변환한다
    >     @Override
    >     public String converterToDatabaseColumn(Boolean attribete) {
    >         return (Attribute != null && attribute)? "Y" : "N";
    >     }
    >     
    >     // 데이터베이스에서 조회한 컬럼 데이터를 엔티티의 데이터로 변환한다
    >     @Override
    >     public Boolean convertToEntityAttribute(String dbDate) {
    >         return "Y".equals(dbData);
    >     }
    > }
    > ```

    - ###### 글로벌 설정

      - 모든 Boolean 타입에 컨버터를 적용하려면 `@Converter(autoApply = true)` 옵션을 사용한다
      - 글로벌 컨버터나 상속 받은 컨버터를 사용하지 않으려면 `disableConversion` 옵션을 사용한다

<br>

#### 리스너

- 모든 엔티티를 대상으로 언제 어떤 사용자가 요청했는지 모두 로그로 남겨야하는 요구사항이 있다고 가정하자, 이때 애플리케이션 로직을 찾아 로그를 남기는 것은 비효율적이다
- JPA 리스너 기능을 사용하면 엔티티의 생명주기에 따른 이벤트 처리를 할 수 있다

<br>

##### 리스너의 종류

- **PostLoad**
  - 엔티티가 영속성 컨텍스트에 조회된 직**후** 또는 `refresh` 를 호출한 **후**
  - 2차 캐시에 저장되어 있어도 호출

- **PrePersist**
  - `persist()` 메소드를 호출해서 엔티티를 영속성 컨텍스트에 관리하기 직**전**에 호출
  - 식별자 생성 전략을 사용한 경우 엔티티에 식별자는 아직 존재하지 않는다 
  - 새로운 인스턴스를 merge할 때도 수행된다.
- **PostPersist**
  - flush 나 commit을 호출해서 엔티티를 DB에 저장한 직**후**에 호출된다
  - 식별자가 항상 존재
- **PreUpdate**
  - `flush` 나 `commit` 을 호출해서 엔티티를 DB에 수정하기 직**전**에 호출

- **PostUpdate**
  - `flush` 나 `commit` 을 호출해서 엔티티를 DB에 수정한 직**후**에 호출
- **PreRemove**
  - `remove()` 를 호출해서 엔티티를 영속성 컨텍스트에서 삭제하기 직전에 호출
  - 삭제 명령어로 영속성 전이가 일어날 때도 호출
- **PostRemove**
  - `flush` 나 `commit` 을 호출해서 엔티티를 DB에서 삭제한 직후에 호출된다.

---

##### 이벤트 적용 위치

- 엔티티에 직접 적용

  - 엔티티에 이벤트가 발생할 때마다 어노테이션으로 지정한 메소드가 실행

- 별도의 리스너 등록

  - 별도의 리스너 클래스를 구현하고 대상 엔티티를 파라미터로 받을 수 있다.
  - *반환 타입은 void로 설정해야 한다*

- 기본 리스너 사용

  - 모든 엔티티의 이벤트를 처리하려면 `META-INF/orm.xml`에 기본 리스너로 등록하면 된다

  - ##### 여러 리스너를 등록했을 때 이벤트 호출 순서

    1. 기본 리스너
    2. 부모 클래스 리스너
    3. 리스너
    4. 엔티티

---

- 이벤트를 잘 활용하면 대부분의 엔티티에 공통으로 적용하는 등록일자, 수정일자 처리와 해당 엔티티를 누가 등록하고 수정했는지에 대한 기록을 리스너 하나로 처리할 수 있다 

<br>



#### 엔티티 그래프

- JPA 2.1에 추가된 엔티티 그래프 기능을 사용하면 엔티티를 조회하는 시점에 함께 조회할 연관된 엔티티를 선택할 수 있다

- **엔티티를 조회하는 시점에 함께 조회할 연관된 엔티티를 선택할 수 있는 기능**

- ###### Named 엔티티 그래프

  - `@NamedEntityGraph`로 정의

    ```java
    @NamedEntityGraph
    	(name = "Order.withMember", 	// 엔티티 그래프의 이름 정의
         attributeNodes = {				// 함께 조회할 속성 선택
        	@NamedAttributeNode("member")
    		}
        )
    @Entity
    @Table(name = "ORDERS")
    public class Order {
         
        @Id @GeneratedValue
        @Column(name = "ORDER_ID")
        private Long id;
        
        @ManyToOne(fetch = FetchType.LAZY, optional = false)
        @JoinColumn(name = "MEMBER_ID")
        private Member member;    
    
        ...
    }
    ```

  - Named 엔티티 그래프를 사용하려면 정의한 엔티티 그래프를 `em.getEntityGraph("Order.withMember")`를 통해서 찾아오면 된다

  - 엔티티 그래프는 JPA 힌트 기능을 사용해서 동작하는데 힌트의 키로 `javax.persistence.fetchgraph`를 사용하고 힌트의 값으로 찾아온 엔티티 그래프를 사용하면 된다

- subgraph

  - ```java
    @NamedEntityGraph(
            name = "Order.withAll",
            attributeNodes = {
                @NamedAttributeNode(value = "member"),
                @NamedAttributeNode(value = "orderItems", subgraph = "orderItems")
            },
            subgraphs = @NamedSubgraph(name = "orderItem", attributeNodes = {
                    @NamedAttributeNode(value = "item")
            })
    )
    /**
    Order -> Member
    Order -> OrderItem
    OrderItem -> Item 객체 그래프를 함께 조회
    */
    @Entity
    @Table(name = "ORDERS")
    public class Order {
        
        @Id @GeneratedValue
        @Column(name = "order_id")
        private Long id;
    
        @ManyToOne(fetch = FetchType.LAZY)
        @JoinColumn(name = "member_id")
        private Member member;
    
        @OneToMany(mappedBy = "order", cascade = CascadeType.ALL)
        private List<OrderItem> orderItems = new ArrayList<>();
    
        ...
    }
    
    @Entity
    @Table(name = "ORDER_ITEM")
    public class OrderItem {
        
        @Id @GeneratedValue
        @Column(name = "ORDER_ITEM_ID")
        private Long id;
    
        @ManyToOne(fetch = FetchType.LAZY)
        @JoinColumn(name = "ITEM_ID")
        private Item item;
    
        ...
    }
    ```

- ###### JPQL에서 엔티티 그래프 사용

  - ```java
    List<Order> resultList = em.createQuery("select o from Order o where o.id = :orderId", Order.class)
             .setParameter("orderId", orderId)
             .setHint("javax.persistence.fetchgraph", em.getEntityGraph("Order.withAll"))
             .getResultList();
    
    ```

- ###### 동적 엔티티 그래프

  - 엔티티 그래프를 동적으로 구성하려면 `createEntityGraph()` 메소드 사용

    ```java
    EntityGraph<Order> graph = em.createEntityGraph(Order.class);	// 동적 생성
    graph.addAttributeNodes("member");    	// 속성을 엔티티 그래프에 포함
    
    Map hints = new HashMap();
    hints.put("javax.persistence.fetchgraph", graph);
    
    Order order = em.find(Order.class, orderId, hints);
    ```

---

<br>



#### 엔티티 그래프 정리

- **ROOT에서 시작**
- **이미 로딩된 엔티티**
  - 영속성 컨텍스트에 이미 로딩되어 있으면 엔티티 그래프에 적용되지 않는다
- **fetchgraph, loadgraph의 차이**
  - `javax.persistence.fetchgraph` : 엔티티 그래프에 선택한 속성만 함께 조회한다
  - `javax.persistence.loadgraph` : 엔티티 그래프에 선택한 속성뿐만 아니라 글로벌 fetch 모드가 FetchType.EAGER로 설정된 연관관계도 포함해서 조회한다





