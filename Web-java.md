## web application
정적 웹 애플리케이션 기능 + 동적인 서비스

[깃헙주소](https://github.com/gilbutITbook/006895)
---
### 톰캣 컨테이너에서 웹 앱 동작 과정
1. 웹브라우저에서 컨텍스트 이름으로 요청
2. 요청을 받은 톰캣 컨테이너는 요청한 컨텍스트 이름이 server.xml에 있는지 확인
3. 해당 컨텍스트 이름이 있으면 컨텍스트 이름에 대한 실제 웹 앱이 있는 경로로 가서 요청한 main.html을 클라이언트 웹 브라우저로 전송
4. 웹 브라우저는 전송된 main.html을 브라우저에 나타낸다
---
톰캣에 프로젝트 등록하는 법: server-add and remove-configured에 add
-> server.xml에 보면 프로젝트 추가되어 있는 것 확인 가능
---

### 웹 앱 서비스하기(톰캣에 배치하기)
* 프로젝트를 war 압축 파일로 만든 후 FTP를 이용해 톰캣이 미리 설치된 리눅스나 유닉스 같은 운영 서버에 업로드
* 텔넷을 이용해 bin 폴더의 Tomcat.exe을 다시 실행하면 톰캣 실행 시 war 파일의 압축이 해제됨과 동시에 자동으로 등록되어 웹 앱 실행

## 서블릿
서블릿
* 서버 쪽에서 실행되면서 클라이언트의 요청에 따라 동적으로 서비스를 제공하는 자바 클래스
* 서블릿은 자바의 일반적인 특징을 모두 가짐
* 서블릿은 일반 자바 프로그램과 다르게 독자적으로 실행되지 못하고 톰캣과 같은 JSP/Servlet 컨테이너에서 실행됨
* 스레드 방식

클라이언트 - 웹 서버 - 웹 애플리케이션 서버(WAS) - 서블릿

### 서블릿 API 계층 구조와 기능

서블릿 API는 servlet과 servletconfig 인터페이스를 구현해 제공하며 GenericServlet 추상 클래스가 이 두 인터페이스의 추상 메서드를 구현함. 이 GenericServlet을 다시 HttpServlet이 상속받음

servlet interface: init(), service(), destroy()

### 서블릿 생명주기
* 초기화: init()
* 작업수행: doGet(), doPost()
* 종료: destroy()

*do로 시작하는 메서드는 서블릿의 핵심 기능을 처리하므로 반드시 구현*

### 서블릿 생성

* 사용자 정의 서블릿은 HttpServlet 클래스를 상속받아서 만듬
* tomcat의 servlet-api.jar apply
* 서블릿은 메모리에 존재하는 서블릿을 재사용함으로써 훨씬 빠르고 효율적으로 동작함
* 애너테이션(주석)을 통한 서블릿 매핑: 애너테이션이 적용되는 클래스는 반드시 HttpServlet 클래스를 상속받아야 한다
```
@WebServlet("/servlet mapping name")
```

## 서블릿 기초

웹 브라우저 요청을 스레드 방식으로 처리하는 기술 -> 서블릿

### 서블릿 기본 기능
1. 클라이언트로부터 요청 받음
2. 비지니스 로직 처리
3. 처리된 결과를 클라이언트에게 리턴


요청 api: javax.servlet.http.HttpServletRequest class
응답 api: javax.servlet.http.HttpServletResponse class

#### form tag: 
form tag를 이용해서 브라우저에서 서블릿으로 사용자의 요청이나 데이터를 전송하고, 서블릿이 데이터를 받아옴

```
객체지향의 사실과 오해
프로토타입과 객체
자바: 클래스 기반 객체 모델
javascript: 프로토타입 기반 객체 모델
Node.js와 Spring 차이 명확하게
```

```xml
<form name="frmInput" method="get" action="input">
   아이디  :<input type="text" name="user_id"><br>
   비밀번호:<input type="password" name="user_pw"><br>
   <input type="checkbox" name="subject" value="java" checked >자바
   <input type="checkbox" name="subject" value="C언어">C언어
   <input type="checkbox" name="subject" value="JSP">JSP
   <input type="checkbox" name="subject" value="안드로이드">안드로이드 
   <br><br>
   <input type="submit" value="전송">   
   <input type="reset" value="초기화">
  </form>
```

_issue: calc servlet에서 printwriter한게 브라우저 화면에 출력이 안되고 404가 뜬다_


* GET: 보안 취약, ?, & 사용, 최대 255자
* POST: HEAD 영역에 숨겨진 채 전송, 보안에 유리, 느림, 데이터 용량 무제한


get, post 둘 다 쓸 경우에는 doHandle로 보내기

```java
String user_id=request.getParameter("user_id");
String[] subject=request.getParameterValues("subject");
```

enumeration: 열거


서블릿이 클라이언트에 응답하는 과정
1. setContentType()을 이용해 MIME-TYPE을 지정
2. 데이터를 출력할 PrintWriter 객체를 생성
3. 출력 데이터를 HTML 형식으로 만듬
4. PrintWriter의 print()나 println()을 이용해 데이터를 출력

✍🏼_tomcat8.5에서는 printwriter로 출력이 안됐는데 tomcat9에서는 출력이 된다_


✍🏼_정확히는 모르겠지만 서블릿이 잘 안돌아갈때는 패키지를 분리해주면 된다_


✍🏼_서버 리스타트도 도움이 된다_


## 서블릿 비지니스 로직 처리

예) 책 제목을 쇼핑몰에서 검색창에 입력하고 검색 버튼을 누르면 책 제목이 서블릿으로 전송된다. 서블릿은 책 제목을 전송받아 책 제목에 대한 정보를 데이터베이스 연동 기능을 이요해 조회한다. 그리고 조회한 결과를 서블릿 응답 기능을 이용해 클라이언트 브라우저에 전송하여 결과를 보여준다.


* 웹 사이트 회원 등록 요청 처리
* 웹 사이트 로그인 요청 처리
* 쇼핑몰 상품 주문 처리


✍🏼_오라클에서는 현재 시간 넣을 때 sysdate 쓰면 되지만, mysql에서는 TIMESTAMP DEFAULT NOW()를 쓴다_


DAO, Servlet, VO(Value Object) 클래스 생성
* servlet: sql문으로 조회할 dao 객체 생성, 출력
* DAO: 회원 정보 조회 sql문 실행하여 조회한 레코드들의 컬럼 값을 memberVO 객체의 속성에 설정한 다음, arraylist에 저장하고 호출한 곳으로 반환
* VO: 테이블에서 조회한 레코드의 컬럼 값을 속성에 저장, 각각의 컬럼마다 속성/getter/setter 생성


```java
private static final String url = "jdbc:mysql://localhost/bookshop?serverTimezone=Asia/Seoul";
```
✍🏼_date에서 에러가 날때 jdbc url에 옵션 추가_
[출처](https://offbyone.tistory.com/318)


#### PreparedStatement
Statement를 이용해서 데이터베이스와 연동할 경우에는 연동할때마다 dbms에서 다시 sql문을 컴파일해야 해서 속도가 느리다

처음 프리컴파일한 후에 다시 컴파일을 수행하지 않는다. 반복작업을 할때 시간이 많이 단축될 수 있다.


### DataSource를 이용해 데이터베이스 연동하기
웹 앱이 실행됨에 따라 동시에 연동할 데이터베이스와의 연결을 미리 설정해 둠. 그리고 필요할 때마다 미리 연결해 놓은 상태를 이용해 빠르게 db와 연동하여 작업을 한다(커넥션풀에서 제공하는 메서드를 호출하여 연동). 이렇게 미리 데이터베이스와 연결시킨 상태를 유지하는 기술을 *커넥션풀*(객체)이라고 부른다.
웹 앱 실행시 톰캣이 만들어 놓은 connectionPool 객체에 접근할때는 JNDI(Java Naming and Directory Interface)를 이용한다.


## 서블릿 확장 API 사용하기

### 포워드
하나의 서블릿에서 다른 서블릿이나 jsp와 연동하는 방법 ➡️ 서블릿에서 다른 서블릿이나 jsp로 요청을 전달
* 요청에 대한 추가 작업을 다른 서블릿에게 수행하게 함
* 요청에 포함된 정보를 다른 서블릿이나 jsp와 공유할 수 있음
* 요청에 정보를 포함시켜 다른 서블릿에 전달 가능
* 모델2 개발 시 서블릿에서 jsp로 데이터를 전달하는데 사용됨


포워드 방법
1. redirect: 브라우저, sendRedirect(), 파라미터 전달도 가능 ex) 
```java
response.sendRedirect("second?name=lee");
String name = request.getParameter("name");
```
2. refresh: 브라우저, response.addHeader("Refresh","1;url=second");
3. location: js, location.href='요청할 servlet or jsp'
4. dispatch: 서블릿이 직접 다른 서블릿에게 요청->클라이언트 측에서는 포워드가 진행되었는지 알 수 없음, RequestDispatcher dis = request.getRequestDispatcher("포워드할 servlet or jsp"); dis.forward(request,response);


### 바인딩
서블릿에서 다른 서블릿 또는 jsp로 대량의 데이터를 공유하거나 전달
HttpServletRequest, HttpSession, ServletContext 객체에서 사용됨

```java
setAttribute(String name, Object obj) //자원을 각 객체에 바인딩
getAttribute(String name) //각 객체에 바인딩된 자원을 name으로 가져온다
removeAttribute(String name) //각 객체에 바인딩된 자원을 name으로 제거
```

1. HttpServletRequest를 이용한 redirect 포워딩 시 바인딩

```java
@WebServlet("/first")
request.setAttribute("address", "서울시 성북구");
response.sendRedirect("second");

@WebServlet("/second")
String address = (String)request.getAttribute("address");
```

결과는 null이 나온다 why❓ redirect 방식으로는 서블릿에서 바인딩한 데이터를 다른 서블릿으로 전송할 수 없다. 
GET방식으로 전송할 수도 있지만 대량의 정보를 보내기에는 문제가 있고 보안에 취약하다.

2. HttpServletRequest를 이용한 dispatch 포워딩 시 바인딩

```java
@WebServlet("/first")
request.setAttribute("address", "서울시 성북구");
RequestDispatcher dispatch = request.getRequestDispatcher("second");
dispatch.forward(request, response);

@WebServlet("/second")
String address = (String)request.getAttribute("address");
```

### ServletContext, ServletConfig

