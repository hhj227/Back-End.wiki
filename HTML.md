```html
Hypertext Markup Language (HTML) is the standard markup language for <strong>creating <u>web</u> pages</strong> and web applications.
```

```
p 태그를 통해서 단락의 경계를 분명히 하면서
CSS를 통해서 p 태그의 디자인을 자유롭게 변경할 수 있기 때문에
br 태그 보다 p 태그가 더 좋은 선택입니다.


<h3>로 감싸진 페이지를
더 먼저 보여줄 것입니다.
<h3>는 제목을 의미 하지만 
<strong><span style="font-size:22px">는 
시각적인 장식이기 때문입니다. 

 

 

오늘날 정보의 세계에서
검색엔진의 검색결과에서 노출되느냐는
실제로 존재하는냐,
존재하지 않는냐의 문제라고
할 수 있습니다.
100페이지 밖에 있는 검색결과를 누가 보겠어요.

 

 

의미에 맞는 태그로 웹페이지를 만든 지식인과
그렇지 않은 일반인은
10년 뒤에 인생이 달라져 있을 것입니다.

 

 

정보사회에서
HTML을 의미에 맞게 잘 사용하는 것은
비즈니스적인 측면에서 매우 중요합니다.

 

 

한편,
HTML이 중요한 또 하나의 이유가 있습니다.

 


웹의 핵심적인 철학은 접근성입니다.
웹은 모든 운영체제에서 동작하고,
웹페이지의 소스코드는 누구나 볼 수 있고,
웹은 저작권이 없는 순수한 공공재입니다.
웹의 이런 특징들이
웹을 다른 기술들과 구별되는
특별한 것으로 만든다고 생각합니다.


거기에 더해서
누구나 차별없이 정보에 접근할 수 있어야 한다는 철학을
접근성(accessibility)라고 합니다.

 


특히 웹이 중요하게 생각하는 접근성은
신체적인 장애가 있는 사람도
웹을 통해서 정보에 접근할 수 있어야 한다는 것입니다.

 

 

예를 들어서
시각장애가 있는 사람은
스크린리더(screen reader)와 같은 프로그램을 이용해서
정보를 청각화해서 접하게 됩니다.

 

 

그런데
웹페이지를 예쁘게 하기 위해서
HTML을 사용하지 않고
웹페이지 전체를 이미지로 만든다면
시각 장애가 있는 분들에게는
암흑과도 같은 상태가 됩니다.

 

 

자신도 모르는 사이에 누군가를 소외시키고 있는 것입니다.

 

 

반대로,
HTML을 의미론적으로 잘 사용한다면
자신도 모르는 사이에 누군가에게 정말 큰 도움을 주고 있는 것입니다.

 

 

이렇게
HTML은
비즈니스적인 측면에서도 중요하지만,
휴머니즘적인 측면에서도 중요한 기술입니다.
```


### 태그 속성
```html
<img src="https://s3-ap-northeast-2.amazonaws.com/opentutorials-user-file/module/3135/7648.png">
```
src는 속성


### 부모 자식 태그
```html
<parent>
    <child></child>
</parent>
```


### 문서 구조
```html
<!doctype html>
<html>
<head>
  <title>WEB1 - html</title>
  <meta charset="utf-8">
</head>
<body>
  <ol>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
  </ol>
  <h1>HTML</h1>
  <p>Hypertext Markup Language (HTML) is the standard markup language for <strong>creating <u>web</u> pages</strong> and web applications.Web browsers receive HTML documents from a web server or from local storage and render them into multimedia web pages. HTML describes the structure of a web page semantically and originally included cues for the appearance of the document.
  <img src="coding.jpg" width="100%">
  </p><p style="margin-top:45px;">HTML elements are the building blocks of HTML pages. With HTML constructs, images and other objects, such as interactive forms, may be embedded into the rendered page. It provides a means to create structured documents by denoting structural semantics for text such as headings, paragraphs, lists, links, quotes and other items. HTML elements are delineated by tags, written using angle brackets.
  </p>
</body>
</html>
```

### 링크
도시의 길, 인체의 혈관


이 태그가 없다면
전세계의 모든 웹페이지는
고립될 것이고,
정보혁명도 시작되지 않았을 것입니다.
이 태그가 무엇일까요?

```html
<a href="https://www.w3.org/TR/html5/" target="_blank" title="html5 specification">Hypertext Markup Language (HTML)</a>
```
target="_blank"는 새창에서 링크가 열리게 하는 것



### 원시웹
1990년 10월에
웹페이지를 편집하는 프로그램을 만듭니다.


1990년 11월에
세계 최초의 웹브라우저를 만듭니다.
이 웹브라우저의 이름이 바로
월드 와이드 웹(world wide web)이었습니다.
훗날 이 브라우저의 이름이 웹의 이름이 되죠.


1990년 12월 24일 크리스마스 이브에
마침내 웹서버를 완성합니다.
이 서버에 info.cern.ch라는
도메인 네임을 부여합니다.


자 웹브라우저를 켜세요.
주소창에
http://info.cern.ch 라고
입력해 보세요.

 

 

바로 이곳이
세계 최초의 웹페이지입니다.
여기가 웹의 메소포타미아입니다.
소름돋지 않나요?
저라면 셀카를 찍어서 SNS에 올리겠습니다.


### 서버와 클라이언트

자본주의 사회에서
가장 중요한 관계가 무엇인가요?

 

 

부모와 자식?
주인과 노예?
아닙니다.

 

 

바로
고객(갑)과 사업자(을)입니다.
고객을 영어로는 클라이언트(client)라고 합니다.
사업자를 영어로는 서버(server)라고 합니다.

 

인터넷을 만든 사람들은
이 비유를 사용하기로 합니다.

 

 

요청하는 컴퓨터를 클라이언트 컴퓨터
응답하는 컴퓨터를 서버 컴퓨터라고 부르기로 합니다.


### 웹 호스팅

github pages


free static web hosting

* https://bitballoon.com
* http://neocities.org
* Azure Blob
* Google Cloud Storage
* Amazon S3


how to install apache http server (운영체제 이름)


```
<terminal>
apachectl -v
sudo apachectl start

<browser>
localhost //result-> It works!


```
[맥에서 아파치 돌리기](https://xho95.github.io/macos/apache/webserver/mod_wsgi/2016/10/02/Apache-WebServer.html)


localhost와 같이 의미가 있는 이름을 도메인 네임(domain name), 127.0.0.1과 같이 번호로 되어 있는 것을 ip 주소(ip address)라고 부릅니다. 


http://127.0.0.1/index.html을 웹브라우저에 입력하면 웹브라우저는 같은 컴퓨터에 설치된 웹서버에게 index.html을 요청합니다. 웹서버는 웹페이지를 저장하기로 약속된 디렉토리인 htdocs에서 index.html 파일의 코드를 읽어서 웹브라우저에게 전송합니다. 웹서버는 코드를 해석해서 화면에 웹페이지를 표시합니다.


:8080은 포트(port)라는 것입니다. 8080이 붙은 이유는 맥에는 기본적으로 웹서버가 설치되어 있기 때문에 웹서버에 접속했을 때 기존의 웹서버와 Bitnami를 이용해서 설치한 웹서버를 구별하기 위해서 나중에 설치한 웹서버에 포트 번호를 8080으로 부여한 것입니다. 기존의 웹서버는 포트 번호가 80입니다만, 웹서버의 포트 번호는 기본적으로 80을 쓰기로 약속했기 때문에 80을 붙이지 않아도 80으로 간주하고 있는 것입니다. 자주 방문하는 웹사이트에 주소 뒤에 :80을 붙여보세요. wikipedia.com:80 접속이 될 거에요. 80 외에 다른 숫자를 하면 오류가 납니다.


http://는 HyperText Transfer Protocol의 약자입니다. Transfer는 전송이라는 뜻입니다. 즉 웹페이지를 전송하기 위해서 만든 통신 규약이라는 뜻입니다. 주소창에 입력된 주소가 http://로 시작하면 웹브라우저는 http 통신규약에 따라서 웹서버에 접속하게 됩니다. file://로 시작하면 웹브라우저는 파일을 직접 열어서 보여줍니다.



아래 두 주소를 비교해 봅시다.
* 127.0.0.1
* 192.168.0.13


둘 다 내 컴퓨터를 가리킵니다. 하지만 전자는 자기 자신을 의미하는 일종의 대명사 같은 것이고, 후자는 저 주소에 해당하는 컴퓨터를 가리키는 고유 명사라고 할 수 있습니다.


## 부록

### 비디오
```html
<iframe width="560" height="315" src="https://www.youtube.com/embed/jSJM9iOiQ1g" frameborder="0" allowfullscreen></iframe>
```

### 댓글
[Disqus](https://disqus.com)
[LiveRe](https://www.livere.com)

### 채팅
[tawk](https://www.tawk.to)

### 방문자 분석
[google analytics](https://analytics.google.com/analytics/web/provision/?authuser=0#/provision)
