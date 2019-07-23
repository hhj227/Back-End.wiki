**jsp: Java Server Page**

<%@: 지시자
ex) <%@ page: page 지시문

모든 jsp는 servlet으로 바뀌어서 동작하여(tomcat이 Java 파일로 바꿔줌), servlet의 라이프사이클과 똑같은 방식으로 실행된다.

<% java code %> => scriptlet

<%=: 표현식: out.println();

서버가 html 형태로 서버사이드 렌더링 작업

서블릿의 경우 클래스와 메서드로 구성해야 하는 수고가 있지만
간단한 연산인 경우 위 예제와 같이 한 구문만을 삽입할 수 있는 jsp가 좀 더 효율적일 것 같습니다



WAS는 웹 브라우저로부터 JSP에 대한 요청을 받게 되면, JSP코드를 서블릿 소스코드로 변환한 후 컴파일 하여 실행되게 됩니다.

JSP의 실행순서
1. 브라우저가 웹서버에 JSP에 대한 요청 정보를 전달한다.
2. 브라우저가 요청한 JSP가 최초로 요청했을 경우만 JSP로 작성된 코드가 서블릿으로 코드로 변환한다. (java 파일 생성)
3. 서블릿 코드를 컴파일해서 실행가능한 bytecode로 변환한다. (class 파일 생성)
4. 서블릿 클래스를 로딩하고 인스턴스를 생성한다.
5. 서블릿이 실행되어 요청을 처리하고 응답 정보를 생성한다.

_jspService() 메소드 안에 jsp 파일의 내용이 변환되어 들어간다. init(), destroy() 메소드도 있음

<%!: Service 메소드 바깥에 만들어진다.

#### JSP 라이프사이클
1. Translation of JSP to Servlet code.
2. Compilation of Servlet to bytecode.
3. Loading Servlet class.
4. Creating servlet instance.
5. Initialization by calling jspInit() method
6. Request Processing by calling _jspService() method
7. Destroying by calling jspDestroy() method

#### 스크립트 요소
- 선언문 <%! %> JSP 페이지 내에서 필요한 멤버변수나 메소드가 필요할 때 선언해 사용하는 요소
- 스크립트릿 <% %> 주로 프로그래밍의 로직을 기술할 때 사용
- 표현식 <%= %> JSP 페이지에서 웹 브라우저에 출력할 부분을 표현 (즉, 화면에 출력하기 위한 것)
- 주석 <%-- JSP 주석입니다. --%> HTML, Java, JSP 주석 모두 사용 가능, 다만 응답 결과가 어떤 언어로 나올 것인지 염두해두어야 함

```jsp
<%
for(int i = 1; i <= 5; i++){
%>
<H<%=i %>> 아름다운 한글 </H<%=i %>>
<%
}
%>
```

내장객체: 개발자가 선언하지 않아도, 사용할 수 있는 미리 선언된 변수
ex) request, response, out, config, session etc

#### JSP 내장 객체란?
* JSP를 실행하면 서블릿 소스가 생성되고 실행된다.
* JSP에 입력한 대부분의 코드는 생성되는 서블릿 소스의 _jspService() 메소드 안에 삽입되는 코드로 생성된다.
* _jspService()에 삽입된 코드의 윗부분에 미리 선언된 객체들이 있는데, 해당 객체들은 jsp에서도 사용 가능하다.
* response, request, application, session, out과 같은 변수를 내장객체라고 한다.

Quiz) 내장객체를 JSP 선언문에서 사용할 수 있을까요? 사용할 수 없다면 왜 그럴까요?
ANS) 변수를 JSP선언문에서 선언하면 써블릿에서는 service메소드 밖에 선언하는 것입니다. 하지만 내장객체는 써블릿의 service메소드 안에 선언되어 있기 때문에 사용할 수 없습니다.
선언문(<%! %>) 이외의 표현식(<% %>, <%= %>, <%@ %>)은 JSP가 서블릿으로 바뀌어질 때
public void _jspService 메서드 안에 코드가 작성됩니다.
_jspService 메서드에는 기본적으로 출력(out), 세션(out), 요청(request), 응답(response)등을 담당하는 객체들이 내장되어 있는데 내장된 객체는 해당 메소드 '안'에서 사용 할 수 있습니다. 이러한 변수를 지역변수라고하며
지역변수는 해당 메서드 '안'에서 사용되고 '밖'에서는 사용할 수 없습니다.