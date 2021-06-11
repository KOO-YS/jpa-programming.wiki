<br>



# 11 웹 애플리케이션 제작

<br>

#### pom.xml 구성

- \<modelVersion> : POM 모델 버전
- \<groupId> : 프로젝트 그룹명 
- \<artifactId> : 프로젝트 식별하는 아이디
- \<version> : 프로젝트 버전
- \<name> : 프로젝트 이름
- \<packaging> : 빌드 패키징 방법 지정. 웹 애플리케이션 -> war, 자바 라이브러리 -> jar
- \<dependencies> : 사용할 라이브러리 지정
- \<build> : 빌드 관련 정보를 설정

<br>

#### Maven \<dependency>의 \<scope> 설정

- compile : 컴파일 시, 라이브러리 사용
- runtime : 실행 시 라이브러리 사용
- provided : 외부에서 라이브러리 제공. 컴파일 시 사용하지만 빌드에 포함 X
- test : 테스트 코드에만 사용

<br>

##### 의존성 전이 Transitive dependency

- 의존관계가 있는 라이브러리도 함께 내려받아 라이브러리에 **자동으로 추가**

<br>

> #### 🥞Given, When, Then
>
> 

