## web application: 정적 웹 애플리케이션 기능 + 동적인 서비스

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

