## 들어가기 전에
### Node.js란?
Node.js는 오픈 소스 JavaScript 엔진인 구글 V8에 비동기 이벤트 처리 라이브러리인 libuv를 결합한 플랫폼이다. 다시 말해, JavaScript로 브라우저 밖에서 서버를 구축하는 등의 코드를 실행할 수 있게 해주는 **런타임 환경**이다.
Node.js는 확장성 있는 네트워크 애플리케이션(특히 서버 사이드) 개발에 사용되는 소프트웨어 플랫폼이다.

## 1. Node.js 실행방법

1. terminal에서 node ~~.js
2. 웹브라우저에서 localhost:3000

## 2. Template Literal

`: 그레이브 악센트
템플릿 리터럴의 시작과 끝에 쓰임

```js
name = 'han'
var letter = `hello ${name}` //hello han 
var eq = `1+1 is ${1+1}` //1+1 is 2
```

## 3. URL의 이해
http://opentutorials.org:3000/main?id=HTML&page=12

* http: protocol
* opentutorials.org: host(domain)
* 3000: port
```js
app.listen(3000)
```
* main: path
* id=HTML&page=12: query string

query string은 request.url에 들어간다.
⬇️
```js
var http = require('http');
var fs = require('fs');
var url = require('url');
var app = http.createServer(function(request,response){
    var _url = request.url;
    var queryData = url.parse(request.url, true).query;
    console.log(_url); // if I typed localhost:3000?id=HTML, result is /?id=HTML
    console.log(queryData); // localhost:3000?id=HTML&pw=1111 -> { id: 'HTML', pw: '1111' } (객체)
    console.log(queryData.id); // -> HTML
    if(request._url == '/'){
      _url = '/index.html';
    }
    response.writeHead(200);
    response.end(fs.readFileSync(__dirname + _url)); //사용자가 접속한 url에 따라서 파일 찾아줌
    response.end(queryData.id); // localhost:3000?id=HTML -> HTML이라 적힌 화면이 나온다
});
app.listen(3000);
```

## 4. 동적인 웹페이지 만들기

template literal을 통해 동적인 웹 페이지를 생성할 수 있다.

```js
var http = require('http');
var fs = require('fs');
var url = require('url');
var app = http.createServer(function(request,response){
    var _url = request.url;
    var queryData = url.parse(_url, true).query;
    var title = queryData.id;
    if(_url == '/'){
      title = "Welcome";
    }
    if(_url == '/favicon.ico'){
        response.writeHead(404);
        response.end();
        return;
    }
    response.writeHead(200);
    var template = `
    <!doctype html>
    <html>
    <head>
      <title>WEB1 - ${title}</title>
      <meta charset="utf-8">
    </head>
    <body>
      <h1><a href="/">WEB</a></h1>
      <ol>
        <li><a href="/?id=HTML">HTML</a></li>
        <li><a href="/?id=CSS">CSS</a></li>
        <li><a href="/?id=Javascript">JavaScript</a></li>
      </ol>
      <h2>${title}</h2>
      <p><a href="https://www.w3.org/TR/html5/" target="_blank" title="html5 speicification">Hypertext Markup Language (HTML)</a> is the standard markup language for <strong>creating <u>web</u> pages</strong> and web applications.Web browsers receive HTML documents from a web server or from local storage and render them into multimedia web pages. HTML describes the structure of a web page semantically and originally included cues for the appearance of the document.
      <img src="coding.jpg" width="100%">
      </p><p style="margin-top:45px;">HTML elements are the building blocks of HTML pages. With HTML constructs, images and other objects, such as interactive forms, may be embedded into the rendered page. It provides a means to create structured documents by denoting structural semantics for text such as headings, paragraphs, lists, links, quotes and other items. HTML elements are delineated by tags, written using angle brackets.
      </p>
    </body>
    </html>
    
    `;
    response.end(template);
});
app.listen(3000);
```

## 5. Node.js에서 파일 읽기

_CRUD: Create Read Update Delete_

```js
var fs = require('fs');

fs.readFile('sample.txt', 'utf-8', function(err, data){
    console.log(data);
});
```

응용 ⬇️
```js
var http = require('http');
var fs = require('fs');
var url = require('url');

var app = http.createServer(function(request,response){
    var _url = request.url;
    var queryData = url.parse(_url, true).query;
    var title = queryData.id;
    if(_url == '/'){
      title = "Welcome";
    }
    if(_url == '/favicon.ico'){
        response.writeHead(404);
        response.end();
        return;
    }
    response.writeHead(200);
    fs.readFile(`data/${queryData.id}`, 'utf8', function(err, description){
        var template = `
    <!doctype html>
    <html>
    <head>
      <title>WEB1 - ${title}</title>
      <meta charset="utf-8">
    </head>
    <body>
      <h1><a href="/">WEB</a></h1>
      <ol>
        <li><a href="/?id=HTML">HTML</a></li>
        <li><a href="/?id=CSS">CSS</a></li>
        <li><a href="/?id=Javascript">JavaScript</a></li>
      </ol>
      <h2>${title}</h2>
      <p>${description}</p>
    </body>
    </html>
    `;
    response.end(template);
    });
    
});
app.listen(3000);
```

## 6. 콘솔에서의 입력값

output <- program <- input(parameter: 입력되는 정보의 형식, argument: 그 형식에 맞게 실제로 입력한 값)
```
console.log(args)
⬇️
[ 'node runtime 위치'
  '파일의 경로'
  '입력한 값' ]
```

```js
var args = process.argv;
console.log(args);
console.log('A');
console.log('B');
if(args[2] === '1'){
  console.log('C1');
} else {
  console.log('C2');
}
console.log('D');
```
'node syntax/conditional.js 1'이라고 터미널에 치면 C1이 나온다


## 7. 파일 목록 알아내기
```js
const testFolder = './data/';
const fs = require('fs');

fs.readdir(testFolder, (err, filelist) => {
  console.log(filelist);
});
```

## 8. Node.js 비동기 처리
```js
//sync
var fs = require('fs');

console.log('A');
var result = fs.readFileSync('syntax/sample.txt', 'utf8');
console.log(result);
console.log('C');

// output -> ABC

//async
var fs = require('fs');

console.log('A');
fs.readFile('syntax/sample.txt', 'utf8', function(err, result){. // 'B'
    console.log(result);
});
console.log('C');

//output-> ACB


//callback
var a = function(){
    console.log('A');
}

function slowFunc(callback){
    callback();
}

slowFunc(a);
```

## 9. 패키지 매니저 npm, ㅍ로세스 매니저 pm2

[pm2](https://pm2.keymetrics.io)
```
npm install pm2 -g
```
-g: 내가 설치하는 프로그램은 독립된 소프트웨어여서 이 컴퓨터 어디에서든 사용할 수 있어야 한다

```
pm2 start main.js
pm2 stop main.js
pm2 monit
pm2 start main.js --watch //코드 수정시 자동 재실행
pm2 log // 문제가 있을때 문제점을 보여줌
pm2 kill
pm2 start main.js --watch --ignore-watch="data/* sessions/*"  --no-daemon // pm2를 실행하면서 로그가 출력되도록 합니다. (--no-daemon) 또 특정 디랙토리에 대한 watch를 하지 않도록 하는 방법
```
status: online ➡️ 지금 실행중
localhost로 들어가면 창이 뜬다

```
pm2 delete main
pm2 start main.js --watch --ignore-watch="data/*" //data폴더의 파일 변경 무시
```

## 10. 모듈
코드를 정리정돈하는 가장 큰 도구
```js
//mpart.js
var M = {
  v:'v',
  f:function(){
    console.log(this.v);
  }
}
 
module.exports = M;
//muse.js
var part = require('./mpart.js');
part.f();
```

## 11. Sanitize HTML
[sanitize html](https://www.npmjs.com/package/sanitize-html)
```
npm init //create package.json
npm install -S sanitize-html // -s: 작은 부품으로 받는 것
```

## 12. 더 공부해 볼 것
* database
* framework
* module API
* nodejs awesome

---
# Node.js MySQL

```
npm install -S mysql 
```
s 붙이는 이유: 나중에 소스코드를 다른 곳에서 실행하거나 생성할때 패키지 안에 있는 내용을 바탕으로 mysql 쉽게 설치할 수 있기 때문

db.js에 아이디, 비번을 남기는 것은 위험하다. .gitignore을 한다.
db.tempalate.js 파일에 임시 아이디, 비번을 사용하고 나중에 서비스 실제로 쓸때 대체한다.

---
_더 공부해볼 것들_
1. 검색 기능
```
<form method="get">

2. 색인 기능
검색 결과를 받는 쪽에서
SELECT * FROM topic WHERE title="keyword";
느린 경우 ➡️ 데이터베이스 색인 기능(index): 저장 공간 더 사용해야 하고 데이터 추가할때 좀 느려지지만 검색할때 속도는 엄청 빨라진다

3. 정렬 기능
SELECT * FROM topic order by id desc;

4. 페이지 기능
데이터가 얼마나 축적될지 어려운 시스템에서는 반드시 페이지 기능을 구현한다.
SELECT * FROM topic LIMIT 0 OFFSET 20
읽어올 데이터의 시작과 끝을 지정

5. NoSQL
```

# Express Framework

### Routing
```js
//route, routing
//app.get('/', (req, res) => res.send('Hello World!'))
app.get('/', function(req, res) { 
  return res.send('/');
});
```

url path를 통해서 파라미터 전달
```
Route path: /users/:userId/books/:bookId
Request URL: http://localhost:3000/users/34/books/8989
req.params: { "userId": "34", "bookId": "8989" }


app.get('/page/:pageId', function(request, response) { 
  response.send(request.params);
});
```

### Middleware
미들웨어(middleware)는 응용 소프트웨어가 운영 체제로부터 제공받는 서비스 이외에 추가적으로 이용할 수 있는 서비스를 제공하는 컴퓨터 소프트웨어이다.
미들웨어 함수는 요청 오브젝트(req), 응답 오브젝트 (res), 그리고 애플리케이션의 요청-응답 주기 중 그 다음의 미들웨어 함수 대한 액세스 권한을 갖는 함수입니다. 그 다음의 미들웨어 함수는 일반적으로 next라는 이름의 변수로 표시됩니다.
[express body-parser](http://expressjs.com/en/resources/middleware/body-parser.html)
```
npm install body-parser --save
```
[express compression](https://github.com/expressjs/compression)
```
npm install compression --save
```
[writing middleware](http://expressjs.com/en/guide/writing-middleware.html)

app.use(function(request,response,next){ // app.use는 미들웨어함수만 받는다.
// next()는 다음 미들웨어를 실행한다.
});

app.get('*', function(request,response){ // app.get은 path('*')와 함수를 받는다.
// post방식 접근에서는 실행되지않는다.
});

#### 라우팅
관리하는 페이지가 많아짐에 따라서 코드의 복잡도가 급격히 높아지게 됩니다. 복잡도를 낮추는 방법이 라우터이다.

#### 보안
[express security](http://expressjs.com/en/advanced/best-practice-security.html)
```
npm install --save helmet
```

#### express generator
[generator](http://expressjs.com/en/starter/generator)

## 더 공부해볼 것
* 템플릿 엔진
[pugjs](https://pugjs.org/api/getting-started.html)
[express-using template engines](http://expressjs.com/en/guide/using-template-engines.html)

* 데이터베이스
[database integration](http://expressjs.com/en/guide/database-integration.html)

* 미들웨어

---

# 쿠키와 인증

쿠키: 웹서버의 정보를 웹브라우저에 저장해서 개인화, 인증, 사용자 추적 등의 기능을 구현

쿠키 생성 방법
```js
    response.writeHead(200, {
        'Set-Cookie' : ['yummy_cookie=choco','tasty_cookie=strawberry']
    });
```

[npm cookie](https://www.npmjs.com/package/cookie)
```
npm install -s cookie
```

쿠키에 담긴 session id 값으로 로그인할 수 있다.

Secure는 웹브라우저와 웹서버가 https로 통신하는 경우만 웹브라우저가 쿠키를 서버로 전송하는 옵션입니다.  
HttpOnly는 자바스크립트의 document.cookie를 이용해서 쿠키에 접속하는 것을 막는 옵션입니다. 쿠키를 훔쳐가는 행위를 막기 위한 방법입니다. 


## Session

```
nodemon index.js
```
pm2와 비슷


session store


