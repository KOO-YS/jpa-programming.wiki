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