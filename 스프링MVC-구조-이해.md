> 2024.09.20

# 스프링 MVC 전체 구조

## 흐름 보기

앞에서 만든 FrontController가 실제 스프링 MVC에서는 `DispatcherServlet`으로 구현되어 있음

<aside>
💡

**DispatcherServlet 흐름**

1. **핸들러 조회**: 핸들러 매핑을 통해 요청 URL에 매핑된 핸들러 조회
2. **핸들러 어댑터 조회**: 핸들러를 실행할 수 있는 핸들러 어댑터 조회
3. **핸들러 어댑터 실행**: 핸들러 어댑터 실행
4. **핸들러 실행: 핸들러** 어댑터가 실제 핸들러 실행
5. **ModelAndView 반환**: 핸들러 어댑터는 반환받은 정보를 ModelAndView로 변환해서 반환
6. **viewResolver 호출**: 뷰 리졸버 찾고 실행
7. **View 반환**: 뷰 리졸거나 논리이름→물리이름으로 바꾸고 렌더링 담당하는 뷰 객체 반환
8. **뷰 렌더링**: 뷰를 통해 뷰 렌더링
</aside>

## 주요 인터페이스

<aside>
💡

대부분을 인터페이스로 제공하기 때문에 DispatcherServlet의 변경 없이 원하는 기능을 변경하거나 확장할 수 있다

</aside>

- 핸들러 매핑 `org.springframework.web.servlet.HandlerMapping`
- 핸들러 어댑터 `org.springframework.web.servlet.HandlerAdapter`
- 뷰 리졸버 `org.springframework.web.servlet.ViewResolver`
- 뷰 `org.springframework.web.servlet.View`

# 핸들러 매핑과 핸들러 어댑터

## Controller 인터페이스 (구)

- 스프링 빈의 이름을 URL과 매핑하는 방식으로 사용한다. 어떻게 호출하는 걸까?

```java
import org.springframework.web.servlet.mvc.Controller;

@Component("/springmvc/old-controller")
public class OldController implements Controller {

    @Override
    public ModelAndView handleRequest(HttpServletRequest request, HttpServletResponse response) throws Exception {
        System.out.println("OldController.handleRequest");
        return null;
    }
}
```

- **핸들러 매핑 (HandlerMapping)**
    - 핸들러 매핑에서 컨트롤러를 찾을 수 있어야 함
    - 여기서는 스프링 빈의 이름으로 핸들러를 찾는 식으로 동작함
- **핸들러 어댑터(Handler Adapter)**
    - 핸들러 매핑을 통해 찾은 핸들러를 실행할 수 있는 핸들러 어댑터
    - Controller라는 인터페이스를 실행할 수 있는 핸들러 어댑터를 찾고 실행해야 함

## 구형 인터페이스 흐름

1. 핸들러 매핑으로 핸들러 조회
2. 핸들러 어댑터 조회
3. 핸들러 어댑터 실행
- Contoller 실행 시 사용된 객체
    - HandlerMapping = BeanNameUrlHandlerMapping
    - HandlerAdapter = SimpleControllerHandlerAdapter

## HttpRequestHandler 인터페이스 (신)

- Servlet과 유사한 형태로 구현된 핸들러

```java
@Component("/springmvc/request-handler")
public class MyHttpRequestHandler implements HttpRequestHandler {
    @Override
    public void handleRequest(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        System.out.println("MyHttpRequestHandler.handleRequest");
    }
}
```

## 신형 인터페이스 흐름

1. 핸들러 매핑으로 핸들러 조회
2. 핸들러 어댑터 조회
3. 핸들러 어댑터 실행
- MyHttpRequestHandler 실행 시 사용된 객체
    - HandlerMapping = BeanNameUrlHandlerMapping
    - HandlerAdapter = HttpRequestHandlerAdapter

## 정리

**`@RequestMapping`**

다양한 방법의 핸들러가 존재하지만 이를 사용하는 흐름은 동일함

가장 우선순위가 높은 핸들러 매핑과 어댑터는 `RequestMappingHandlerMapping`, `RequestMappingHandlerAdapter`

@RequestMapping 앞글자를 따서 만든 이름, 애노테이션 기반의 컨트롤러를 지원하는 매핑과 어댑터임. 실무에서는 대부분 이 방법을 사용함

# 뷰 리졸버

<aside>
💡

**스프링부트가 자주 등록하는 뷰 리졸버**

1 = BeanNameViewResolver: 빈 이름으로 뷰를 찾아서 반환함

2 = InternalResourceViewResolver: JSP를 처리할 수 있는 뷰를 반환함

</aside>

1. **핸들러 어댑터 호출**
    1. 뷰 논리 이름 획득
2. **ViewResolver 호출**
    1. new-form 뷰 이름으로 viewResolver 순서대로 호출함
        1. BeanNameViewResolver는 스프링 빈으로 등록된 뷰를 찾지만 없음
        2. InternalResourceViewResolver가 호출됨
3. **InternalResourceViewResolver**
    1. InternalResourceView 반환
4. **뷰 - InternalResourceView**
    1. InternalResourceView는 forward() 호출해서 처리하는 경우 사용함
5. **view.render()**
    1. view.render() 호출되고 InternalResourceView는 forward() 사용해서 JSP 실행

```java
@Component("/springmvc/old-controller")
public class OldController implements Controller {

    @Override
    public ModelAndView handleRequest(HttpServletRequest request, HttpServletResponse response) throws Exception {
        System.out.println("OldController.handleRequest");
        return new ModelAndView("new-form");
    }
}
```

자바 코드만으로는 오류가 나는데, 이 때 application에 다음과 같은 설정 추가

```bash
spring.mvc.view.prefix=/WEB-INF/views/
spring.mvc.view.suffix=.jsp
```

application의 설정은 아래의 코드 설정을 대신해줌

```java
@ServletComponentScan // servlet 자동 등록
@SpringBootApplication
public class ServletApplication {

	...
	@Bean
	InternalResourceViewResolver internalResourceViewResolver(){
		return new InternalResourceViewResolver("/WEB-INF/views/", ".jsp");
	}
}
```

# 스프링 MVC 시작하기

- 어댑터와 핸들러 중 가장 우선순위가 높은 것은 `RequestMappingHandlerMapping`, `RequestMappingHandlerAdapter`이다. 애노테이션 기반의 컨트롤러를 지원하는 핸들러 매핑과 어댑터이다.
- @Controller
    - 내부에 @Component가 있어서 컴포넌트 스캔 대상이 된다.
    
    ```java
    @Target(ElementType.TYPE)
    @Retention(RetentionPolicy.RUNTIME)
    @Documented
    @Component
    public @interface Controller {
    
    	/**
    	 * Alias for {@link Component#value}.
    	 */
    	@AliasFor(annotation = Component.class)
    	String value() default "";
    
    }
    ```
    
- @RequestMapping
    - 요청 정보를 매핑한다. 해당 url 호출 시 이 메서드가 호출되며, 어댑터 우선순위가 가장 높다
- ModelAndView
    - 모델과 뷰 정보를 담아서 반환한다

```java
@Controller
public class SpringMemberFormControllerV1 {
    @RequestMapping("/springmvc/v1/members/new-form")
    public ModelAndView process() {
        return new ModelAndView("new-form");
    }
}
```

```java
@Controller
public class SpringMemberSaveControllerV1 {
    private MemberRepository memberRepository = MemberRepository.getInstance();

    @RequestMapping("/springmvc/v1/members/save")
    public ModelAndView process(HttpServletRequest request, HttpServletResponse response) {
        String username = request.getParameter("username");
        int age = Integer.parseInt(request.getParameter("age"));

        Member member = new Member(username, age);
        memberRepository.save(member);

        ModelAndView mv = new ModelAndView("save-result");
        mv.addObject("member", member);
        return mv;
    }
}
```

```java
@Controller
public class SpringMemberListControllerV1 {
    private final MemberRepository memberRepository = MemberRepository.getInstance();

    @RequestMapping("/springmvc/v1/members")
    public ModelAndView process() {
        List<Member> members = memberRepository.findAll();

        ModelAndView mv = new ModelAndView("members");
        mv.addObject("members", members);

        return mv;
    }
}
```

# 스프링 MVC 컨트롤러 통합

연관된 기능을 하는 경우 아래와 같이 하나의 클래스를 조합할 수 있다.

- @RequestMapping("/springmvc/v2/members")
    - 사용 시 중복되는 url을 하나로 통합할 수 있음

```java
@Controller
@RequestMapping("/springmvc/v2/members")
public class SpringMemberControllerV2 {
    private MemberRepository memberRepository = MemberRepository.getInstance();

    @RequestMapping("/new-form")
    public ModelAndView newForm() {
        return new ModelAndView("new-form");
    }

    @RequestMapping
    public ModelAndView members() {
        List<Member> members = memberRepository.findAll();

        ModelAndView mv = new ModelAndView("members");
        mv.addObject("members", members);

        return mv;
    }

    @RequestMapping("/save")
    public ModelAndView save(HttpServletRequest request, HttpServletResponse response) {
        String username = request.getParameter("username");
        int age = Integer.parseInt(request.getParameter("age"));

        Member member = new Member(username, age);
        memberRepository.save(member);

        ModelAndView mv = new ModelAndView("save-result");
        mv.addObject("member", member);
        return mv;
    }
}

```

# 스프링 MVC 실용적인 방식

- Model 파라미터
    - `public String members(Model model)`
- ViewName 직접 반환
- @RequestParam 사용
    - `@RequestParam("username") String username,
    @RequestParam("age") int age`
- @RequestMapping + @GetMapping, @PostMapping

```java
@Controller
@RequestMapping("/springmvc/v4/members")
public class SpringMemberControllerV4 {
    private MemberRepository memberRepository = MemberRepository.getInstance();

//    @RequestMapping(value = "/new-form", method = RequestMethod.GET)
    @GetMapping("/new-form")
    public String newForm() {
        return "new-form";
    }

//    @RequestMapping(method = RequestMethod.GET)
    @GetMapping
    public String members(Model model) {
        List<Member> members = memberRepository.findAll();

        model.addAttribute("members", members);
        return "members";
    }

//    @RequestMapping(value = "/save", method = RequestMethod.POST)
    @PostMapping("/save")
    public String save(@RequestParam("username") String username,
                       @RequestParam("age") int age,
                       Model model) {
        Member member = new Member(username, age);
        memberRepository.save(member);

        model.addAttribute("member", member);
        return "save-result";
    }
}
```