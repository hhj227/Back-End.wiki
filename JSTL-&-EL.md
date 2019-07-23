## 1. EL(Expression Language)
표현 언어란? 표현 언어(Expression Language)는 값을 표현하는 데 사용되는 스크립트 언어로서 JSP의 기본 문법을 보완하는 역할을 한다.
jsp에서 표현식을 이용해 값을 출력할 때 변수의 값이 null이면 화면에 null이 출력되었습니다.
이 경우 null인지를 check한 후 null이면 아무것도 없는 문자열을 출력해야 하는 등 불편한 과정을 거쳐야 합니다.
EL을 사용하면 좀 더 편리하게 변수를 JSP에서 사용할 수 있습니다.

#### 기능
* JSP의 스코프(scope)에 맞는 속성 사용
* 집합 객체에 대한 접근 방법 제공
* 수치 연산, 관계 연산, 논리 연산자 제공
* 자바 클래스 메소드 호출 기능 제공
* 표현언어만의 기본 객체 제공

#### 표현방법
${expr}

* 표현 언어의 데이터 타입
* 불리언 타입 - true와 false
* 정수타입 - 0~9로 이루어진 정수 값 음수의 경우 '-'가 붙음
* 실수타입 - 0~9로 이루어져 있으며, 소수점('.')을 사용할 수 있고, 3.24e3과 같이 지수형으로 표현 가능하다.
* 문자열 타입 - 따옴표( ' 또는" )로 둘러싼 문자열. 만약 작은 따옴표(')를 사용해서 표현할 경우 값에 포함된 작은 따옴표는 \' 와 같이 \ 기호와 함께 사용해야 한다.
* \ 기호 자체는 \\ 로 표시한다.
* 널 타입 - null

#### 객체 접근 규칙
${<표현1>.<표현2>}
* 표현 1이나 표현 2가 null이면 null을 반환한다.
* 표현1이 Map일 경우 표현2를 key로한 값을 반환한다.
* 표현1이 List나 배열이면 표현2가 정수일 경우 해당 정수 번째 index에 해당하는 값을 반환한다.
* 만약 정수가 아닐 경우에는 오류가 발생한다.
* 표현1이 객체일 경우는 표현2에 해당하는 getter메소드에 해당하는 메소드를 호출한 결과를 반환한다.

#### 표현 언어의 수치 연산자
* "+" : 덧셈
* "-" : 뺄셈
* "*" : 곱셈
* / 또는 div : 나눗셈
* % 또는 mod : 나머지
* 숫자가 아닌 객체와 수치 연산자를 사용할 경우 객체를 숫자 값으로 변환 후 연산자를 수행 : ${"10"+1} → ${10+1}
* 숫자로 변환할 수 없는 객체와 수치 연산자를 함께 사용하면 에러를 발생 : ${"열"+1} → 에러
* 수치 연산자에서 사용되는 객체가 null이면 0으로 처리 : ${null + 1} → ${0+1}
 
#### 비교 연산자
* == 또는 eq
* != 또는 ne
* < 또는 lt
* ">" 또는 gt
* "<=" 또는 le
* ">=" 또는 ge
* 문자열 비교: ${str == '값'} str.compareTo("값") == 0 과 동일
 
#### 논리 연산자
* && 또는 and
* || 또는 or
* ! 또는 not

#### empty 연산자
if 값 == null||""||0||빈 map||빈 collection|| return true
else return false

#### 비교 선택 연산자
<수식>?<값1>:<값2>

##### 연산자 우선순위
* [] .
* ()
* "-" (단일) not ! empty
* "* /" div % mod
* "+ -"
* "< > <= >=" lt gt le ge
* == != eq ne
* && and
* || or
* ? :
 
#### 표현 언어 비활성화 : JSP에 명시하기
<%@ page isELIgnored = "true" %>

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<%
    pageContext.setAttribute("p1", "page scope value");
    request.setAttribute("r1", "request scope value");
    session.setAttribute("s1", "session scope value");
    application.setAttribute("a1", "application scope value");
%>    
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>Insert title here</title>
</head>
<body>
pageContext.getAttribute("p1") : ${pageScope.p1 }<br>
request.getAttribute("r1") : ${requestScope.r1 }<br>
session.getAttribute("s1") : ${sessionScope.s1 }<br>
application.getAttribute("a1") : ${applicationScope.a1 }<br>
<br><br>
pageContext.getAttribute("p1") : ${p1 }<br>
request.getAttribute("r1") : ${r1 }<br>
session.getAttribute("s1") : ${s1 }<br>
application.getAttribute("a1") : ${a1 }<br>

</body>
</html>
```

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<%
    request.setAttribute("k", 10);
    request.setAttribute("m", true);
%>    
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>Insert title here</title>
</head>
<body>
k : ${k } <br>
k + 5 : ${ k + 5 } <br>
k - 5 : ${ k - 5 } <br>
k * 5 : ${ k * 5 } <br>
k / 5 : ${ k div 5 } <br>


k : ${k }<br>
m : ${m }<br>
k > 5 : ${ k > 5 } <br>
k < 5 : ${ k < 5 } <br>
k <= 10 : ${ k <= 10} <br>
k >= 10 : ${ k >= 10 } <br>
m : ${ m } <br>
!m : ${ !m } <br>

</body>
</html>
```

Q: EL문법을 사용하면서 ${k+5} 와 같은 문자열을 그대로 출력하는 방법은 없나요?
A: ${ "${ k + 5 }" } 와 같이 표기하면 됩니다!


## 2. JSTL(JSP Standard Tag Library)
**JSP 페이지에서 조건문 처리, 반복문 처리 등을 html tag형태로 작성할 수 있게 도와줍니다.**
java 코드를 없애고 태그 형태로 표현한다.
결과만을 출력하고자 할 때 java를 쓰는 것보다 좋은 선택이 될 수 있다.

코어 라이브러리 접두어: c, 옆에 uri까지 써줘야 한다.

#### 코어 태그: 변수 지원 태그 - set, remove

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %> 
<c:set var="value1" scope="request" value="kang"/>

<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>Insert title here</title>
</head>
<body>

성 : ${value1} <br>

<c:remove var="value1" scope="request"/>

성 : ${value1 }
</body>
</html>
```

#### 코어태그: 변수 지원 태그 - 프로퍼티, 맵의 처리
<c:set target="${some}" property="propertyName" value="anyValue"/>
#### 코어 태그: 흐름제어 태그
<c:if test="조건">
ex) <c:if test="${n == 0}">

<c:choose>
    <c:when test="${score >=90 }">
어쩌고저쩌고
 </c:when>
 <c:otherwise>
    F학점입니다.
    </c:otherwise>   
</c:choose>

#### 코어 태그: 흐름제어 태그 - forEach
```jsp
<c:forEach var="변수" items="아이템" [begin="시작 인덱스 번호"] [end="끝 인덱스 번호"]>
${변수}
</c:forEach>
```

```jsp
<c:forEach items="${list}" var="item">
${item } <br>
```

#### 코어 태그: 흐름제어태그 - import
```jsp
<c:import url="URL" var="캐릭터 인코딩" var="변수명" scope="범위">
   <c:param name="파라미터 이름" value="파라미터 값" />
</c:import>

_예시_
jstlValue.jsp
```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
Kang kyungmi
```

jstl05.jsp
```jsp
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %> 
<%@ page import="java.util.*" %>
<c:import url="http://localhost:8080/webapp/jstlValue.jsp" var="urlValue" scope="request"></c:import>
...
<body>
읽어들인 값 : ${urlValue}
</body>
```

#### 코어 태그: 흐름제어태그 - redirect
```
<c:redirect url="리다이렉트할 URL">
    <c:param name="파라미터 이름" value="파라미터 값" />
</c:redirect>
```

_예시_
```jsp
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %> 
<c:redirect url="jstlRedirectPage.jsp"></c:redirect>
```

#### 코어 태그: 기타태그 - out
jspWriter에 데이터를 출력한다
예를 들어 알림 창이 뜨게 하는 페이지를 그대로 화면에 찍는다. 태그도 $lt 같이 변환된 형태로 찍힌다.
```jsp
<c:out value="value" escapeXML="{true|false}" default="defaultValue" />
```

_예시_
```jsp
<c:set var="t" value="<script type='text/javascript'>alert(1);</script>" />
${t}
<c:out value="${t}" escapeXml="true" />
<c:out value="${t}" escapeXml="false" />
```

QUIZ> JSTL의 태그는 XML태그 문법을 사용합니다. 그래서 반드시 태그가 닫히거나 '/>'로 끝나야 합니다. JSP가 제공하는 문법 중 사용자 정의 태그라는 것을 통해 만들어졌기 때문입니다. 이번 시간엔 JSTL의 core태그에 대해서 살펴봤는데요. 그 외의 태그들에는 어떤 게 있는지 찾아보고, 왜 그러한 태그가 필요한지 생각해보세요.
ANSWER> 