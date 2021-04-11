<br>



# 04 엔티티 매핑

<small>객체와 테이블 매핑, 기본 키 매핑, 필드와 컬럼 매핑에 대해 알아보자</small>

<br>

##### @Entity

- JPA를 사용해서 테이블과 매핑할 클래스가 필수로 붙여야할 어노테이션

- ##### 속성

  - **name** : JPA에서 사용할 엔티티 이름 지정. 기본값은 클래스 이름 (만약 다른 패키지 같은 이름이 있다면 이름을 지정해 충돌이 없도록 해야한다)

- ##### 주의사항

  - 기본 생성자 필수 : JPA가 엔티티 객체를 생성할 때 기본 생성자를 사용하기 때문
  - final 클래스, enum, interface, inner 클래스는 사용할 수 없다
  - 저장할 필드에 final을 사용하면 안된다

---

##### @Table

- 엔티티와 매핑할 테이블 지정

- ##### 속성

  - **name** :  매핑할 테이블 이름. 기본값은 엔티티 이름
  - **catalog** : catalog 기능이 있는 데이터베이스에서 catalog를 매핑
  - **schema** : schema 기능이 있는 데이터베이스에서 schema를 매핑
  - **uniqueConstraints(DDL)** : DDL 생성시에 **유니크 제약조건 생성**. 스키마 자동 생성 기능을 사용해서 DDL을 만들 때만 사용

---

<br>

#### 데이터베이스 스키마 자동 생성

- persistence.xml에 속성 추가

    ```xml
    <!-- 애플리케이션 실행 시점에 데이터베이스 테이블을 자동으로 생성 -->
    <property name="hibernate.hbm2ddl.auto" value="create"/>
    
    <!-- 애플리케이션 실행시점에 출력 내용
    Hibernate: 
        drop table MEMBER if exists
    Hibernate: 
        create table MEMBER (
            ID varchar(255) not null,
            age integer,
            createdDate timestamp,
            description clob,
            lastModifiedDate timestamp,
            roleType varchar(255),
            NAME varchar(255),
            primary key (ID)
        )
    -->
    ```
    - ##### `hibernate.hbm2ddl.auto` 속성

        | 옵션        | 설명                                                         |
        | ----------- | ------------------------------------------------------------ |
        | create      | 기존 테이블을 삭제하고 새로 생성 (DROP + CREATE)             |
        | create-drop | create 속성 + 애플리케이션 종료 시 생성 DDL 제거 (DROP + CREATE + DROP) |
        | update      | 데이터베이스 테이블과 엔티티 매핑정보를 비교해서 **변경 사항만 수정** |
        | validate    | 데이터베이스 테이블과 엔티티 매핑정보를 비교해서 **차이가 있으면 경고를 남기고 애플리케이션을 실행하지 않는다**. (DDL 수정 X) |
        | none        | 유효하지 않은 옵션 값. 자동 생성 기능을 사용하지 않음        |

<br>

> ##### 이름 매핑 전략 변경
>
> 자바 언어 변수명 컨벤션 : 카멜 표기법
>
> 데이터베이스 컬럼명 컨벤션 : 언더스코어
>
> ###### `hibernate.ejb.naming_strategy` 속성을 사용해 이름 매핑 전략 변경 가능
>
> 하이버네이트는 `org.hibernate.cfg.improvedNamingStrategy` 클래스 제공
>
> ```xml
> <!-- 언더스코어 표기법으로 매핑 -->
> <property name="hibernate.ejb.naming_strategy" value="org.hibernate.cfg.improvedNamingStrategy"/>
> ```

<br>

#### DDL 생성 기능

- DDL 제약조건 추가

  ```java
  @Column(name = "NAME", nullable = false, length = 10)
  // means ::: not null 제약조건 추가, 문자의 크기가 10자리로 제한
  private String username;
  ```

- 유니크 제약 조건

  ```java
  @Table(name = "MEMBER", uniqueConstraints = {
          @UniqueConstraint(
                  name = "NAME_AGE_UNIQUE",
                  columnNames = {"NAME", "AGE"})
  })  // means ::: 유니크 제약조건.
  	// 이런 기능들은 단지 DDL을 자동 생성할 때만 사용되고 JPA의 실행로직에는 영향을 주지 않는다
  /*
      alter table MEMBER
      add constraint NAME_AGE_UNIQUE  unique (NAME, age)
  */
  public class Member {
   ...
  }
  ```

<br>

#### 기본 키 매핑

- 지금까지는 `@Id` 어노테이션만 사용해서 회원의 기본 키를 애플리케이션에 직접 할당했다. **기본 키를 데이터베이스가 생성해주는 값을 사용하려면** 어떻게 매핑해야 할까?

- 데이터베이스마다 기본 키를 생성하는 방식이 서로 다르므로 이 문제를 해결하기는 쉽지 않다. 

- ##### JPA가 제공하는 데이터베이스 기본 키 생성 전략

  - **직접 할당** : 기본 키를 애플리케이션에서 직접 할당

    - 사용 방법 : `@Id`만 사용하면 된다

  - **자동 생성** : 대리키 사용 방식

    - 사용 방법 : `@Id` & `@GeneratedValue`를 추가하고 원하는 키 생성 전략 선택
    - **IDENTITY** : 기본 키 생성을 데이터베이스에 위임한다 
    - **SEQUENCE** : 데이터베이스 시퀀스를 사용해서 기본 키를 할당한다
    - **TABLE** : 키 생성 테이블을 사용한다

    자동 생성 전략이 다양한 이유는 데이터베이스 벤더마다 지원하는 방식이 다르기 때문

    \* 키 생성 전략을 사용하기 위해서 persistence.xml에 이 속성을 반드시 추가해야한다

    ```xml
    <property name="hibernate.id.new_generator_mappings" value="true"/>
    ```

<br>

##### 기본 키 직접 할당 전략

- `@Id` 적용 가능 자바 타입
  - 자바 기본형
  - 자바 래퍼<small>Wrapper</small> 형
  - String
  - java.util.Date
  - java.sql.Date
  - java.math.BigDecimal
  - java.math.BigInteger
- `EntityManager.persist()`로 엔티티를 저장하기 전에 애플리케이션에서 직접 할당하는 방법 (setter)

<br>

##### IDENTITY 전략

```java
@Entity
public class Board {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
	
    ...
}
```

- 기본 키 생성을 데이터베이스에 위임하는 전략
- 데이터를 데이터베이스에 INSERT한 후에 기본 키 값을 조회할 수 있다 -> JPA는 엔티티에 식별자 값을 할당하려면 추가로 데이터베이스를 조회해야 한다
- JDBC3의 `Statement.getGeneratedKeys()`를 사용하면 데이터를 저장하면서 동시에 생성된 기본 키 값도 얻어 올 수 있다 (데이터베이스와 한 번만 통신)
- 이 전략은 트랜잭션을 지원하는 쓰기 지연이 동작하지 않는다

<br>

##### SEQUENCE 전략

```java
@Entity
/*
    Hibernate:
    create sequence BOARD_SEQ start with 1 increment by 1
*/
@SequenceGenerator(
        name = "BOARD_SEQ_GENERATOR",
        sequenceName = "BOARD_SEQ",         // 매핑할 데이터베이스 시퀀스 이름
        initialValue = 1, allocationSize = 1
)
public class Board {

    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "BOARD_SEQ_GENERATOR")
    private Long id;
	...
}
```

- 데이터베이스 시퀀스 : 유일한 값을 순서대로 생성하는 특별한 데이터베이스 오브젝트	
- SEQUENCE 전략은 이 시퀀스를 사용하여 기본 키를 생성하며, 시퀀스를 지원하는 오라클, PostgreSQL, DB2, H2 데이터베이스에서 사용 가능
- IDENTITY 전략과는 달리, 
  1. 먼저 데이터베이스 **시퀀스를 사용**해 **식별자를 조회**한 뒤, 
  2. 조회한 식별자를 엔티티에 할당한 후, 
  3. 엔티티를 영속성 컨텍스트에 저장한다
  4. 트랜잭션 커밋 or 플러시 타이밍에 엔티티를 데이터베이스에 저장

##### @SequenceGenerator

- ##### 속성

  - **name** (필수 속성) :  식별자 생성기 이름 
  - **sequenceName** : 데이터베이스에 등록되어 있는 시퀀스 이름 
  - **initialValue** : DDL 생성 시에만 사용됨. 시퀀스 DDL을 생성할 때 처음 시작하는 수를 지정
  - **allocationSize** : 시퀀스 한 번 호출에 증가하는 수 (성능 최적화에 응용, default: 50 주의)
  - **catalog, schema** : 데이터베이스 catalog, schema 이름  

<br>

##### TABLE 전략

```java
@Entity
@TableGenerator(
        name = "BOARD_SEQ_GENERATOR",
        table = "MY_SEQUENCES",
        pkColumnName = "BOARD_SEQ",		// 추가될 컬럼명
    	allocationSize = 1
)
public class Board {

    @Id
    @GeneratedValue(strategy = GenerationType.TABLE, generator = "BOARD_SEQ_GENERATOR")
    private Long id;
	...
}
```

- 키 생성 전용 테이블을 하나 만들고 여기에 이름:값으로 사용할 컬럼을 만들어 데이터베이스 시퀀스를 흉내내는 전략
- 테이블을 사용하는 전략이므로 모든 데이터베이스에 적용할 수 있다
- 테이블을 사용하는 것만 제외하면 SEQUENCE 전략과 내부 동작방식이 같다

##### @TableGenerator

- ##### 속성

  - **name** (필수 속성) :  식별자 생성기 이름 

  - **table** : 키 생성 테이블명

  - **pkColumnName** : 시퀀스 컬럼명

  - **valueColumnName** : 시퀀스 값 컬럼명

  - **pkColumnValue** : 키로 사용할 값 이름

  - **initialValue** : 초기값, 마지막으로 생성된 값이 기준

  - **allocationSize** : 시퀀스 한 번 호출에 증가하는 수

  - **catalog, schema** : 데이터베이스 catalog, schema 이름  

  - **uniqueConstraints**(DDL) : 유니크 제약 조건을 지정할 수 있다

  - 매핑할 DDL 테이블 예시

    | {pkColumnName}  | {valueColumnName} |
    | --------------- | ----------------- |
    | {pkColumnValue} | {initialValue}    |

  - TABLE 전략은 값을 조회하면서 SELECT 쿼리를 사용하고, 다음 값으로 증가시키기 위해 UPDATE 쿼리를 이용한다 :arrow_forward: SEQUENCE 전략과 비교해서 데이터베이스와 한 번 더 통신하는 단점이 이있다

<br>

##### AUTO 전략

- 선택한 데이터베이스 방언에 따라 IDENTITY, SEQUENCE, TABLE 전략 중 하나를 자동으로 선택
- 데이터베이스를 변경해도 코드를 수정할 필요가 없는 장점
- 특히 키 생성 전략이 아직 확정되지 않은 개발 초기 단계나 프로토타입 개발 시 편리하게 사용 가능

<br>

> ##### 권장하는 식별자 선택 전략
>
> - 조건 
>   - not null
>   - 유일성
>   - 불변성
> - 기본 키 선택 전략
>   - 자연 키(natural key) : 비즈니스에 의미가 있는 키
>   - 대리 키(surrogate key) : 비즈니스와 관련 없는 임의로 만들어진 키
>
> <br>
>
> ###### *자연키보다는 대리키를 권장한다*
>
> - 자연 키는 비즈니스 로직에 따라서 없을 수도, 변경될 수도 있다
>
> ###### *JPA는 모든 엔티티에 일관된 방식으로 대리 키 사용을 권장한다*
>
> 비즈니스 요구사항은 계속해서 변하는데 테이블은 한 번 정의하면 변경하기 어렵다. 외부 환경에 쉽게 변하지 않는 대리 키를 추천

<br>

#### 필드와 컬럼 매핑

##### @Column

- 객체 필드를 테이블 컬럼에 매핑

- ##### 속성

  - **name** : 필드와 매핑할 테이블의 컬럼 이름
  - **insertable, updatable** : 엔티티 저장/수정 시 이 필드도 같이 저장/수정한다. false -> 읽기 전용일때만 사용
  - **table** : 하나의 엔티티를 두 개 이상의 테이블에 매핑할 떄 사용
  - **nullable** (DDL) : null 값 허용 여부 설정
  - **unique** (DDL) : 한 컬럼에 간단한 유니크 제약조건을 걸 때 사용
  - **columnDefinition** (DDL) : 데이터베이스 컬럼 정보를 직접 줄 수 있다
  - **length** (DDL) : 문자 길이 제약조건, String 타입에만 사용
  - **precision, scale** (DDL) : BigDecimal or BigInteger 타입에서 사용. 각각 소수점 포함 전체 자릿수, 소수의 자릿수

---

##### @Enumerated

- 자바의 enum 타입을 매핑할 때 사용

- ##### 속성

  - **value** : 
    - EnumType.ORDINAL : enum 순서를 데이터베이스에 저장 (default)
      - 장점 : 데이터베이스에 저장되는 데이터 크기가 작다
      - 단점 : 이미 저장된 enum 순서를 변경할 수 없다
    - EnumType.STRING : enum 이름을 데이터베이스에 저장
      - 장점 : 저장된 enum 순서가 바뀌거나 추가되어도 안전하다
      - 단점 : 데이터베이스에 저장되는 데이터 크기가 ORDINAL에 비해 크다

---

##### @Temporal

- 날짜 타입(`java.util.Date`, `java.util.Calendar`)을 매핑할 때 사용

- ##### 속성

  - **value(필수)** : 
    - TemporalType.DATE : 데이터베이스 date 타입과 매핑 (ex. 2021-04-01)
    - TemporalType.TIME : 데이터베이스 time 타입과 매핑 (ex. 11:11:11)
    - **TemporalType.TIMESTAMP (default)** : 날짜와 시간, 데이터베이스 timestamp 타입과 매핑 (2021-04-01 11:11:11)
  - 방언에 따라 생성되는 DDL이 다르다

---

##### @Lob

- 데이터베이스 BLOB, CLOB 타입과 매핑
- **속성** : 지정할 수 있는 속성이 없다. 대신 매핑하는 필드 타입이 문자면 CLOB으로 매핑, 나머지는 다 BLOB

---

##### @Transient

- 이 필드는 매핑하지 않는다. -> **데이터베이스에 저장하지 않고 조회하지도 않는 임시 보관 값에 사용**

---

##### @Access

- JPA가 엔티티 데이터에 접근하는 방식을 지정
  - **필드 접근** AccessType.FIELD : 필드 접근 권한이 **private이어도 직접 접근**
  - **프로퍼티 접근** AccessType.PROPERTY : 접근자 **getter**를 사용해 접근