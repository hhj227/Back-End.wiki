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

ServletContext 클래스는 톰캣 컨테이너 실행 시 각 컨텍스트마다 한 개의 ServletContext 객체를 생성한다. ServletContext 객체는 웹 앱이 실행되면서 앱 전체의 공통 자원이나 정보를 미리 바인딩해서 서블릿들이 공유하여 사용한다.


ServletContext 기능
* 서블릿에서 파일 접근 기능
* 자원 바인딩 기능
* 로그 파일 기능
* 컨텍스트에서 제공하는 설정 정보 제공 기능


ServletContext는 컨텍스트당 생성되는 반면에 ServletConfig는 각 서블릿에 대해 생성된다.


ServletContext에 바인딩 된 데이터는 모든 서블릿들(사용자)이 접근할 수 있다. 웹 앱에서 모든 사용자가 공통으로 사용하는 데이터는 ServletContext에 바인딩해 놓고 사용하면 편리하다.


메뉴 같은 경우에는 대부분의 웹 앱에서 공통으로 사용하는 기능이므로 web.xml에 설정해놓고 프로그램 시작 시 초기화할때 가져와서 사용하면 편리하다. 


#### ServletConfig 기능
* ServletContext 객체를 얻는 기능
* 서블릿에 대한 초기화 작업 기능
* 공유 불가능


web.xml을 이용해 매개변수를 설정할 수도 있지만 요즘은 잘 사용하지 않는 방법이다. <init-param>


### Load-on-startup
최초 요청 시 실행 시간이 길어지는 것을 보완. 우선순위를 부여한다.
```java
@WebServlet(name = "loadConfig", urlPatterns = { "/loadConfig" }, loadOnStartup=1)
```
브라우저에서 /loadConfig로 요청하면 web.xml이 아니라 ServletContext 객체에서 메뉴 항목을 가져온 후 출력하기 때문에 파일에서 읽어 들여와 출력하는 것보다 빨리 출력할 수 있다.


web.xml에 설정하는 방법도 있다.
```xml
<servlet>
		<servlet-name>loadConfig</servlet-name>
		<servlet-class>sec06.ex02.LoadAppConfig</servlet-class>
		<load-on-startup>1</load-on-startup>
	</servlet>
```


✍🏼_context 없이 getInitParameter 하면 ServletConfig에서 파라미터 가져오고, context.getInitParameter하면 web.xml에서 정보를 불러온다_


✍🏼_xml에서는 띄어쓰기를 많이 하더라도 띄어쓰기 하나로 인식한다_



## 쿠키와 세션

### 세션 트래킹
쇼핑몰을 이용하는 일반 사용자들은 로그인 상태를 각각의 웹페이지들이 자동적으로 알고 있을 것이라 생각한다. 하지만 실제 HTTP 프로토콜 방식으로 통신하는 웹 페이지들은 서로 어떤 정보도 공유하지 않는 stateless 방식으로 통신한다.
---
사용자 입장에서 웹 페이지 사이의 상태나 정보를 공유하려면 *세션 트래킹*이라는 웹 페이지 연결 기능을 구현해야 한다.
---
웹 페이지 연동 방법
* <hidden> tag
* URL Rewriting: GET
* cookie: client PC
* session: server memory


request의 GET 방식을 사용하는 것은 아주 간단한 정보만을 넘길때만 사용하자


### 쿠키

쿠키 특징
* 정보가 클라이언트에 저장
* 용량 4kb
* 보안 취약
* 도메인당 쿠키 생성


Persistence 쿠키|Session 쿠키
---|---
파일|브라우저 메모리
로그인 유무/팝업창 제한|사이트 접속시 세션 인증 정보 유지
인자값 양수, setMaxAge()|인자값 음수


### 세션

* 보안이 요구되는 정보는 대부분 세션을 이용한다.
* 사용자당 1개 생성
* 유효시간 가짐(톰캣 기본 시간은 30분)
* 서버에 최초 접속하면 서버의 서블릿은 세션 객체를 생성한 후 세션 객체에 대한 세션 id를 브라우저에 전송
* 쿠키 이름: jsessionId
* HttpSession 객체는 HttpServletRequest의 getSession() 메서드를 호출해서 생성한다. 파라미터 타입은 boolean이고 기본값은 true
* 브라우저 시크릿모드에서는 세션이 매번 새로 만들어진다. invalidate()메서드를 이용하면 세션을 언제든지 삭제할 수 있다
* 은행사이트에서 주로 세션 유효 시간을 재설정한다
```java
session.setMaxInactiveInterval(5) //세션 유효시간을 5초로 설정
```


톰캣이 조료된 후에도 세션이 메모리에서 삭제되지 않는 경우가 있으므로 톰캣 설정 파일인 context.xml을 열어 <Manager pathname="" /> 태그의 주석을 해제해야 한다.


브라우저에서 쿠키 기능을 사용할 수 없게 설정했다면 쿠키, 세션 기능을 사용할 수 없다. 이럴때 encodeURL() 메서드를 이용해 직접 서버에서 브라우저로 응답을 먼저 보낸 뒤 URL Rewriting 방법을 이용해 jsessionId를 서버로 전송하여 세션 기능을 사용한다.


☠️_jsessionid에서 에러가 나는데 왜 때문인지 모르겠다_


## 서블릿의 필터와 리스너 기능

*서블릿 속성: 서블릿 API 클래스(ServletContext, HttpSession, HttpServletRequest)에 저장되는 객체(정보)*


서블릿 스코프: 서블릿 API에 바인딩된 속성에 대한 접근 범위
* ServletContext: application scope
* HttpSession: Session scope
* HttpServletRequest: request scope


스코프 기능
* 로그인 상태 유지 기능
* 장바구니 기능
* MVC의 Model과 View의 데이터 전달 기능

/set으로 바인딩하고 /get으로 요청하는 경우 request 객체가 다르므로 request 객체는 null 출력, 다른 브라우저에서 요청하면 세션 객체 null


### URL 패턴

* ex1) /first/test
* ex2) /first/*
* ex3) *.do

mapping
* /first/test ➡️ ex1
* /first/base ➡️ ex2
* /first ➡️ ex2
* /first/base.do ➡️ ex2
* /base.do ➡️ ex3
* /second/base.do ➡️ ex3


### Filter API
필터: 브라우저에서 서블릿에 요청하거나 응답할때 미리 요청이나 응답에 관련해 여러가지 작업을 처리하는 기능
---
요청 필터
* 사용자 인증 및 권한 검사
* 요청 시 요청 관련 로그 작업
* 인코딩 기능
---
응답 필터
* 응답 결과에 대한 암호화 작업
* 서비스 시간 측정
---
메서드
* destroy()
* doFilter()
* init()


doFilter() 메서드를 기준으로 위쪽에 위치한 코드는 요청 필터, 아래에 위치한 코드는 응답 필터 기능을 수행


### Listener API

HttpSessionBindingListener를 이용해 로그인 접속자 수 표시



☠️_안된다. context 쪽에서 nullpointerexception 났다. 근데 해결하기 귀찮다. 일단 넘어감_


## JSP
등장배경: 서블릿이 처리하는 기능 중 비지니스 로직 기능과 화면 기능을 분리하기 위해. 유지보수를 위해. 자바가 어려운 디자이너를 위해. <br> ➡️HTML, CSS, JS를 기반으로 JSP 요소들을 사용해 화면 구현


### JSP 작업 과정
브라우저는 JSP 요소를 인식하지 못한다.
1. 변환: JSP -> java
2. 컴파일: Java -> class
3. 실행: class 실행 후 결과를 브라우저로 전송해 출력(전송되는 결과: HTML+CSS+JS)

### JSP 페이지 구성 요소
* 디렉티브 태그: 페이지, 인클루드, 태그라이브
* 스크립트 요소
* 표현 언어
* 내장 객체
* 액션 태그
* 커스텀 태그

## 11. JSP 스크립트 요소 기능

JSP 스크립트 요소: JSP페이지에서 여러가지 동적인 처리를 제공하는 기능으로, <% %> 기호 안에 자바 코드로 구현한다. <% %> 기호를 스크립트릿(scriptlet)이라고 부른다.
---
종류
* 선언문: 변수나 메서드 선언
* 스크립트릿: 자바코드 작성
* 표현식: 변수의 값 출력


### 11.1 선언문
선언문 안의 멤버는 서블릿 변환 시 서블릿 클래스의 멤버로 변환된다.
```jsp
<%! 멤버 변수 or 멤버 메서드 %>
```

```jsp
<%!
   String name = "duke";
   public String getName(){ return name;}
%>
...

<%=name %>
```

### 11.2 스크립트릿
JSP 페이지에서는 거의 사용되지 않지만 동적인 기능 구현을 위해 사용된다.
```jsp
<% java code %>
```

```jsp
<% String age = request.getParameter("age"); %>

...

<%=age %>

//http://localhost:8080/hello.jsp?age=22 ➡️ 22를 화면에 출력
```

### 11.3 표현식
변수나 메서드의 결괏값 등을 브라우저에 출력하는 용도로 사용

```jsp
<%=값 or 자바 변수 or 자바 식%>
```

⚠️_<%= %> 자바 변수나 자바 식에는 세미콜론이 있으면 안됨!!!_


### 11.4 주석문
```jsp
<%-- 내용 --%>
```

✍🏼_JSP 프리컴파일 기능: 톰캣은 시작 시 미리 서블릿을 메모리에 로드해서 사용. JSP도 최초 요청 시 변환 과정을 거치기 때문에 실행이 늦어진다. 따라서 미리 컴파일할 수 있는 기능이 있다._


### 11.5 내장 객체(내장 변수)
JSP가 서블릿으로 변환될 때 컨테이너가 자동으로 생성시키는 서블릿 멤버 변수. 서블릿으로 구현 시 자주 사용했던 객체를 개발자가 일일이 만드는 것이 아니라 서블릿으로 변환 시 컨테이너가 자동으로 생성하여 사용하게끔 제공하는 것

내장 객체|서블릿|scope
---|---|---
page|this|한번의 요청에 대해 하나의 JSP 페이지 공유
request|HttpServletRequest|한번의 요청에 대해 같은 요청을 공유하는 JSP 페이지를 공유
session|HttpSession|같은 브라우저에서 공유
application|ServletContext|같은 애플리케이션에서 공유


☠️_왜 session.setAttribute()가 먹히지 않을까_

### 에러 코드에 따른 예외 페이지 지정
web.xml
```xml
<error-page>
     <error-code>에러코드</error-code>
     <location>오류 페이지 위치</location>
  </error-page>
```

### welcome 파일 지정
```xml
<welcome-file-list>
  <welcome-file>경로</welcome-file>
</welcome-file-list>
```

✍🏼_개발을 마치고 실제 서비스를 제공할때는 웹 사이트에 대한 도메인 이름을 구한 후 웹 호스팅 업체에서 제공하는 방법으로 브라우저에서 도메인 이름으로 요청해야 한다. 그리고 다시 컨텍스트 이름으로 재요청하도록 설정한다._


## 13. 자바 코드를 없애는 액션 태그

### 13.1 인클루드 액션 태그
항목|인클루드 액션 태그|인클루드 디렉티브 태그
---|---|---
기능|JSP 레이아웃 모듈화|JSP 레이아웃 모듈화
처리 시간|요청 시간에 처리|JSP를 자바 코드로 변환 시 처리
데이터 처리 방법|param 액션 태그를 이용해 동적 처리 기능|정적 처리만 가능
포함된 JSP 자바 파일 변환 여부|포함되는 JSP가 각각 자바 파일로 생성|포함되는 JSP가 포함하는 JSP에 합쳐진 후 한 개의 자바 파일로 생성

```jsp
<jsp:include page="jsp페이지" flush="true or false">
...
</jsp:include>
```


실행 과정
1. 브라우저 요청 시 JSP 파일을 컴파일
2. 컴파일 시 <jsp:include>가 지시하는 JSP를 요청
3. 요청된 JSP를 컴파일
4. 컴파일된 JSP가 응답을 보낸다
5. JSP는 브라우저에서 요청한 응답 결과를 출력한다.


### 13.2 포워드 액션 태그

RequestDispatcher를 대체할 수 있음

```jsp
<jsp:forward page="포워딩할 jsp 페이지">
...
</jsp:forward>
```

### useBean, setProperty, getProperty

*자바 빈*: 웹 프로그램, 즉 Java EE 프로그래밍 시 여러 객체를 거치면서 만들어지는 데이터를 저장하거나 전달하는데 사용. DTO(Data Transfer Object), VO(Value Object) 클래스와 같은 개념

✍🏼_JSP에서는 에러가 나는데 그래도 사이트가 동작한다. 뭘까_


---

*유즈 빈*: 자바 빈 사용하면 화면 복잡해지는거 보완하기 위해서 나옴. 자바 안써도 됨

```jsp
<jsp:useBean id="빈 이름" class="패키지 이름을 포함한 자바 빈 클래스 [scope="접근범위"]/>
//scope 기본 값은 page
```

---

*setProperty/getProperty 액션 태그*


유즈빈에서 여전히 빈 속성에 값 설정할때 setter 사용하는거 보완


전송된 매개변수 이름과 빈 속성을 비교한 후 동일한 빈에 값을 자동으로 설정한다.
```jsp
<jsp:setProperty name="m" property="*" />

<td> <jsp:getProperty name="m"  property="id"  /> </td>
          <td> <jsp:getProperty name="m"  property="pwd"  />  </td>
          <td> <jsp:getProperty name="m"  property="name"     /> </td>
          <td> <jsp:getProperty name="m"  property="email"  /> </td>
```


## 14. 표현 언어와 JSTL


표현 언어(EL, Expression Language): 자바 코드가 들어가는 표현식을 좀 더 편리하게 사용하기 위해 도입된 데이터 출력 기능


✍🏼_JSP 페이지에서 표현 언어 사용하려면 페이지 디렉티브 태그의 속성인 isELIgnored를 false로 설정해야 한다_


```
${표현식 or 값}
```


ne, gt, lt, ge, empty, 


포워드
```jsp
<jsp:forward page="member.jsp">
```
requestScope를 이용하면 request 객체에 바인딩된 데이터에 접근할 수 있다. session, application 객체도 마찬가지


```
${빈이름.속성이름}

${Collection객체이름[index].속성이름 }

${HashMap객체이름.name}

${부모빈이름.자식속성이름.속성이름} //has-a 관계 빈
```


### 표현 언어로 바인딩 속성 출력하기

request, session, application, MemberBean 내장 객체에 회원 정보 바인딩
```jsp
request.setCharacterEncoding("utf-8");
  request.setAttribute("id","hong");
  request.setAttribute("pwd", "1234");
  session.setAttribute("name", "홍길동");
  application.setAttribute("email", "hong@test.com");

```


스코프 우선순위<br>
page>request>session>application


### 커스텀 태그

* JSTL(JSP Standard Tag Library)
* 개발자 커스텀 태그: JSTL 이외에 개발자가 필요에 의해 만든 태그로, 스트러츠나 스프링 프레임워크에서 미리 만들어서 제공

[jstl download](http://tomcat.apache.org/download-taglibs.cgi)


아래 코드 추가해줘야 함
```jsp
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
```


### Core 태그 라이브러리

```jsp
//변수 지정
<c:set>

//example
<c:set  var="id"  value="hong"  scope="page" />

<c:set var="contextPath" value="${pageContext.request.contextPath}" />




<c:remove>

//c:set으로 선언한 변수 지우기
<c:remove var="변수이름" [scope="scope 속성 중 하나"] />



<c:if>

//test는 표현 언어를 이용해 수행할 조건식 위치를 표현
<c:if test="${조건식}" var="변수이름" [scope="scope 속성 중 하나"] /> 

//example
<c:if test="${(id=='hong') && (name=='홍길동')}">
  <h1>아이디는 ${id}이고, 이름은 ${name }입니다.</h1>
</c:if>



<c:choose>

//switch문 기능
<c:choose>
<c:when test="조건식1" >본문내용1</c:when>
<c:when test="조건식2" >본문내용2</c:when>
...
<c:otherwise>본문내용n</c:otherwise>
</c:if>



<c:forEach>

<c:forEach var="변수이름" items="반복할개체이름" begin="시작값" end="마지막값" step="증가값" varStatus="반복상태변수이름">
...
</c:forEach>

<c:forEach var="member" items="${membersList}" >	
   <tr align="center">
      <td>${member.id}</td>
      <td>${member.pwd}</td>
      <td>${member.name}</td>
      <td>${member.email}</td>
   </tr>
 </c:forEach>



<c:url>

<c:url var="변수이름" value="URL경로" [scope="scope 속성 중 하나"] >
[ <c:param name="매개변수이름" value="전달값" /> ]
</c:url>



<c:redirect>

<c:redirect url="redirect할 URL">
[ <c:param name="매개변수이름" value="전달값" /> ]
...
</c:redirect>



<c:out>

//화면에 지정한 값을 출력해주는 태그. 표현 언어와 기능은 거의 동일하지만 기본값 설정 기능 등을 제공하므로 더 편리하게 사용 가능
//escapeXml=true: 그대로 출력, false: 특수문자로 변환되어 출력
<c:out value="출력값" default="기본값" [escapeXml="boolean값"] >


```


jsp 다국어 태그 라이브러리: <fmt: ~~~ >



한글을 아스키 코드로: properties editor



## 15. JSP 오픈소스 기능


[파일 업로드 라이브러리 설치](http://commons.apache.org/proper/commons-fileupload/)
[파일 업로드 라이브러리 설치2](http://commons.apache.org/proper/commons-io/download_io.cgi)



☠️_업로드는 됐는데 다운로드가 안된다. 왜인지는 모르겠지만 귀찮으니까 패스_

## 16. HTML5와 제이쿼리

HTML5: 동영상, 오디오, 지리 위치 정보 등을 지원, 플러그인 설치 없이 화려한 그래픽 효과 구현 가능, 운영체제와 상관없이 스마트폰, 태블릿 같은 모바일 환경에서도 기능 구현 가능
---
새로 추가된 기능
```
header, hgroup, nav, section, article, aside, footer
```

### 제이쿼리

제이쿼리란?<br>
화면의 동적 기능을 자바스크립트보다 좀 더 쉽고 편리하게 개발할 수 있게 해주는 자바스크립트 기반 라이브러리


제이쿼리 쓸 수 있게 하기
```html
<script src="http://code.jquery.com/jqeury-latest.min.js"></script>
```

jquery는 HTML 객체(DOM)를 탐색하는 방법으로 CSS 선택자를 이용한다. script tag 안에서 쓰인다.


```html
$(document).ready(function(){				
  alert($("#unique2").html());	
});

function addHtml(){
	 $("#article").html('안녕하세요'+'<br>');

function addImage(){
	 $(".class1").html("<img src='../image/duke.png'>");
	 
 }

function addImage(){
	 $("div").html("<img src='../image/duke.png'>");
	 
 }

function fn_process(){
   var value=$("#t_input").val();
   $("#t_output").val(value);
 }
```

### Ajax

클라이언트 측에서의 작업과는 상관없이 비동기적으로 서버와 작업을 수행할때 Ajax 기능을 사용한다. 
페이지 이동 없이 데이터 처리가 가능하고, 서버의 처리를 기다리지 않고 비동기 요청이 가능하다.


Ajax = Asynchronous Javascript + XML


```html
$.ajax({
type: "post or get",
async: "true or false",
url: "request할 url",
data: {전송할 데이터},
dataType: "서버에서 전송받을 데이터형식",
success: {
//정상 요청, 응답 시 처리
},
error: function(xhr, status, error){
//오류 발생 시 처리
},
complete:function(data, testStatus){
//작업 완료 후 처리
}
});
```

### 제이쿼리에서 JSON 사용하기

XML로 연동할 경우 내부적으로 여러 단계의 처리 과정을 거치게 되므로 자원이 열악한 모바일 환경은 속도 면에서 불리하다. 따라서 모바일에서는 대부분 형식이 단순한 JSON으로 데이터를 주고 받는다.
---
JSON(Javascript Object Notation): name/value 쌍으로 이루어진 데이터 객체를 전달하기 위해 인간이 읽을 수 있는 텍스트를 사용하는 개방형 표준 데이터 형식. 비동기 브라우저/서버 통신을 위해 XML을 대체하는 데이터 전송 형식 중 하나


```js
JSON.parse(제이슨 객체 스트링)
```


☠️_JSON 출력이 되지 않는다. 왤까. 일단 건너뛰자_


## 17. 모델2

웹 애플리케이션 모델

---
모델1:화면 기능 로직 처리 🔁 DAO 클래스


모델2: 클라이언트 요청 처리, 응답 처리, 비지니스, 로직 처리 분리 구현

---

### MVC 디자인 패턴

Model(DAO, VO)-View(JSP)-Controller(Servlet)


컨트롤러가 브라우저로부터 어떤 요청을 받았는지 알아내고, 그 요청에 대해 해당하는 모델 선택하여 작업 요청


➡️ 커맨드 패턴: 브라우저가 URL 패턴을 이용해 컨트롤러에게 수행 작업을 요청하는 방법
```
member/listMembers.do
```

```sql
CREATE TABLE t_Board(
articleNO int primary key,
parentNO int default 0,
title varchar(500) not null,
content varchar(4000),
imageFileName varchar(30),
writedate datetime default now() not null,
id varchar(10),
CONSTRAINT FK_ID FOREIGN KEY(id) REFERENCES t_member(id)
);

insert into t_board(articleNO, parentNO, title, content, imageFileName, writedate, id) values(1,0,'테스트글입니다.','테스트글입니다', null, now(), 'hong');

commit; //insert 후에 반드시 커밋
```

구조

view(jsp)-controller(boardcontroller)-model(boardservice,boardDAO)
---
articleVO


서비스 클래스를 거쳐서 DAO 클래스 기능 수행
➡️ WHY? DAO는 데이터베이스에 접근하는 기능을 수행하고 Service는 실제 프로그램을 업무에 적용하는 사용자 입장에서 업무 단위(단위기능, 하나의 논리적인 기능), 즉 트랜잭션으로 작업 수행


Service 클래스의 각 메서드는 DAO의 여러 sql문을 묶어서 하나의 단위 기능 수행

[맥에서 oracle 사용하기](https://stophyun.tistory.com/190)


oracle level을 mysql에서 사용할 수 없나 알아본다.






---
 😅 집중 안돼서 MVC 일단 건너뜀
---


## 18. 스프링 프레임워크

프레임워크: '어떤 것을 구성하는 구조 또는 뼈대'<br>
'기능을 미리 클래스나 인터페이스 등으로 만들어 제공하는 반제


프레임워크를 사용하는 이유: 일정한 기준에 따라 개발이 이루어지므로 개발 생산성과 품질이 보장된 애플리케이션을 개발할 수 있음


스프링
* 자바 웹 애플리케이션 개발을 위한 오픈 소스 프레임워크
* 경량 프레임워크
* 경량 컨테이너
* 빈(클래스 객체)을 개발자가 아닌 스프링이 권한을 가지고 직접 관리
* 제어 역행(IoC, Inversion of Control): 앱 간의 느슨한 결합을 제어, 서블릿이나 빈 등을 개발자가 코드에서 생성하지 않고 프레임워크가 직접 수행
* 의존성 주입(DI, Dependency Injection): 클래스 객체를 개발자가 코드에서 생성하지 않고 프레임워크가 생성하여 사용
* 관점 지향(AOP, Aspect-Oriented Programming): 자원 관리, 핵심 기능 외 부수 기능들을 분리 구현하여 모듈성 증가


톰캣: 서블릿 컨테이너


## 19. 스프링 의존성 주입과 제어 역전 기능

클래스 대체 기능: 의존성 주입(DI), 제어 역행(IoC)

### 19.1 의존성 주입

컨테이너가 클래스 연관관계 직접 규정<br>
➡️ 직접적인 연관관계가 발생하지 않으므로 각 클래스들의 변경이 자유로워진다. (약한 결합)


관련 없는 기능들은 약하게 결합해야 좋은 프로그램


클래스들이 연관 관계를 갖지 않게 구현




## 32. 스프링 부트


[Maven vs Gradle](https://bkim.tistory.com/13)

```
brew install gradle
```