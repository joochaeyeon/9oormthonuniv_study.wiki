## MVC란?
![image](https://github.com/user-attachments/assets/65c14ee7-b6e7-4d8a-94ae-4b8b416914f0)

`Model`: 애플리케이션의 핵심 데이터와 비지니스 로직, 독립적으로 작동

`View`: 화면을 그리는데 모든 역량 집중 → **템플릿 엔진으로 html을 렌더링한걸 client한테 제공**
- 템플릿 엔진이란?  HTML을 동적으로 바꿔서 내리는 것
- 렌더링이란?  서버로부터 HTML 파일을 받아 브라우저에 뿌려주는 과정

`Controller`: 비지니스 로직, **서버**와 관련된 것

``` java
// 요청 => http://localhost:8080/hello-mvc?name=spring
    @GetMapping("hello-mvc")
    public String helloMvc (@RequestParam("name") String name, Model model){
        model.addAttribute("name",name);
        return "hello-template";
    }
}
```
 <br/><br/><br/>

// 요청 => http://localhost:8080/hello-mvc?name=spring!!!!


## 계층형 구조
![image](https://github.com/user-attachments/assets/b41691f6-14cf-4321-afae-fd0f98fdc94e)

- `Controller` : 웹 MVC의 controller 역할
- `Service` : 핵심 비니지스 로직 구현
- `Repository` : 데이터베이스에 접근, 도메인 객체를 DB에 저장하고 관리
- `Domain(=Entity)` : 비지니스 도메인 “객체”
 ex) 회원, 주문 쿠폰 등 주로 데이터베이스에 저장하고 관리됨 <br/><br/><br/>


## API란?
**`JSON format`** 으로 client에게 내려주는 것 -> 서버끼리 통신할때

`@ResponseBody`: body부에 해당 내용을 직접 넣어주겠다는 것으로 API에서 필수
1. string일 경우: `StringConverter`

![image](https://github.com/user-attachments/assets/d0820ca2-03a2-4465-8b76-f30f792ef8ea)
<br/>

2. 객체일 경우: `JsonConverter`

![image](https://github.com/user-attachments/assets/e6301f66-89bb-4233-b35c-2f9ead1736fc)

<br/><br/><br/>

## TestCase 작성하기 **`[Ctrl + Shift + T]`**
** main과 동일하게 test에도 테스트하고자하는 repository 코드를 작성한다.**

이때 `@Test` annotation 이용 ⇒  `import org.junit.jupiter.api.Test;`

**  TestCase는 [given, when, then] 형식으로 작성하기 **


```java
    @Test
    public void save(){
        Member member = new Member();
        member.setName("spring"); // spring이름으로 회원가입

        repository.save(member); //레포에 해당 멤버 저장

        // 저장한 member가 제대로 찾아지는지 확인하기 위해서
        Member result  = repository.findbyId(member.getId()).get();

        // 방법3) member는 이제 가지고 오는 result랑 똑같다.
        // 이걸 많이 사용한다.
        Assertions.assertThat(member).isEqualTo(result);
        
//        // 방법2) 아래와 같이 계속 print를 통해 같은지 안같은지 확인할 순 없기에 Assertions를 이용
//        Assertions.assertEquals(member, result); //기대하는 것

//        // 방법1) 저장한 값 즉 가져온 값이 저장된 member와 같은지를 검증
//        System.out.println("result =" +(result = member));

    }
```


`import org.junit.jupiter.api.AfterEach;`

`@AfterEach` annotation은 **callback 메소드** 라고 보면 된다. 

**즉, TestCase 메소드의 순서를 상관없게 만든다.**

```java
// MemoryMemberRepositoryTest
		@AfterEach
    public void afterEach() {
        repository.clearStore();

    }
//MemoryMemberRepository
public void clearStore(){ // TestCase에서 사용하기위해
        store.clear();
    }
```
















<br/><br/><br/><br/>

[참고]

https://code-lab1.tistory.com/220

https://www.inflearn.com/users/74366/courses?srsltid=AfmBOopARMNbkr7b_0YTFn3G14Jsib3Hj7En8qWVBWOtznzxbDAeU9Vq
