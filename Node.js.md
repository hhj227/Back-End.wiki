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
