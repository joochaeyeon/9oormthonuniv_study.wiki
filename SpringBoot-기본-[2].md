# SpringBoot 기본 개념
## 좋은 객체 지향 프로그램
- 추상화
   - 객체의 공통적인 속성과 기능을 추출하여 정의하는것 (모델링)
- 캡슐화
   -  = 모듈화, 정보은닉화
- 상속
   - 상위 클래스의 특성을 하위 클래스가 이어받아서 재사용하거나 추가 및 확장하는 것 <br/>
     -> 불필요한 코드의 중복을 막을 수 있다.
- 다형성
   - 유연하고 변경이 용이 -> 컴포넌트를 쉽고 유연하게 변경하면서 개발할 수 있는 방법
   - 역할(인터페이스)과 구현(인터페이스를 구현하는 객체)으로 세상을 구분

     ```
     클라이언트에 영향을 주지않고 새로운 기능을 제공가능 (변경이 용이)
      → 가능한 이유는 역할과 구현을 분리하였기에
     ```
   
   - 구현보단 "인터페이스"가 먼저
     - 역할 = 인터페이스
     - 구현 = 인터페이스를 구현한 클래스, 구현 객체
     - 객체를 설계할때 역할과 구현을 명확히 분리
     - 객체 설계시 역할(인터페이스)을 먼저 부여하고, 그 역할을 수행하는 구현 객체 만들기  <br/><br/>
     **클라이언트 : 요청, 서버: 응답**

<br/><br/>

## SOLID 원칙
`좋은 객체 지향 설계의 5가지 원칙`
- SRP: 단일 책임 원칙(single responsibility principle)
  - 한 클래스는 하나의 책임만 가져야 한다.
  - 중요한 기준은 **변경**이다. **변경이 있을 때 파급 효과가 적으면** 단일 책임 원칙을 잘 따른 것 <br/><br/>

- OCP: 개방-폐쇄 원칙 (Open/closed principle)
  - 소프트웨어 요소는 확장에는 열려 있으나 변경에는 닫혀있어야 한다. <br/>
 ✔️ 클래스를 새로 만드는 것은 기존 코드 변경이 아니다. <br/><br/>

- LSP: 리스코프 치환 원칙 (Liskov substitution principle)
  - 프로그램의 객체는 프로그램의 정확성을 깨뜨리지 않으면서 하위 타입의 인스턴스로 바꿀 수 있어야 한다. <br/><br/>

- ISP: 인터페이스 분리 원칙 (Interface segregation principle)
  - 특정 클라이언트를 위한 인터페이스 여러 개가 범용 인터페이스 하나보다 낫다.
  - ex) 자동차 인터페이스 -> 운전 인터페이스, 정비 인터페이스로 분리
  - **인터페이스가 명확해지고, 대체 가능성이 높아진다.** <br/><br/>

- DIP: 의존관계 역전 원칙 (Dependency inversion principle)
  - ` “추상화에 의존해야지, 구체화에 의존하면 안된다.” `
  - 즉, **구현 클래스에 의존하지 말고, 인터페이스(=역할)에 의존**하라는 뜻 <br/>
✔️프레임워크란? 내가 작성한 코드를 제어하고 대신 실행한다면 프레임워크 (JUnit)

<br/><br/><br/>


# Spring 핵심원리 이해
- **역할과 구현을 분리해야 한다!**
- **인터페이스** 즉, 추상화에 의존해야 한다.
- 관심사를 분리하자 
  -> 자기 일만 하자
  -> **AppConfig의 등장**

  ```
  💡AppConfig
    application의 전체 동작 방식을 구성(config)하기 위해, "구현 객체를 생성하고 연결"하는 책임을 가지는 별도의 설정 클래스

  - AppConfig는 애플리케이션의 실제 동작에 필요한 "구현객체를 생성"한다.
  - AppConfig는 생성한 객체 인스턴스의 참조(레퍼런스)를 "생성자를 통해서 주입(연결)"해준다.
  - AppConfig의 등장으로 애플리케이션이 크게 사용영역과 객체를 생성하고 구성하는 영역으로 분리되었다.
   ```
  <br/><br/>

## 제어의 역전 IoC(Inversion of Control)
`프로그램의 제어 흐름을 직접 제어하는 것이 아니라 외부에서 관리하는 것` 
- 프레임워크가 코드를 대신 호출해주는 것

<br/><br/>

## 의존관계 주입 DI(Dependency Injection)
`정적인 클래스 의존 관계와 실행 시점에 결정되는 동적인 객체(인스턴스) 의존 관계 둘을 분리해서 생각해야 한다.`
- 정적인 클래스 의존관계
  - 클래스가 사용하는 import 코드만 보고 의존관계를 쉽게 판단할 수 있다. -> 애플리케이션을 실행하지 않아도 분석 가능<br/>

- 동적인 클래스 의존관계
  - **애플리케이션 실행 시점(컴파일)** 에 실제 생성된 객체 인스턴스의 참조가 연결된 의존 관계
 
💡**Point** 
- 정적인 클래스 의존관계는 변경하지 않고, 동적인 객체 인스턴스 의존관계를 쉽게 변경할 수 있다. <br/><br/>
  

## Ioc 컨테이너, DI 컨테이너
AppConfig처럼 객체를 생성하고 관리하면서 의존관계를 연결해주는 것을  **Ioc 컨테이너** 또는 **DI컨테이너** 라고 한다.

``` java
 @Bean
    public OrderService orderService(){//OrderService역할
        System.out.println("call AppConfig.orderService");
        return new OrderServiceImpl(memberRepository(), discountPolicy());
        //memberRepository랑 discountPolicy를 누가 넣어주는 거냐? AppConfig가 넣어주는 거임
        //이런걸 'DI 컨테이너' 라고 한다.
    }
```

<br/><br/><br/>

# Spring에 대해
## 스프링 컨테이너
- `ApplicationContext`를 스프링 컨테이너라 한다.
- `ApplicationContext`는 인터페이스이다. → 다형성이 적용되어있음
   - `AnnotationConfigApplicationContext`는 인터페이스의 구현체이다.
- 스프링 컨테이너는 **`@Configuration`** 이 붙은 `AppConfig`를 설정 정보로 사용한다. 
  - **`@Bean`** 이라 적힌 메서드를 모두 호출해서 반환된 객체를 스프링 컨테이너에 등록하고 , 등록된 객체를 **스프링 빈** 이라 한다. <br/>
  -> 스프링 컨테이너에 객체를 스프링 빈으로 등록하고 스프링 컨테이너에서 스프링 빈을 찾아서 사용하도록 하는 것 <br/>

``` java
//스프링 컨테이너 생성
ApplicationContext applicationContext = new AnnotationConfigApplicationContext(AppCofig.class);
```

``` java
// 스프링 컨테이너에서 꺼낼때는 이름과 반환 타입을 적어줘야 한다. 
MemberService memberService = 
applicationContext.getBean("memberService", MemberService.class);
```
<br/>

💡**Point** 
 **스프링 컨테이너를 부를때 BeanFactory, ApplicationContext 를 구분해서 이야기한다.**

``` 
1. BeanFactory
- 빈을 생성하고 의존관계를 설정하는 기능을 담당하는 가장 기본적인 IoC 컨테이너이자 클래스를 말한다.
- on-demand 방식 즉, 빈을 사용할때 빈을 로딩시켜준다.

2. ApplicationContext
- ApplicationContext는 BeanFactory를 구현하고 있어 BeanFactory의 확장된 버전이라고 생각
- ApplicationContext는 런타임 실행 시, 모든 빈을 로딩시키는 Eager loading 방식
- 스프링의 IoC 컨테이너는 ApplicationContext를 말한다.

💡 참고로 'BeanFactory'라고 말할 때는 빈을 생성하고 관계를 설정하는 IoC의 기본 기능에 초점을 맞춘 것이고, 
'ApplicationContext'는 별도의 정보를 참고해서 빈의 생성, 관계 설정 등의 제어를 총괄하는 것에 초점을 맞춘 것이다.
``` 

<br/><br/>

## 스프링 빈
- 빈은 항상 **다른 이름** 을 부여해야 한다. 
- 스프링빈 조회 - 기본
  - 스프링 컨테이너에서 스프링 빈을 찾는 가장 기본적인 조회방법
  - `ac.getBean(빈이름, 타입)`
  - `ac.getBean(타입)`
  → 조회대상 스프링 빈이 없으면 예외발생 : `NoSuchBeanDefinitionException` <br/>

- 스프링빈 조회 - 상속
  - 부모타입으로 조회하면, 자식 타입도 **함께 조회** 한다. 그래서 모든 자바 객체의 최고 부모인 `Object` 타입으로 조회하면, **모든 스프링 빈을 조회** 한다.
     
    ![image](https://github.com/user-attachments/assets/70a4d0d8-1187-49c3-94cf-631202f1434a)
    - `BeanFactory`
       - 스프링 컨테이너의 **최상위 인터페이스**
       - 스프링 빈을 관리하고 **조회하는 역할**을 담당
       - `getBean()` 을 제공 <br/>

    - `ApplicationContext`
       - BeanFactory 기능을 **모두 상속받아서 제공**
       - 빈을 관리하고 검색하는 기능을 BeanFactory가 제공해줌
       - **빈을 관리하고 조회하는 기능 + 편리한 부가 기능 제공**

<br/><br/><br/>

## 스프링 컨테이너
- 스프링없는 순수한 DI 컨테이너인 AppConfig는 요청할 때마다 객체를 새로 생성 <br/>
  -> 메모리 낭비가 심하다
- 싱글톤 컨테이너의 해결방안은 해당 객체가 딱 1개만 생성되고 공유하도록 설계하는 **싱글톤 패턴**

<br/><br/>


## 싱글톤 패턴
**클래스가 인스턴스가 딱 1개만 생성되는 것을 보장하는 디자인 패턴**
- `private 생성자`를 사용해서 외부에서 임의로 `new 키워드`를 사용하지 못하도록 막아 객체 인스턴스가 1개만 생성되도록 한다.
- 스프링 컨테이너를 사용하면 스프링 컨테이너가 객체를 싱글톤으로 만들어서 관리한다! <br/>

``` java
public class SingletonService {

    //1.static 영역에 객체를 딱 1개만 생성해둔다.
    //private static으로 하면 클래스 하나만 생성되게 함.
    private static final SingletonService instance = new SingletonService();

    //2.public으로 열어서 
    //객체 인스턴스가 필요하면 이 static 메서드를 통해서만 조회하도록 허용한다.
    public static SingletonService getInstance(){
        return instance;
    }

    //3.생성자를 private으로 선언해서 외부에서 new 키워드를 사용한 객체 생성을 못하게 막는다.
    private SingletonService() {//생성을 막아버림
    }
    
    public void logic(){
        System.out.println("싱글톤 객체 로직 호출");
    }
}
```

📍 **코드설명**
1. `static`영역에서 객체 instance를 미리 하나 생성해서 올려둔다.
     → `static` 으로 해둠으로 클래스 영역으로 올리는 것이기에 **하나만 존재**하게 만듦
2. 이 객체 인스턴스가 필요하면 오직 `getInstance( )` 메서드를 통해서만 조회할 수 있다. 이 메서드를 호출하면 항상 같은 인스턴스를 반환
3. 딱 1개의 객체 인스턴스만 존재해야하므로 생성자 `private`으로 막아서 혹시라도 외부에서 `new` 키워드로 객체 인스턴스가 생성되는 것을 막는다.<br/><br/>


### 싱글톤 컨테이너 단점
- 의존관계상 클라이언트가 구체 클래스에 의존 → **DIP를 위반**
- 클라이언트가 구체 클래스에 의존해서 OCP원칙을 위반할 가능성이 높다.
- 내부 속성을 변경하거나 초기화하기 어렵다.
- `private` 생성자이기에 자식 클래스를 만들기 어렵다.
- **안티패턴** 으로 불리기도도 한다.
  - 안티패턴이란? 실제 많이 사용되는 패턴이지만 비효율적이거나 비생산적인 패턴을 의미

<br/><br/>


## 싱글톤 컨테이너
**`"스프링 컨테이너"는 싱글톤 패턴의 문제점을 해결하면서, 객체 인스턴스를 싱글톤(1개만 생성)으로 관리한다.`**

- 스프링 컨테이너는 싱글턴 패턴을 적용하지 않아도, 객체 인스턴스를 싱글톤으로 관리한다.
✔️ 스프링 컨테이너는 싱글톤 컨테이너 역할을 하는데 싱글톤 객체를 생성하고 관리하는 기능을 **싱글톤 레지스트리**라 한다.

<br/><br/>
### 싱글톤 방식의 주의점
**`무상태로 설계해야 한다.`** <BR/> -> 상태를 유지하게 설계하면 안된다. 
- 특정 클라이언트에 의존적인 필드가 있으면 안된다.
- 특정 클라이언트가 값을 변경할 수 있는 필드가 있으면 안된다.
- 필드대신에 자바에서 **공유되지 않는, 지역변수, 파라미터, ThreadLocal** 등을 사용해야 한다.
- 가급적 읽기만 가능해야한다.
- **스프링 빈의 필드에 공유 값을 설정하면 정말 큰 장애가 발생할 수 있다.** <br/>

 ```
    📍정리
     1. 공유 필드를 조심해야한다.
     2. 스프링 빈은 항상 무상태로 설계하자. 
     3. 스프링 설정 정보는 항상 `@Configuration` 을 사용하자.
  ```

<br/><br/>

## 컴포넌트 스캔
- [사용방법] : `@ComponentScan`을 설정정보에 붙여주면 된다. / **구현체** 에 붙여주는 어노테이션
- ComponentScan을 사용하면 `@Comfiguration`이 붙은 설정 정보도 자동으로 등록된다. 
- 만약 설정 정보를 등록하고 싶지 않다면 `excludeFilters`를 이용해서 등록에서 제외시키면 된다.
  ✔️ 컴포넌트 스캔 대상을 추가로 지정하고 싶다면 `includeFilters` 사용 <br/><br/>

### 컴포넌트 스캔 기본 대상
- `@Component` : 컴포넌트 스캔에서 사용
- `@Controller`  : 스프링 MVC 컨트롤러에서 사용
- `@Service` : 스프링 비지니스 로직에서 사용
- `@Repository` : 스프링 데이터 접근 계층에서 사용, 데이터 계층의 예외를 스프링 예외로 변환해준다.
- `@Configuration` : 스프링 설정 정보에서 사용

<br/><br/><br/>


## 의존관계 자동 주입 -> [다음 스터디 시간]








<br/><br/><br/>

**[참고]**

https://www.inflearn.com/users/74366/coursessrsltid=AfmBOopARMNbkr7b_0YTFn3G14Jsib3Hj7En8qWVBWOtznzxbDAeU9Vq




