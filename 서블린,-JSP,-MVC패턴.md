> 2024.09.11~2024.09.14

# 회원 관리 웹 애플리케이션 요구사항

*이 파트는 MVC가 생겨난 이유를 보여주는 파트라고 생각해서 깊게 공부하지 않고 빠르게 넘어감


> 💡 **회원  정보** <br/>
> 이름: username <br/>
> 나이: age<br/>


- 회원 저장
- 회원 목록 조회

## Member, MemberRepository 적용

```java
@Getter
@Setter
public class Member {
    private Long id;
    private String username;
    private int age;

    public Member() { }

    public Member(String username, int age) {
        this.username = username;
        this.age = age;
    }
}
```

```java
public class MemberRepository {
    // 동시성 문제 고려하여 실무에서 ConcurrentHashMap, AtomicLong 사용 고려
    private static Map<Long, Member> store = new HashMap<>();
    private static long sequence = 0L;

    // 싱글톤 사용 위해서 static final 로 설정
    private static final MemberRepository instance = new MemberRepository();

    public static MemberRepository getInstance() {
        return instance;
    }

    private MemberRepository() { }

    public Member save(Member member) {
        member.setId(++sequence);
        store.put(member.getId(), member);
        return member;
    }

    public Member findById(Long id) {
        return store.get(id);
    }

    public List<Member> findAll() {
        return new ArrayList<>(store.values());
    }

    public void clearStore() {
        store.clear();
    }
}

```

## 테스트코드 작성하기

단축키: `cmd` + `shift` + `T`

```java
class MemberRepositoryTest {
    MemberRepository memberRepository = MemberRepository.getInstance();

    @AfterEach
    void afterEach(){
        memberRepository.clearStore();
    }
    ...
}
```

```java
@Test
void 사용자_저장되는지_확인(){
    //given
    Member member = new Member("hello", 20);

    //when
    Member save = memberRepository.save(member);

    //then
    Member findMember = memberRepository.findById(save.getId());
    Assertions.assertEquals(save, findMember);
}
```

```java
@Test
void findAll_모두_조회되는지_확인(){
    //given
    Member member1 = new Member("member1", 20);
    Member member2 = new Member("member2", 30);

    memberRepository.save(member1);
    memberRepository.save(member2);

    //when
    List<Member> all = memberRepository.findAll();

    //then
    Assertions.assertThat(all.size()).isEqualTo(2);
    Assertions.assertThat(all).contains(member1, member2);
}
```

# 서블릿으로 만들기

- 서블릿과 html으로 웹페이지를 만들 수 있음. (동적인 것도 가능)

## MemberFormServlet

```java
@Override
protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
    response.setContentType("text/html");
    response.setCharacterEncoding("utf-8");

    PrintWriter w = response.getWriter();
    w.write("<!DOCTYPE html>\n" +
            "<html>\n" +
            "<head>\n" +
            "    <meta charset=\"UTF-8\">\n" +
            "    <title>Title</title>\n" +
            "</head>\n" +
            "<body>\n" +
            "<form action=\"/servlet/members/save\" method=\"post\">\n" +
            "    username: <input type=\"text\" name=\"username\" />\n" +
            "    age:      <input type=\"text\" name=\"age\" />\n" +
            "    <button type=\"submit\">전송</button>\n" +
            "</form>\n" +
            "</body>\n" +
            "</html>\n");
}
```

## MemberSaveServlet

```java
@Override
protected void service(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
    System.out.println("MemberSaveServlet.service");
    String username = req.getParameter("username");
    int age = Integer.parseInt(req.getParameter("age"));

    Member member = new Member(username, age);
    memberRepository.save(member);

    resp.setContentType("text/html");
    resp.setCharacterEncoding("utf-8");
    PrintWriter w = resp.getWriter();
    w.write("<html>\n" +
            "<head>\n" +
            "    <meta charset=\"UTF-8\">\n" +
            "</head>\n" +
            "<body>\n" +
            "성공\n" +
            "<ul>\n" +
            "    <li>id="+member.getId()+"</li>\n" +
            "    <li>username="+member.getUsername()+"</li>\n" +
            "    <li>age="+member.getAge()+"</li>\n" +
            "</ul>\n" +
            "<a href=\"/index.html\">메인</a>\n" +
            "</body>\n" +
            "</html>");
}
```

## MemberListServlet

```java
@Override
protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
    List<Member> members = memberRepository.findAll();

    response.setContentType("text/html");
    response.setCharacterEncoding("utf-8");

    PrintWriter w = response.getWriter();
    w.write("<html>");
    w.write("<head>");
    w.write("    <meta charset=\"UTF-8\">");
    w.write("    <title>Title</title>");
    w.write("</head>");
    w.write("<body>");
    w.write("<a href=\"/index.html\">메인</a>");
    w.write("<table>");
    w.write("    <thead>");
    w.write("    <th>id</th>");
    w.write("    <th>username</th>");
    w.write("    <th>age</th>");
    w.write("    </thead>");
    w.write("    <tbody>");

    for (Member member : members) {
        w.write("    <tr>");
        w.write("        <td>"+member.getId()+"</td>");
        w.write("        <td>"+member.getUsername()+"</td>");
        w.write("        <td>"+member.getAge()+"</td>");
        w.write("    </tr>");
    }

    w.write("    </tbody>");
    w.write("</table>");
    w.write("</body>");
    w.write("</html>");

}
```


# JSP로 만들기

- html을 직접 만들어내는 것보다 html 문서에 동적으로 변경해야 하는 부분에만 자바 코드를 넣을 수 있으면 더 편리함.  → **템플릿 엔진**
- 템플릿 엔진에는 JSP, Thymeleaf, Freemarker, Velocity 등 있음

## 회원 정보 입력하기

```html
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
<form action="/jsp/members/save.jsp" method="post">
    username: <input type="text" name="username" />
    age:      <input type="text" name="age" />
    <button type="submit">전송</button>
</form>
</body>
</html>
```

## 회원 정보 저장하기

```html
**<%@ page import="hello.servlet.domain.member.Member" %>
<%@ page import="hello.servlet.domain.member.MemberRepository" %>**
<%--
  Created by IntelliJ IDEA.
  User: soobin
  Date: 9/14/24
  Time: 5:29 PM
  To change this template use File | Settings | File Templates.
--%>
****<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%
    MemberRepository memberRepository = MemberRepository.getInstance();

    System.out.println("MemberSaveServlet.service");
    String username = request.getParameter("username");
    int age = Integer.parseInt(request.getParameter("age"));

    Member member = new Member(username, age);
    memberRepository.save(member);
%>
<html>
<head>
    <title>Title</title>
</head>
<body>
성공
<ul>
    <li>id=<%=member.getId()%></li>
    <li>id=<%=member.getUsername()%></li>
    <li>id=<%=member.getAge()%></li>
</ul>
<a href="/index.html">메인</a>
</body>
</html>
```

## 회원 목록 조회하기

- 마찬가지로 동적인 부분만 jsp 문법으로 작성

```html
<%@ page import="hello.servlet.domain.member.Member" %>
<%@ page import="hello.servlet.domain.member.MemberRepository" %>
<%@ page import="java.util.List" %>
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%
  MemberRepository memberRepository = MemberRepository.getInstance();
  List<Member> members = memberRepository.findAll();
%>
<html>
<head>
    <title>Title</title>
</head>
<body>
<a href="/index.html">메인</a>
<table>
  <thead>
  <th>id</th>
  <th>username</th>
  <th>age</th>
  </thead>
  <tbody>
  <%
    for (Member member : members) {
      out.write("    <tr>");
      out.write("        <td>" + member.getId() + "</td>");
      out.write("        <td>" + member.getUsername() + "</td>");
      out.write("        <td>" + member.getAge() + "</td>");
      out.write("    </tr>");
    }
  %>
  </tbody>
</table>

</body>
</html>
```

## 정리

- 실행 시 .jsp까지 모두 적어야 실행 됨
- jsp는 자바 코드를 그대로 이요할 수 있음
    - `<%@ page import=”hello.servlet.domain.member.MemberRepository” %>`
    - import문도 자바와 같음
- `<% %>` 이 부분에는 자바 코드를 입력할 수 있음

# MVC로 만들기

## 개요

> 💡 **변경의 라이프 사이클**<br/>
> **UI를 변경하는 일**과 **비즈니스 로직을 변경하는 일**은 각각 다르게 발생할 가능성이 높고, 대부분 서로에게 영향을 주지 않음. <br/>
> 변경의 라이프 사이클이 다른 부분을 하나의 코드로 관리하는 것은 유지보수하기 좋지 않음 (UI가 많이 변하면 함께 변경될 가능성이 있음)


- 컨트롤러: HTTP 요청 받아서 파라미터 검증, 비즈니스 로직 실행
- 모델: 뷰에 출력할 데이터 담아둠. 뷰가 필요한 데이터를 모두 모델에 담아서 전달하는 덕분에 뷰는 비즈니스 로직이나 데이터 접근을 몰라도 되고 화면을 렌더링 하는 일에 집중할 수 있음
- 뷰: 모델에 담긴 데이터를 사용해서 화면에 그리는 일에 집중함

## 적용

### 회원 정보 입력하기

```java
@Override
protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
    String viewPath = "/WEB_INF/views/new-form.jsp";
    RequestDispatcher dispatcher = request.getRequestDispatcher(viewPath);
    dispatcher.forward(request, response);
}
```

```html
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>

<!-- 상대경로 사용, [현재 URL이 속한 계층 경로 + /save] -->
<form action="save" method="post">
    username: <input type="text" name="username" />
    age:      <input type="text" name="age" />
    <button type="submit">전송</button>
</form>

</body>
</html>
```

### 회원 정보 저장하기

```java
@WebServlet(name = "mvcMemberSaveServlet", urlPatterns = "/servlet-mvc/members/save")
public class MvcMemberSaveServlet extends HttpServlet {

    private MemberRepository memberRepository = MemberRepository.getInstance();

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

        String username = request.getParameter("username");
        int age = Integer.parseInt(request.getParameter("age"));

        Member member = new Member(username, age);
        memberRepository.save(member);

        //Model에 데이터를 보관한다.
        request.setAttribute("member", member);

        String viewPath = "/WEB-INF/views/save-result.jsp";
        RequestDispatcher dispatcher = request.getRequestDispatcher(viewPath);
        dispatcher.forward(request, response);
    }
}
```

```html
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <title>Title</title>
</head>
<body>
성공
<ul>
    <li>id=${member.id}</li>
    <li>username=${member.username}</li>
    <li>age=${member.age}</li>
</ul>
<a href="/index.html">메인</a>
</body>
</html>
```

### 회원 목록 조회하기

```java
@WebServlet(name = "mvcMemberListServlet", urlPatterns = "/servlet-mvc/members")
public class MvcMemberListServlet extends HttpServlet {

    private MemberRepository memberRepository = MemberRepository.getInstance();

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

        List<Member> members = memberRepository.findAll();

        request.setAttribute("members", members);

        String viewPath = "/WEB-INF/views/members.jsp";
        RequestDispatcher dispatcher = request.getRequestDispatcher(viewPath);
        dispatcher.forward(request, response);
    }
}
```

```html
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<html>
<head>
  <meta charset="UTF-8">
  <title>Title</title>
</head>
<body>
<a href="/index.html">메인</a>
<table>
  <thead>
  <th>id</th>
  <th>username</th>
  <th>age</th>
  </thead>
  <tbody>
  
  <c:forEach var="item" items="${members}">
    <tr>
      <td>${item.id}</td>
      <td>${item.username}</td>
      <td>${item.age}</td>
    </tr>
  </c:forEach>
  
  </tbody>
</table>
</body>
</html>
```

## 한계

- **포워드 중복**
    - 앞단에 공통적으로 등장하는 로직이 있음
    - RequestDispatcher을 중복으로 호출해야 함
- **사용하지 않는 코드**
    - request, response는 사용하지 않는 경우가 있음
    - 불필요한 인자를 받게 됨
- **공통 처리가 어렵다 ****
    - 로그 출력하거나 공통으로 넣어야 하는 기능을 처리하기가 어려움

→ **프론트 컨트롤러 패턴**을 도입하면 이런 문제를 해결할 수 있음. 스프링 MVC의 핵심도 프론트 컨트롤러

- 컨트롤러 호출 전 공통 기능을 처리해야 함. 수문장 역할!
- 우리만의 프레임워크를 만든다고 생각하면 됨

## 정리

- MVC 프레임워크는 **프론트 컨트롤러**를 구현한 것임
- 우리도 다음 장부터 프론트 컨트롤러를 만들 것 !!