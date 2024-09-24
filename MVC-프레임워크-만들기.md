> 2024.09.14~2024.09.15

# 프론트 컨트롤러 패턴

- 프론트 컨트롤러 서블릿 하나로 클라이언트 요청을 받음
- 프론트 컨트롤러를 통해 **공통 처리** 가능
- 나머지 컨트롤러는 서블릿을 사용하지 않아도 됨

# 프론트 컨트롤러 도입 (v1)

## v1 흐름

## 컨트롤러 인터페이스 생성

- 지금 하는건 URL 매핑 정보 안에서 컨트롤러를 조회하는 방식
- ControllerV1이라는 인터페이스를 정의함.
- 이 인터페이스는 매핑 정보를 저장하는 Map에 서로 다른 컨트롤러를 동일한 형식으로 저장하고, process라는 동일한 메서드를 호출하기 위해서 만들어짐
    - 오버라이딩을 통해 각 컨트롤러에 필요한 동작을 정의하고, 프론트 컨트롤러에서 호출하는 방식으로 동작할 것임

```java
public interface ControllerV1 {
    void process(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException;
}
```

## 인터페이스 상속받은 컨트롤러 생성

- 위에서 정의한 ControllerV1을 상속받은 컨트롤러를 정의함.
- 아직까지 기존 코드에서 달라진건 없고 번거로워지기만 했으나 구조를 리팩토링하기 위해서 필요한 작업임!

<aside>
💡

**어떻게 리팩토링 해야 할까?**

리팩토링을 할 때 같은 구조를 가진 경우 끼리 묶어서 수정하는 것이 좋다. 

전체적인 구조를 수정하고 있는데, 세부 컨트롤러의 구조까지 수정하는 것은 리팩토링으로서 바람직하지 않다 → 지금은 전체적인 구조만 수정할 것

</aside>

```java
public class MemberFormControllerV1 implements ControllerV1 {
    @Override
    public void process(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        String viewPath = "/WEB-INF/views/new-form.jsp";
        RequestDispatcher dispatcher = request.getRequestDispatcher(viewPath);
        dispatcher.forward(request, response);
    }
}
```

## 프론트 컨트롤러 생성

- 다형성 작업이 끝났다면 이제 프론트 컨트롤러를 만들 것임.
- 프론트 컨트롤러에서는 위에서 정의한 컨트롤러를 Map에 담아 저장하고, uri가 특정 컨트롤러와 매핑되면 해당 컨트롤러를 호출하는 식으로 동작함

```java
@WebServlet(name = "frontControllerServletV1", urlPatterns = "/front-controller/v1/*")
public class FrontControllerServletV1 extends HttpServlet {
    private Map<String, ControllerV1> controllerMap = new HashMap<>();

    public FrontControllerServletV1() {
        controllerMap.put("/front-controller/v1/members/new-form", new MemberFormControllerV1());
        controllerMap.put("/front-controller/v1/members/save", new MemberSaveControllerV1());
        controllerMap.put("/front-controller/v1/members", new MemberListControllerV1());
    }

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        System.out.println("FrontControllerServletV1.service");

        // /front-controller/v1/members
        String requestURI = request.getRequestURI();

        ControllerV1 controller = controllerMap.get(requestURI);
        if (controller == null) {
            response.setStatus(HttpServletResponse.SC_NOT_FOUND);
            return;
        }

        controller.process(request, response);
    }
}
```

- `urlPatterns = "/front-controller/v1/*"` 다음과 같이 와일드카드를 사용하면 v1/ 이후에 오는 모든 문자열과 매핑된다
- 결국 **프론트 컨트롤러는 하나의 서블릿**이고, 이전과 달라진 것은 서블릿은 프론트 컨트롤러에서만 사용하고 다른 컨트롤러는 프론트 컨트롤러의 매핑 정보를 통해 호출된다는 점
- Key (URI) / Value (Controller)

1. uri 추출함
2. uri가 일치하는 Map이 있다면 해당 Map의 컨트롤러 호출
3. uri가 일치하는 Map이 없다면 404 반환

```java
String requestURI = request.getRequestURI();

ControllerV1 controller = controllerMap.get(requestURI);
if (controller == null) {
    response.setStatus(HttpServletResponse.SC_NOT_FOUND);
    return;
}
controller.process(request, response);
```

구조적인 프론트 컨트롤러 패턴 도입 성공~~

# View (v2)

## v2 흐름

- 프론트 컨트롤러를 구축해도 뷰를 처리하는 부분은 여전히 중복됨
- 별도로 뷰를 처리하는 객체를 만들 것임

```java
String viewPath = "/WEB-INF/views/members.jsp";
RequestDispatcher dispatcher = request.getRequestDispatcher(viewPath);
dispatcher.forward(request, response);
```

## MyView 생성

- 리팩토링을 위해서 MyView 객체를 만들 것임
- 다음과 같이 `viewPath`를 사용하는 코드에 공통으로 사용할 MyView class 설계함
- **render 메서드는 view 중복 코드를 대체하는 메서드**임

```java
public class MyView {
    private String viewPath;

    public MyView(String viewPath) {
        this.viewPath = viewPath;
    }

    public void render(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        RequestDispatcher dispatcher = request.getRequestDispatcher(viewPath);
        dispatcher.forward(request, response);
    }
}
```

- 원래 다형성을 위해 추가했던 ControllerV1을 수정할 것임
- 반환형이 void → MyView로 변경됨

```java
public interface ControllerV2 {
    MyView process(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException;
}
```

## 프론트 컨트롤러 수정

- 이제 위에서 생성한 MyView를 이용해서 프론트 컨트롤러를 수정할거임
- 기존에는 process메서드를 void 반환하도록 작성했지만, 이번에는 MyView를 반환하도록 작성함
- 따라서 해당 MyView를 거쳐서 render됨

```java
@WebServlet(name="frontControllerServletV2", urlPatterns = "/front-controller/v2/*")
public class FrontControllerServletV2 extends HttpServlet {
    private Map<String, ControllerV2> controllerMap = new HashMap<>();

    public FrontControllerServletV2() {
        controllerMap.put("/front-controller/v2/members/new-form", new MemberFormControllerV2());
        controllerMap.put("/front-controller/v2/members/save", new MemberSaveControllerV2());
        controllerMap.put("/front-controller/v2/members", new MemberListControllerV2());
    }

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        String requestURI = request.getRequestURI();

        ControllerV2 controller = controllerMap.get(requestURI);
        if (controller == null) {
        response.setStatus(HttpServletResponse.SC_NOT_FOUND);
        return;
        }

       MyView view = controller.process(request, response);
        view.render(request, response);
    }
}
```

```java
MyView view = controller.process(request, response);
view.render(request, response);
```

```java
controller.process(request, response);
```

## 컨트롤러 수정

- 기존 viewPath를 이용해서 매번 `RequestDispatcher`를 생성하는 로직을 MyView를 호출하는 로직으로 변경함
- 인터페이스가 바꼈기 때문에 그에 맞게 수정해주는 작업

```java
public class MemberFormControllerV2 implements ControllerV2 {
    @Override
    public MyView process(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        return new MyView("/WEB-INF/views/new-form.jsp");
    }
}
```

- 이런 작업을 거치면 view 공통 코드를 한 번에 처리할 수 있음

# Model (v3)

## v3 흐름

- v3에서는 컨트롤러가 서블릿 기술을 전혀 사용하지 않도록 수정할 것임
- **서블릿 종속성 제거**
    - 컨트롤러 입장에서는 HttpServletRequest/Response가 꼭 필요하지는 않다
    - 요청 파라미터 정보는 Map으로 넘기도록 하면 컨트롤러가 서블릿 기술을 몰라도 동작하게 할 수 있음
- 뷰 이름 중복 제거
    - 컨트롤러 단에서 view 경로가 중복되기 때문에 이런 중복되는 경로를 함께 처리할 것
    - /WEB-INF/views/new-form.jsp → new-form
    - /WEB-INF/views/save-result.jsp → save-result
    - /WEB-INF/views/members → members

## 컨트롤러 인터페이스 생성

- 기존 다형성을 위해 ControllerV1, V2를 생성했으나 모두 request, response를 사용하지 않을 때에도 메서드 매개변수로 받아오는 불편한 점이 있었음
- request에 들어오는 파라미터를 Map으로 변환하고 매개변수로 받아와서 서블릿 요청/응답을 받지 않도록 수정함

```java
public interface ControllerV3 {
    ModelView process(Map<String, String> paramMap);
}
```

- ControllerV3의 반환이 MyView → ModelView로 변경됨
- 원래 MyView 때문에 파라미터를 직접 추출해야 하고 request, response를 무조건 받아와야 했으나, 이 과정을 프론트 컨트롤러가 처리하게 되면서 컨트롤러에서는 서블릿에 대해 자유로워짐
- 멤버변수
    - `viewName` → 논리경로
    - `model` → 컨트롤러를 통해 처리되어 반환될(response) 데이터가 담기는 Map

```java
public class ModelView {
    private String viewName;
    private Map<String, Object> model = new HashMap<>();

    public ModelView(String viewName) {
        this.viewName = viewName;
    }

    public String getViewName() {
        return viewName;
    }

    public void setViewName(String viewName) {
        this.viewName = viewName;
    }

    public Map<String, Object> getModel() {
        return model;
    }

    public void setModel(Map<String, Object> model) {
        this.model = model;
    }
}
```

## 프론트 컨트롤러 수정

- 프론트 컨트롤러가 기존 코드와 달라진 부분은 크게 두 가지인데,
    - 첫번째는 Controller를 상속받은 컨트롤러들에게 `HttpServletRequest`, `HttpServletResponse`가 아닌 `Map<String, String>` 을 전달한다는 점임 (파라미터 전달 방식)
    - 두번째는 물리적인 경로가 아닌, 논리적인 이름으로 컨트롤러를 호출한다는 점

```java
@WebServlet(name = "frontControllerServletV3", urlPatterns = "/front-controller/v3/*")
public class FrontControllerServletV3 extends HttpServlet {
    private Map<String, ControllerV3> controllerMap = new HashMap<>();

    public FrontControllerServletV3() {
        controllerMap.put("/front-controller/v3/members/new-form", new MemberFormControllerV3());
        controllerMap.put("/front-controller/v3/members/save", new MemberSaveControllerV3());
        controllerMap.put("/front-controller/v3/members", new MemberListControllerV3());
    }

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        String requestURI = request.getRequestURI();

        // 1. 컨트롤러 조회
        ControllerV3 controller = controllerMap.get(requestURI);
        if (controller == null) {
            response.setStatus(HttpServletResponse.SC_NOT_FOUND);
            return;
        }

        // 2. 컨트롤러 호출
        // 3. ModelView 반환
        // 파라미터로 들어온 값을 Map으로 변환
        Map<String, String> paramMap = createParamMap(request);
        ModelView mv = controller.process(paramMap);

        // 논리명 new-form
        String viewName = mv.getViewName();

        // 4. viewResolver 호출 (논리주소->물리주소)
        // 5. MyView 반환
        MyView view = viewResolver(viewName);

        // 6. render(model) 호출하여 HTML 응답
        view.render(mv.getModel(), request, response);
    }

    /**
     * 논리적 이름을 물리적 경로로 변환
     * @param viewName
     * @return
     */
    private static MyView viewResolver(String viewName) {
        return new MyView("/WEB-INF/views/" + viewName + ".jsp");
    }

    /**
     * 파라미터로 들어온 값을 추출해서 Map으로 변환함
     * @param request
     * @return
     */
    private static Map<String, String> createParamMap(HttpServletRequest request) {
        Map<String, String> paramMap = new HashMap<>();
        request.getParameterNames().asIterator()
                .forEachRemaining(paramName -> paramMap.put(paramName, request.getParameter(paramName)));
        return paramMap;
    }
}
```

```java
/**
 * 파라미터로 들어온 값을 추출해서 Map으로 변환함
 * @param request
 * @return
 */
private static Map<String, String> createParamMap(HttpServletRequest request) {
    Map<String, String> paramMap = new HashMap<>();
    request.getParameterNames().asIterator()
            .forEachRemaining(paramName -> paramMap.put(paramName, request.getParameter(paramName)));
    return paramMap;
}
```

```java
/**
 * 논리적 이름을 물리적 경로로 변환
 * @param viewName
 * @return
 */
private static MyView viewResolver(String viewName) {
	return new MyView("/WEB-INF/views/" + viewName + ".jsp");
}
```

## 인터페이스 상속받은 컨트롤러

- 위에서 거친 작업을 통해 컨트롤러는 서블릿에 대한 종속성을 해결함
- 따라서, 매개변수에 HttpServlet~ 를 받아올 필요가 없어짐 (Map으로 대체)
- 또한 컨트롤러 단에서 jsp를 호출할 때 전체 경로를 적어주는 불편함을 해결하기 위해서 물리경로→논리경로 변경

```java
public class MemberFormControllerV3 implements ControllerV3 {
    @Override
    public ModelView process(Map<String, String> paramMap) {
        return new ModelView("new-form");
    }
}
```

# Controller (v4)

## 흐름

- v3는 아키텍처는 잘 설계되어 있으나 개발자 입장에서 매번 ModelView에 값을 담아서 보내주는 것은 좀 번거롭고 까다로운 일임
- 좋은 프레임워크는 아키텍처도 중요하지만 실제 개발하는 개발자가 단순하고 편리하게 사용할 수 있어야 함 = 실용성 높아야 함
- 이번에는 ModelView를 없앰. 대신 컨트롤러 메서드에 paramMap과 더불어 model이라는 맵도 생성해서 보내줌 → 개발자는 model에 반환할 값을 넣으면 되고, 뷰의 이름만 반환하면 됨

## 컨트롤러 인터페이스 생성

- 기존 구조에서 모델을 파라미터로 넘기고, 뷰의 논리 이름을 반환하는 방식으로 수정함

```java
public interface ControllerV4 {
    /**
     * @param paramMap
     * @param model
     * @return viewName
     */
    **String** process(Map<String ,String> paramMap, **Map<String, Object> model**);
}
```

## 프론트 컨트롤러 수정

- 프론트 컨트롤러에서는 바뀐 인터페이스에 맞게 기존 ModelView를 지우고 model Map을 생성한다
- view.render에서 ModelView의 model이 아닌, 프론트 컨트롤러에서 만든 model을 넣어주면 개발자 입장에서는 model을 다시 frontcontroller에 반환해줄 필요가 없기 때문에 훨씬 간결해진다

```java
@Override
protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
    String requestURI = request.getRequestURI();

    ControllerV4 controller = controllerMap.get(requestURI);
    if (controller == null) {
        response.setStatus(HttpServletResponse.SC_NOT_FOUND);
        return;
    }

    Map<String, String> paramMap = createParamMap(request);
    Map<String, Object> model = new HashMap<>();
    String viewName = controller.process(paramMap, model);

    MyView view = viewResolver(viewName);

    view.render(model, request, response);
}
```

## 인터페이스 상속받은 컨트롤러

- 앞서 인터페이스와 프론트 컨트롤러를 수정하여 개발자가 사용할 컨트롤러가 어떻게 바꼈는지를 본다

```java
public class MemberFormControllerV4 implements ControllerV4 {
    @Override
    public String process(Map<String, String> paramMap, Map<String, Object> model) {
        return "new-form";
    }
}
```

```java
public class MemberFormControllerV3 implements ControllerV3 {
    @Override
    public ModelView process(Map<String, String> paramMap) {
        **return new ModelView("new-form");**
    }
}
```

```java
@Override
public ModelView process(Map<String, String> paramMap) {
    String username = paramMap.get("username");
    int age = Integer.parseInt(paramMap.get("age"));

    Member member = new Member(username, age);
    memberRepository.save(member);

    ModelView mv = new ModelView("save-result");
    mv.getModel().put("member", member);
    return mv;
}
```

```java
@Override
public String process(Map<String, String> paramMap, Map<String, Object> model) {
    String username = paramMap.get("username");
    int age = Integer.parseInt(paramMap.get("age"));

    Member member = new Member(username, age);
    memberRepository.save(member);

    **model.put("member", member);
    return "save-result";**
}
```

## 정리

- 프레임워크가 점진적으로 발전하는 과정 속에서 이런 방법도 찾을 수 있었다… 가 핵심!
    - 계속해서 더 나은 방향으로 발전시키기 위해 고민해야 한다
- 프레임워크나 공통 기능이 수고로워야 사용하는 개발자가 편리해진다

# Controller (v5)

## 흐름

- 앞서 개발한 프레임워크는 하나의 인터페이스로 형식을 제한하고 있기 때문에 다른 인터페이스를 사용할 수 없음
- **어댑터 패턴**
    - 우리가 개발한 프론트 컨트롤러는 한가지 방식의 컨트롤러 인터페이스만 사용할 수 있음
    - 프론트 컨트롤러가 다양한 방식의 컨트롤러를 처리할 수 있도록 변경함


## 핸들러 어댑터 인터페이스 생성

- 각 버전 별로 핸들러 어댑터를 따로 생성할 것임.
- 형식 통일하기 위해서 다음과 같이 인터페이스 추가
    - 어떤 핸들러가 들어올지 모르기 때문에 Object 사용

```java
public interface MyHandlerAdapter {
    boolean supports(Object handler);
    ModelView handle(HttpServletRequest request, HttpServletResponse response, Object hander) throws ServletException, IOException;

}
```

## v3 핸들러 어댑터 생성

- MyHandlerAdapter 상속받은 ControllerV3HandlerAdapter 생성
- supports 메서드를 통해 해당 인스턴스가 이 인스턴스 유형인지 파악함
    - `handler instanceof ControllerV3`
- handle 메서드를 통해 ControllerV3를 상속받은 컨트롤러가 동작할 수 있도록 처리함

```java
public class ControllerV3HandlerAdapter implements MyHandlerAdapter {
    @Override
    public boolean supports(Object handler) {
        // 핸들러가 ControllerV3 인스턴스인지 물어봄 false/true
        return (handler instanceof ControllerV3);
    }

    @Override
    public ModelView handle(HttpServletRequest request, HttpServletResponse response, Object handler) throws ServletException, IOException {
        ControllerV3 controller = (ControllerV3) handler;

        Map<String, String> paramMap = createParamMap(request);
        ModelView mv = controller.process(paramMap);

        return mv;
    }

    private static Map<String, String> createParamMap(HttpServletRequest request) {
        Map<String, String> paramMap = new HashMap<>();
        request.getParameterNames().asIterator()
                .forEachRemaining(paramName -> paramMap.put(paramName, request.getParameter(paramName)));
        return paramMap;
    }
}

```

## 프론트 컨트롤러 수정

- 프론트 컨트롤러에서는 위에서 생성한 어댑터를 저장할 멤버를 추가
    - `private final List<MyHandlerAdapter> handlerAdapters = new ArrayList<>();`
- 핸들러 어댑터에서 정의한 supports 메서드 통해서 현재의 핸들러 어댑터 반환
    - `MyHandlerAdapter adapter = getHandlerAdapter(handler);`

```java
@WebServlet(name = "frontControllerServletV5", urlPatterns = "/front-controller/v5/*")
public class FrontControllerServletV5 extends HttpServlet {
    private final Map<String, Object> handlerMappingMap = new HashMap<>();
    **private final List<MyHandlerAdapter> handlerAdapters = new ArrayList<>();**

    public FrontControllerServletV5() {
        initHandlerMappingMap();
        initHandlerAdapters();
    }

    private void initHandlerMappingMap() {
        handlerMappingMap.put("/front-controller/v5/v3/members/new-form", new MemberFormControllerV3());
        handlerMappingMap.put("/front-controller/v5/v3/members/save", new MemberSaveControllerV3());
        handlerMappingMap.put("/front-controller/v5/v3/members", new MemberListControllerV3());
    }

    private void initHandlerAdapters() {
        handlerAdapters.add(new ControllerV3HandlerAdapter());
    }

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        // MemberFormControllerV3
        Object handler = getHandler(request);

        if (handler == null) {
            response.setStatus(HttpServletResponse.SC_NOT_FOUND);
            return;
        }

        // ControllerV3HandlerAdapter
        **MyHandlerAdapter adapter = getHandlerAdapter(handler);**

        ModelView mv = adapter.handle(request, response, handler);

        String viewName = mv.getViewName();
        MyView view = viewResolver(viewName);

        view.render(mv.getModel(), request, response);
    }

    private MyHandlerAdapter getHandlerAdapter(Object handler) {
        for (MyHandlerAdapter handlerAdapter : handlerAdapters) {
            if (handlerAdapter.supports(handler)) {
                return handlerAdapter;
            }
        }
        throw new IllegalArgumentException("handler adapter를 찾을 수 없습니다. handler = " + handler);
    }

    private Object getHandler(HttpServletRequest request) {
        String requestURI = request.getRequestURI();
        return handlerMappingMap.get(requestURI);
    }

    private static MyView viewResolver(String viewName) {
        return new MyView("/WEB-INF/views/" + viewName + ".jsp");
    }
}
```

```java
private MyHandlerAdapter getHandlerAdapter(Object handler) {
    for (MyHandlerAdapter handlerAdapter : handlerAdapters) {
        if (handlerAdapter.supports(handler)) {
            return handlerAdapter;
        }
    }
    throw new IllegalArgumentException("handler adapter를 찾을 수 없습니다. handler = " + handler);
}
```

## v4 핸들러 어댑터 생성

- v4 인터페이스를 상속받은 컨트롤러를 처리하도록 v4 핸들러 어댑터 생성

```java
public class ControllerV4HandlerAdapter implements MyHandlerAdapter {
    @Override
    public boolean supports(Object handler) {
        return (handler instanceof ControllerV4);
    }

    @Override
    public ModelView handle(HttpServletRequest request, HttpServletResponse response, Object handler) throws ServletException, IOException {
        ControllerV4 controller = (ControllerV4) handler;

        Map<String, String> paramMap = createParamMap(request);
        HashMap<String, Object> model = new HashMap<>();

        String viewName = controller.process(paramMap, model);

        // 어댑터 역할
        ModelView mv = new ModelView(viewName);
        mv.setModel(model);

        return mv;
    }

    private static Map<String, String> createParamMap(HttpServletRequest request) {
        Map<String, String> paramMap = new HashMap<>();
        request.getParameterNames().asIterator()
                .forEachRemaining(paramName -> paramMap.put(paramName, request.getParameter(paramName)));
        return paramMap;
    }
}
```

## 프론트 컨트롤러에 핸들러 어댑터 정보 추가

- 프론트 컨트롤러는 **별도의 코드를 건들 필요 없이** handlerAdapters에 핸들러 어댑터 추가
- 기능을 추가하더라도 메인 코드(프론트 컨트롤러)를 건들 필요가 없어짐

```java
private void initHandlerAdapters() {
    handlerAdapters.add(new ControllerV3HandlerAdapter());
    handlerAdapters.add(new ControllerV4HandlerAdapter());
}
```

# 정리

- 지금까지 만든게 인터페이스 기반의 스프링 MVC 핵심 구조. 여기서 어노테이션 방식으로 진화한게 지금의 스프링 MVC
- **애플리케이션 구조를 바꿀 때**는 세세한 코드를 바꿀건지, 구조적인 큰 틀을 바꿀건지 레벨을 확실하게 나눠서 **같은 레벨끼리 작업하는 것이 좋다**
- view 분류
    - `dispatcher`에 대해 중복되는 로직 분리
- model 추가
    - 서블릿 종속성 제거
    - 뷰 이름 중복 제거
- 단순하고 실용적인 컨트롤러
    - 개발자 입장에서 modelView를 직접 생성하고 반환하지 않도록 인터페이스 제공
- 유연한 컨트롤러
    - 어댑터 도입
    - 어댑터 추가해서 프레임워크 유연하고 확장성 있게 설계
    - → 지금의 스프링MVC처럼 애노테이션 사용해서 컨트롤러 편하게 사용하려면? 애노테이션 지원하는 어댑터 추가하면 됨
- 즉, 다형성과 어댑터 덕에 기존 구조를 유지하면서 프레임워크의 기능을 확장할 수 있다