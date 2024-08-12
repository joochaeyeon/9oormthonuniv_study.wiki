# SpringBoot 기본 개념
## 좋은 객체 지향 프로그램
- 추상화
- 캡슐화
- 상속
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
     - 객체 설계시 역할(인터페이스)을 먼저 부여하고, 그 역할을 수행하는 구현 객체 만들기

<br/><br/>

## SOLID 원칙
`좋은 객체 지향 설계의 5가지 원칙`
- SRP: 단일 책임 원칙(single responsibility principle)
  - 한 클래스는 하나의 책임만 가져야 한다.
  - 중요한 기준은 **변경**이다. **변경이 있을 때 파급 효과가 적으면** 단일 책임 원칙을 잘 따른 것 <br/><br/>

- OCP: 개방-폐쇄 원칙 (Open/closed principle)
  - 소프트웨어 요소는 확장에는 열려 있으나 변경에는 닫혀있어야 한다.
    (*클래스를 새로 만드는 것은 기존 코드 변경이 아니다.) <br/><br/>

- LSP: 리스코프 치환 원칙 (Liskov substitution principle)
  - 프로그램의 객체는 프로그램의 정확성을 깨뜨리지 않으면서 하위 타입의 인스턴스로 바꿀 수 있어야 한다.  <br/><br/>

- ISP: 인터페이스 분리 원칙 (Interface segregation principle)
  - 특정 클라이언트를 위한 인터페이스 여러 개가 범용 인터페이스 하나보다 낫다.
  - ex) 자동차 인터페이스 -> 운전 인터페이스, 정비 인터페이스로 분리
  - **인터페이스가 명확해지고, 대체 가능성이 높아진다.** <br/><br/>

- DIP: 의존관계 역전 원칙 (Dependency inversion principle)
  - ` “추상화에 의존해야지, 구체화에 의존하면 안된다.” `
  - 즉, **구현 클래스에 의존하지 말고, 인터페이스(=역할)에 의존**하라는 뜻 <br/><br/><br/>


# Spring 핵심원리 이해
- **역할과 구현을 분리해야 한다!**
- **인터페이스** 즉, 추상화에 의존해야 한다.
- 관심사를 분리하자 
  -> 자기 일만 하자
  -> **AppConfig의 등장**

  ```
  💡AppConfig
  application의 전체 동작 방식을 구성(config)하기 위해, **구현 객체를 생성하고 연결**하는 책임을 가지는 별도의 설정 클래스

  - AppConfig는 애플리케이션의 실제 동작에 필요한 **구현객체를 생성**한다.
  - AppConfig는 생성한 객체 인스턴스의 참조(레퍼런스)를 **생성자를 통해서 주입(연결)**해준다.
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




<br/><br/>





<br/><br/><br/>

## [참고]
https://www.inflearn.com/users/74366/coursessrsltid=AfmBOopARMNbkr7b_0YTFn3G14Jsib3Hj7En8qWVBWOtznzxbDAeU9Vq




