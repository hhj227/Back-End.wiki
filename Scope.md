_Why use it? 변수를 어떤 범위 내에서 사용하기 위해_

* Application scope: 웹 어플리케이션이 시작되고 종료될 때까지 변수가 유지되는 경우 사용
* Session scope: 웹 브라우저 별로 변수가 관리되는 경우 사용
* Request scope: http요청을 WAS가 받아서 웹 브라우저에게 응답할 때까지 변수가 유지되는 경우 사용
* Page scope: 페이지 내에서 지역변수처럼 사용

#### Page Scope
* PageContext 추상 클래스를 사용한다.
* JSP 페이지에서 pageContext라는 내장 객체로 사용 가능 하다.
* forward가 될 경우 해당 Page scope에 지정된 변수는 사용할 수 없다.
* 사용방법은 Application scope나 Session scope, request scope와 같다.
* 마치 지역변수처럼 사용된다는 것이 다른 Scope들과 다릅니다.
* jsp에서 pageScope에 값을 저장한 후 해당 값을 EL표기법 등에서 사용할 때 사용됩니다.
* 지역 변수처럼 해당 jsp나 서블릿이 실행되는 동안에만 정보를 유지하고자 할 때 사용됩니다.
 
QUIZ> page scope와 지역변수가 유사하다. 어떤 부분이?
ANSWER> 페이지 스코프는 해당 페이지내에서만 유효합니다. 지역변수 또한 블록으로 설정된 구역 안에서만 유효합니다.

#### Request Scope
웹 브라우저로부터 WAS가 요청을 받은 후, 포워드 되는 동안 유지하고 싶은 정보가 있을 경우 request scope를 사용
* http 요청을 WAS가 받아서 웹 브라우저에게 응답할 때까지 변수값을 유지하고자 할 경우 사용한다.
* HttpServletRequest 객체를 사용한다.
* JSP에서는 request 내장 변수를 사용한다.
* 서블릿에서는 HttpServletRequest 객체를 사용한다.
* 값을 저장할 때는 request 객체의 setAttribute()메소드를 사용한다.
* 값을 읽어 들일 때는 request 객체의 getAttribute()메소드를 사용한다.
* forward 시 값을 유지하고자 사용한다.
* 앞에서 forward에 대하여 배울 때 forward 하기 전에 request 객체의 setAttribute() 메소드로 값을 설정한 후, 서블릿이나 jsp에게 결과를 전달하여 값을 출력하도록 하였는데 이렇게 포워드 되는 동안 값이 유지되는 것이 Request scope를 이용했다고 합니다.

QUIZ>리다이렉트 될 경우에도 request scope를 이용하면 정보를 유지할 수 있을까요? 만약 정보를 유지할 수 없다면 이유가 무엇일까요?
ANSWER>redirect는 클라이언트에게 어떤 url로 이동해달라는 새로운 요청을 보내는 거니까 새로운 request scope가 생길 것 같아요, 그럼 정보가 유지되지 않을 거라고 생각합니다. 

#### Session Scope
접속한 웹 브라우저별로 정보를 관리 하고 싶을 때 세션 scope를 사용합니다.
* 웹 브라우저별로 변수를 관리하고자 할 경우 사용한다.
* 웹 브라우저간의 탭 간에는 세션정보가 공유되기 때문에, 각각의 탭에서는 같은 세션정보를 사용할 수 있다.
* HttpSession 인터페이스를 구현한 객체를 사용한다.
* JSP에서는 session 내장 변수를 사용한다.
* 서블릿에서는 HttpServletRequest의 getSession()메소드를 이용하여 session 객체를 얻는다.
* 값을 저장할 때는 session 객체의 setAttribute()메소드를 사용한다.
* 값을 읽어 들일 때는 session 객체의 getAttribute()메소드를 사용한다.
* 장바구니처럼 사용자별로 유지가 되어야 할 정보가 있을 때 사용한다.

QUIZ>session scope는 어떤 경우에 이용하는 것이 좋을까요?
ANSWER>Session scope는 단번에 끊기는 정보를 넣는 것보다 다음에 시간이 지나서도 계속 쓸 수 있게끔 필요한 정보들을 사용하면 좋을 것같습니다. 로그인 세션도 그렇다고 봅니다.
쿠키의 경우에는 사용자에게 저장하여 다음 페이지에 전달해야 할 값을 갖고 있는다고 보면 이것은 Request Scope와의 비교라고 봅니다. Session단에서는 쿠키와의 비교는 알맞지 않은것 같습니다. 

#### Application Scope
하나의 웹 어플리케이션에서 공유하고 싶은 변수가 있을 때 application scope를 사용합니다.
* 웹 어플리케이션이 시작되고 종료될 때까지 변수를 사용할 수 있다.
* ServletContext 인터페이스를 구현한 객체를 사용한다.
* jsp에서는 application 내장 객체를 이용한다.
* 서블릿의 경우는 getServletContext()메소드를 이용하여 application객체를 이용한다.
* 웹 어플리케이션 하나당 하나의 application객체가 사용된다.
* 값을 저장할 때는 application객체의 setAttribute()메소드를 사용한다.
* 값을 읽어 들일 때는 application객체의 getAttribute()메소드를 사용한다.
* 모든 클라이언트가 공통으로 사용해야 할 값들이 있을 때 사용한다.

QUIZ>어플리케이션 스코프에 List객체를 저장했습니다. 이 List객체에 주기적으로 값이 저장은 되지만, 삭제는 되지 않고 있습니다. 이 경우 어떤 문제가 발생할 수 있을까요?
ANSWER>실습해본 서블릿에 백만개씩 list에 값을 추가하는 걸 넣고 계속 새로고침해봤는데
size가 3천 백만 넘어가는 시점에서 서버가 반응이 없어져버리네요!
웹 어플리케이션 자체가 죽는 결과를 가져오는 것 같습니다.
어플리 케이션의 스코프의 경우 모든 클라이언트들이 공통적으로 사용하는 스코프 이기 때문에  List에 삭제없이 주기적으로 값이 저장 되게 되면 클라이언트들이 공유하는 객체의 크기가 점점 커져서, 어플리케이션 자체의 속도가 느려지게 될것같습니다.
무거워 진다고도 표현하기도 합니다.