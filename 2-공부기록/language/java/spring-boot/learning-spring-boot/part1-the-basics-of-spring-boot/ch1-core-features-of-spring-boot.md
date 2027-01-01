## Autoconfiguring Spring beans
- Spring Boot comes with many features, But the most well-known one is **autoconfiguration**.
- When a Spring Boot application starts up, it examines many parts of application, including the **classpath**. 
- Based on what the application sees, it automatically adds additional **Spring beans** to **application context**. 

### Understanding application context
- Whenever a Spring Framework application starts up, Whether or not Spring boot is involved, it creates an application context.
	- this context acts as a container for the application, responsible for creating, configuring, and managing the lifecycle of objects in the application.
	- The Java objects registered and managed within this application context are known as Spring beans. 
### Dependency injection(DI)
- 객체가 자신에게 필요한 의존 객체를 직접 생성하지 않고 외부로부터 전달받는 방식이다. 
```java
@Bean
public BookRepository bookRepository(DataSource dataSource){
	return new BookRepository(dataSource);
	 }
```

### Wiring
- ApplicationContext가 필요한 Bean을 생성하고, 의존성 관계에 따라 서로 연결하는 과정입니다. 

### Why Dependency injection?
- DI를 사용하는 주된 목적은 유연성을 확보하는 것이다. 
- 객체 생성의 책임을 ApplicationContext에 위임함으로써 여러 이점을 얻습니다.
	- 객체의 생성 책임과 사용 책임을 분리
	- 객체 간 결합도 낮추기 
	- 테스트 환경에서 의존 객체를 stub이나 mock으로 교체할 수 있습니다. 

## Exploring autoconfiguration policies in Spring Boot
- Auto-configuration은 Spring Boot가 애플리케이션의 환경과 특정 조건에 따라 필요한 Bean의 구성을 자동화는 기능이다. 
- Spring Boot 4에서는 자동구성 정책이 특정 기술 및 프레임워크를 중심으로 모듈화되어서 제공한다. 
- 각 자동 구성 클래스는 Bean 정의를 포함할 수 있으며, 특정 조건이 충족시 구성이 적용된다. 

### Classpath
- ClassPath는 자바의 클래스 로더가 클래스 및 리소스를 탐색하기 위해 사용하는 경로의 집합이다. 
- Spring Boot는 특정 클래스가 classpath에서 사용 가능한지를 자동 구성의 요건으로 활용한다. 
### Backing off
- 개발자가 특정 bean을 직접 정의한 경우 Spring boot가 해당 Bean에 대한 기본 자동 구성을 수행하지 않는 매커니즘이다. 

## Adding portfolio components using Spring Boot starters
- Starter?
	- 특정 기능을 구현하는 데 필요한 여러 라이브러리를 하나의 의존성으로 묶어 제공하는 것 
	- 이를 통해 개별 라이브러리를 직접 추가하고 관리하는 작업을 줄일 수 있다. 
	- Starter의 선택은 단순히 의존성 추가뿐만 아니라 애플리케이션의 기술 스택 및 아키텍쳐 선택을 명시하는 역할을 한다. 

## Customizing the setuo with configuration properties
- Spring Boot에서 Spring Bean의 구성에 필요한 설정값을 외부에서 제공할 수 있도록 하는 기능이다. 
- 개발자는 Configuration Properties를 통해 이를 재정의할 수 있다. 
### Creating custom properties
- configuration properties는 Spring Boot's autoconfiguration Beans 뿐 아니라 개발자가 정의한 Spring Beans에도 적용이 가능히다. 

### Externalizing application configuration
- 애플리케이션의 설정을 코드 및 배포 산출물과 분리하여 외부에서 제공하는 방식이다. 
- Spring Boot는 JAR내부의 설정 파일뿐만 아니라 외부 설정 파일, 환경 변수, 시스템 속성 등 다양한 설정 소스를 활용할 수 있다. 
- 이를 통해 애플리케이션을 다시 빌드하지 않고도 실행 환경에 따라 설정값을 변경할 수 있으며, 배포 및 유지 보수의 유연성을 확보 가능 

- Spring Profiles
	- 애플리케이션의 실행 환경에 따라 서로 다른 설정 집합 및 Bean 구성을 선택적으로 적용할 수 있도록 하는 기능입니다. 
### Configuring property-based beans
- properties는 환경 세팅을 제공하는 것 뿐 아니라 beans의 생성에도 관여한다. 
- We can apply different overrides based on various environments, and can also conditionalize which variants off various services are created based on there propeties. 

## Managing application dependencies
- 애플리케이션에서 사용하는 라이브러리들의 버전 및 상호 의존성을 관리하는 것이다. 
- Spring Boot는 호환성을 고려한 의존성 버전 집합을 제공함으로써 개발자의 버전관리 부담을 줄인다. 
- **Bill of Materials(BOM)**
	- 여러 라이브러리의 버전 정보를 일관되게 관리하기 위한 메타데이터이다. 
	- 이를 통해 개발자는 개별 라이브러리의 버전 관리 부담을 줄이고, Spring boot의 버전 변경을 통해 관련 라이브러리들을 함께 업그레이드할 수 있다. 