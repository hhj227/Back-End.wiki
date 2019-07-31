### JavaScript Tips

* onClick, onCharge etc.. -> event
* 변수 앞에는 var을 써주는게 좋다
* 함수 만들때는 파라미터를 self, 쓸때는 this를 쓴다
```js
function nightDayHandler(self){
    var target = document.querySelector('body');
    if(self.value === 'night'){
      target.style.backgroundColor = 'black';
      target.style.color = 'white';
      self.value = 'day';
      var alist = document.querySelectorAll('a');
      var i = 0;
      while(i < alist.length){
        alist[i].style.color = 'powderblue';
        i = i + 1;
      }
    } else {
      target.style.backgroundColor = 'white';
      target.style.color = 'black';
      self.value = 'night';
      var alist = document.querySelectorAll('a');
      var i = 0;
      while(i < alist.length){
        alist[i].style.color = 'blue';
        i = i + 1;
      }
    }
  }
```
* 객체는 폴더같은 개념
```js
var coworkers = {
	        "programmer":"egoing",
	        "designer":"leezche"
	      };
	      document.write("programmer : "+coworkers.programmer+"<br>");
	      document.write("designer : "+coworkers.designer+"<br>");
	      coworkers.bookkeeper = "duru";
	      document.write("bookkeeper : "+coworkers.bookkeeper+"<br>");
	      coworkers["data scientist"] = "taeho";
	      document.write("data scientist : "+coworkers["data scientist"]+"<br>");
```
* 객체 iterate
```js
for(var key in coworkers) {
	        document.write(key+' : '+coworkers[key]+'<br>');
	      }
```
```js
	      coworkers.showAll = function(){
	        for(var key in this) {
	          document.write(key+' : '+this[key]+'<br>');
	        }
	      }
	      coworkers.showAll();
```
* 객체 안에 메소드 넣기 : document도 마찬가지로 객체. querySelectorAll같은 메소드를 가지고 있음
```js
var Links = {
	    setColor:function(color){
	      var alist = document.querySelectorAll('a');
	      var i = 0;
	      while(i < alist.length){
	        alist[i].style.color = color;
	        i = i + 1;
	      }
	    }
	  }
var Body = {
	    setColor:function (color){
	      document.querySelector('body').style.color = color;
	    },
	    setBackgroundColor:function (color){
	      document.querySelector('body').style.backgroundColor = color;
	    }
	  }
```
* 파일로 쪼개서 넣을때 장점: 유지보수 용이, 파일이 캐시에 저장되기 때문에 처음에 웹페이지 부를때는 안좋지만 두번째부터는 빨라짐
* jQuery Library
```js
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
var Links = {
	  setColor:function(color){
              $('a').css('color', color);
    }
}
```
* Application Programmin Interface -> API ex) alert
* 어떤 태그를 삭제하고 싶다거나 어떤 태그에 자식 태그를 추가하고 싶다면 document 객체의 메소드와 DOM(Document Object Model) 좀 더 살펴보기
* 웹 브라우저 자체를 제어해야 한다면 window 객체 살펴보기 ex) 웹 브라우저의 화면 크기 알아내기
* 웹 페이지를 리로드하지 않고 정보를 변경하고 싶다면 ajax
* 웹 페이지가 리로드되어도 현재 상태 유지하고 싶다면 cookie
* 인터넷이 끊겨도 동작하는 웹페이지 -> offline web application
* 화상통신 웹앱 -> webRTC
* 사용자의 음성 인식, 음성으로 정보 전달 -> speech로 시작하는 API들
* 3차원 그래픽 -> webGL
* 가상현실 -> webVR


### CSS Tips

* 선택자의 우선순위 1. #id 2. .class 3. span
* 무색 무취의 선택자: div(create new line), span(doesn't create new line)

```html
<input type="button" value="night" onclick="
    document.querySelector('body').style.backgroundColor = 'black';
    document.querySelector('body').style.color = 'white';
  ">
```

### HTML Tips
* '<'같은 경우 &lt;로 써준다
* 토글 버튼
```html
<input id="night_day" type="button" value="night" onclick="
    var target = document.querySelector('body');
    if(this.value === 'night'){
      target.style.backgroundColor = 'black';
      target.style.color = 'white';
      this.value = 'day';
    } else {
      target.style.backgroundColor = 'white';
      target.style.color = 'black';
      this.value = 'night';
    }
  ">
```


# JavaScript

### Basic

* 크롬 요소 검사: cmd alt J
* ===는 서로 같은 수를 표현하고 있더라도 데이터 형이 같은 경우에만 같다고 판단
* == 연산자 대신 === 연산자를 쓰는 것을 강력하게 권한다
* return은 결과를 반환하는 것 외에 함수를 중지시키는 역할도 한다
* 변수에 함수를 담을수도 있다
```js
var numbering = function (){
    i = 0;
    while(i < 10){
        document.write(i);
        i += 1;
    }   
}
numbering();
```
* 배열의 크기: arr.length
* 배열 조작
```js
li.push('f'); // 한 개의 원소 삽입
li = li.concat(['f', 'g']); // 복수의 원소 삽입
li.unshift('z'); // 배열의 시작점에 원소 추가

var li = ['a', 'b', 'c', 'd', 'e'];
li.splice(2, 0, 'B'); // 첫번째 인자에 해당하는 원소부터 두번째 인자에 해당하는 원소의 숫자만큼의 값을 배열로부터 제거한 후에 리턴. 그리고 세번째 인자부터 전달된 인자들을 첫번째 인자의 원소 뒤에 추가한다.
var alert(li); // ['a', 'b', 'B', 'c', 'd', 'e']

var li = ['a', 'b', 'c', 'd', 'e'];
li.splice(2, 2, 'B');
alert(li); // ['a', 'b', 'B', 'e']

li.shift(); // 배열의 첫번째 원소 제거
li.pop(); // 배열 끝의 원소 제거
li.sort(); // 정렬
li.reverse(); // 역순 정렬
```
* 객체
    * 배열은 아이템에 대한 식별자로 숫자를 사용한다. 인덱스로 문자를 사용하고 싶다면 객체(dictionary)를 사용해야 한다.
    * 다른 언어에서는 연관배열(associative array) 또는 맵( map), 딕셔너리(Dictionary)라는 데이터 타입이 객체에 해당
```js
//객체 생성 방법
var grades = {'egoing': 10, 'k8805': 6, 'sorialgi': 80};

var grades = new Object();
grades['egoing'] = 10;
grades['k8805'] = 6;
grades['sorialgi'] = 80;

grades.sorialgi

var grades = {'egoing': 10, 'k8805': 6, 'sorialgi': 80};
for(key in grades) {
    document.write("key : "+key+" value : "+grades[key]+"<br />");
}

//배열의 경우
var arr = ['a', 'b', 'c'];
for(var name in arr){
    console.log(name); // 0 1 2
}
for(var name in arr){
    console.log(arr[name]); // a b c
}

// 객체에는 객체를 담을수도 있고, 함수도 담을 수 있다. Javascript에서는 함수도 일종의 값이기 때문
// 객체의 함수에서 쓰이는 this는 함수가 속해있는 객체를 가르킨다
var grades = {
    'list': {'egoing': 10, 'k8805': 6, 'sorialgi': 80},
    'show' : function(){
        for(var name in this.list){
            document.write(name+':'+this.list[name]+"<br />");
        }
    }
};
grades.show();
```

* 모듈
    * _코드를 작은 파일로 분리_
    * 자주 사용되는 코드를 별도의 파일로 만들어서 필요할 때마다 재활용할 수 있다.
    * 코드를 개선하면 이를 사용하고 있는 모든 애플리케이션의 동작이 개선된다.
    * 코드 수정 시에 필요한 로직을 빠르게 찾을 수 있다.
    * 필요한 로직만을 로드해서 메모리의 낭비를 줄일 수 있다.
    * 한번 다운로드된 모듈은 웹브라우저에 의해서 저장되기 때문에 동일한 로직을 로드 할 때 시간과 네트워크 트래픽을 절약 할 수 있다. (브라우저에서만 해당)
    * 순수한 자바스크립트에서는 모듈(module)이라는 개념이 분명하게 존재하지는 않는다. 하지만 자바스크립트가 구동되는 호스트 환경에 따라서 서로 다른 모듈화 방법이 제공되고 있다.
```html
<script src="greeting.js"></script> 
// head 태그 안에 넣어준다
// 브라우저는 src 속성에 있는 파일을 다운로드해서 실행시킨다. 
```
    * Node.js에서의 모듈의 로드
```js
// node.circle.js (로드될 대상)
var PI = Math.PI;
  
exports.area = function (r) {
return PI * r * r;
};

// node.demo.js (로드의 주체)
var circle = require('./node.circle.js');
console.log( 'The area of a circle of radius 4 is '
           + circle.area(4));
```
```
// 실행결과
F:\BitNami\wampstack-5.4.22-0\apache2\htdocs\javascript\module>node node.demo.js
The area of a circle of radius 4 is 50.26548245743669
```

    * [jQuery](https://jquery.com/download/) : development version download
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>
<body>
    <ul id="list">
        <li>empty</li>
        <li>empty</li>
        <li>empty</li>
        <li>empty</li>
    </ul>
    <input type="button" id="execute_btn" value="execute" />
    <script type="text/javascript">
        $('#execute_btn').click(function(){
            $('#list li').text('Coding Everybody');
        });
    </script>
</body>
</html>
```
* UI와 API
    * Application Programming Interface의 약자로 프로그램이 동작하는 환경을 제어하기 위해서 환경에서 제공되는 조작 장치
![컴퓨터공학 산업의 심연](https://github.com/hhj227/Back-End/blob/master/img/structure.png)
    * Javascript API 문서: MDN MSDN API
    * 호스트 환경 API 문서: webAPI(MDN), nodejs, Google Apps Script
* 정규표현식
    * 컴파일 -> 실행
```js
var pattern = /a/; // 정규표현식 리터럴
var pattern = new RegExp('a'); // 정규표현식 객체 생성자
//둘 다 같은 결과를 냄
```
    * 정규표현식 작업: 추출 -> test -> 치환
    * RegExp.exec(): 추출
```js
console.log(pattern.exec('abcdef')); // ["a"]
console.log(pattern.exec('bcdefg')); // null
```
    * RegExp.test(): test
```js
console.log(pattern.test('abcdef')); // true
cnosole.log(pattern.test('bcdefg')); // false
```
    * String.match(): RegExp.exec()와 비슷
```js
console.log('abcdef'.match(pattern)); // ["a"]
console.log('bcdefg'.match(pattern)); // null
```
    * String.replace(): 치환
```js
console.log('abcdef'.replace(pattern, 'A'));  // Abcdef
```
    * 옵션 i: 대소문자 구분x
```js
var xi = /a/;
console.log("Abcde".match(xi)); // null
var oi = /a/i;
console.log("Abcde".match(oi)); // ["A"];
```
    * 옵션 g: 검색된 모든 결과 리턴
```js
var xg = /a/;
console.log("abcdea".match(xg));
var og = /a/g;
console.log("abcdea".match(og));
//ig를 쓸수도 있음 -> 대소문자 구분 안하며 검색된 모든 결과 리턴
```
    * 괄호 안의 패턴을 변수처럼 재사용
```js
var pattern = /(\w+)\s(\w+)/;
var str = "coding everybody";
var result = str.replace(pattern, "$2, $1");
console.log(result); //everybody, coding

var urlPattern = /\b(?:https?):\/\/[a-z0-9-+&@#\/%?=~_|!:,.;]*/gim;
var content = '생활코딩 : http://opentutorials.org/course/1 입니다. 네이버 : http://naver.com 입니다. ';
var result = content.replace(urlPattern, function(url){
    return '<a href="'+url+'">'+url+'</a>';
});
console.log(result); // 생활코딩 : <a href="http://opentutorials.org/course/1">http://opentutorials.org/course/1</a> 입니다. 네이버 : <a href="http://naver.com">http://naver.com</a> 입니다. 
```

### 함수

* 유효범위(scope): 변수의 수명
    * 변수를 선언할때는 var을 꼭 써주는 것이 바람직하다
    * 분명한 이유없이 전역변수 선언하지 말기
```js
//지역변수의 사용
// 01234
function a (){
    var i = 0;
}
for(var i = 0; i < 5; i++){
    a();
    document.write(i);
}

//전역변수의 사용
//무한반복 발생
function a (){
    i = 0;
}
for(i = 0; i < 5; i++){
    a();
    document.write(i);
}
```
    * 전역변수의 사용
```js
// 불가피하게 전역변수를 사용해야 하는 경우는 하나의 객체를 전역변수로 만들고 객체의 속성으로 변수를 관리하는 방법을 사용한다.
MYAPP = {}
MYAPP.calculator = {
    'left' : null,
    'right' : null
}
MYAPP.coordinate = {
    'left' : null,
    'right' : null
}
 
MYAPP.calculator.left = 10;
MYAPP.calculator.right = 20;
function sum(){
    return MYAPP.calculator.left + MYAPP.calculator.right;
}
document.write(sum());

//익명함수
//로직 모듈화할때 많이 쓰임
(function(){
    var MYAPP = {}
    MYAPP.calculator = {
        'left' : null,
        'right' : null
    }
    MYAPP.coordinate = {
        'left' : null,
        'right' : null
    }
    MYAPP.calculator.left = 10;
    MYAPP.calculator.right = 20;
    function sum(){
        return MYAPP.calculator.left + MYAPP.calculator.right;
    }
    document.write(sum());
}())
```
    * 자바스크립트의 지역변수는 함수에서만 유효하다.
```js
for(var i = 0; i < 1; i++){
    var name = 'coding everybody';
}
alert(name); //허용됨 -> 결과값 coding everybody
```
    * 정적 유효범위(static scoping, lexical scoping): 함수가 선언된 시점에서의 유효범위를 갖게 됨
```js
var i = 5;
 
function a(){
    var i = 10;
    b();
}
 
function b(){
    document.write(i); // 답은 5
}
 
a();
```

* 값으로서의 함수와 콜백
    * JavaScript에서는 함수도 객체다. 다시 말해서 일종의 값이다.
    * 변수에 저장될 수도 있고 객체의 value에 담길수도 있다(메소드). 다른 함수의 인자로 전달될 수도 있다.
```js
function a(){}

a = {
    b:function(){
    }
};

function cal(func, num){
    return func(num)
}
function increase(num){
    return num+1
}
function decrease(num){
    return num-1
}
alert(cal(increase, 1));
alert(cal(decrease, 1));
```
    * 리턴값으로 사용
```js
function cal(mode){
    var funcs = {
        'plus': function(left, right){return left+right},
        'minus': function(left, right){return left-right}
    }
    return funcs[mode];
}
alert(cal('plus')(2,1));
alert(cal('minus')(2,1));
```
    * 배열의 값으로 사용
```js
var process = [
    function(input){ return input + 10;},
    function(input){ return input * input;},
    function(input){ return input / 2;}
];
var input = 1;
for(var i = 0; i < process.length; i++){
    input = process[i](input);
}
alert(input);
```
    * 콜백: 다른 코드의 인수로서 넘겨주는 실행 가능한 코드
```js
function sortNumber(a,b){
    return a-b;
}
var numbers = [20, 10, 9,8,7,6,5,4,3,2,1];
alert(numbers.sort(sortNumber));
```
    * 비동기처리: 시간이 오래걸리는 작업이 있을 때 이 작업이 완료된 후에 처리해야 할 일을 콜백으로 지정하면 해당 작업이 끝났을 때 미리 등록한 작업을 실행하도록 할 수 있다 ex) Ajax(Asynchronous JavaScript and XML)
```html
<!DOCTYPE html>
<html>
<head>
<script src="//code.jquery.com/jquery-1.11.0.min.js"></script>
</head>
<body>
<script type="text/javascript">
    $.get('./datasource.json.js', function(result){
        console.log(result);
    }, 'json');
</script>
</body>
</html>
```
* 클로저(closure): 내부함수가 외부함수의 맥락(context)에 접근할 수 있는 것, 내부함수는 외부함수의 지역변수에 접근할 수 있다
```js
// 결과 -> coding everybody
function outter(){
    var title = 'coding everybody';  
    function inner(){        
        alert(title);
    }
    inner();
}
outter();

// 매커니즘 클로저: 내부함수는 외부함수의 지역변수에 접근 할 수 있는데 외부함수의 실행이 끝나서 외부함수가 소멸된 이후에도 내부함수가 외부함수의 변수에 접근 할 수 있다
// 클로저란 내부함수가 외부함수의 지역변수에 접근 할 수 있고, 외부함수는 외부함수의 지역변수를 사용하는 내부함수가 소멸될 때까지 소멸되지 않는 특성을 의미한다.
function outter(){
    var title = 'coding everybody';  
    return function(){        
        alert(title);
    }
}
inner = outter();
inner();


//
function factory_movie(title){
    return {
        get_title : function (){
            return title;
        },
        set_title : function(_title){
            title = _title
        }
    }
}
ghost = factory_movie('Ghost in the shell');
matrix = factory_movie('Matrix');
 
alert(ghost.get_title());
alert(matrix.get_title());
 
ghost.set_title('공각기동대');
 
alert(ghost.get_title());
alert(matrix.get_title());
```

1. 클로저는 객체의 메소드에서도 사용할 수 있다. 위의 예제는 함수의 리턴값으로 객체를 반환하고 있다. 이 객체는 메소드 get_title과 set_title을 가지고 있다. 이 메소드들은 외부함수인 factory_movie의 인자값으로 전달된 지역변수 title을 사용하고 있다.

2. 동일한 외부함수 안에서 만들어진 내부함수나 메소드는 외부함수의 지역변수를 공유한다. 17행에서 실행된 set_title은 외부함수 factory_movie의 지역변수 title의 값을 '공각기동대'로 변경했다. 19행에서 ghost.get_title();의 값이 '공각기동대'인 것은 set_title와 get_title 함수가 title의 값을 공유하고 있다는 의미다.

3. 그런데 똑같은 외부함수 factory_movie를 공유하고 있는 ghost와 matrix의 get_title의 결과는 서로 각각 다르다. 그것은 외부함수가 실행될 때마다 새로운 지역변수를 포함하는 클로저가 생성되기 때문에 ghost와 matrix는 서로 완전히 독립된 객체가 된다.

4. factory_movie의 지역변수 title은 2행에서 정의된 객체의 메소드에서만 접근 할 수 있는 값이다. 이 말은 title의 값을 읽고 수정 할 수 있는 것은 factory_movie 메소드를 통해서 만들어진 객체 뿐이라는 의미다. JavaScript는 기본적으로 Private한 속성을 지원하지 않는데, 클로저의 이러한 특성을 이용해서 Private한 속성을 사용할 수 있게된다.
    * var은 함수 밖에서 전역변수로 취급된다. let은 반복문에서 쓰여도 지역변수로 취급된다.
```js
//결과값: 55555
var arr = []
for(var i = 0; i < 5; i++){
    arr[i] = function(){
        return i;
    }
}
for(var index in arr) {
    console.log(arr[index]());
}

//결과값: 01234
var arr = []
for(var i = 0; i < 5; i++){
    arr[i] = function(id) {
        return function(){
            return id;
        }
    }(i);
}
for(var index in arr) {
    console.log(arr[index]());
}

// 01234
var arr = []
        for(let i=0;i<5;i++){
            arr[i] = function(){
                return i
            }
        }
        for(var index in arr){
            console.log(arr[index]());
        }
```
* arguments
    * arguments는 함수안에서 사용할 수 있도록 그 이름이나 특성이 약속되어 있는 일종의 배열이다. 
    * 몇개의 인자가 들어올지 알 수 없는 경우에는 함수 파라미터 들어갈 곳을 비워놓는다
    * 매개변수와 관련된 두가지 수가 있다. 하나는 함수.length, 다른 하나는 arguments.length이다. arguments.length는 함수로 전달된 실제 인자의 수를 의미하고, 함수.length는 함수에 정의된 인자의 수를 의미한다. 
```js
function sum(){
    var i, _sum = 0;    
    for(i = 0; i < arguments.length; i++){
        document.write(i+' : '+arguments[i]+'<br />');
        _sum += arguments[i];
    }   
    return _sum;
}
document.write('result : ' + sum(1,2,3,4));
```
    * Function.apply, Function.call
```js
function sum(arg1, arg2){
    return arg1+arg2;
}
alert(sum.apply(null, [1,2]))

o1 = {val1:1, val2:2, val3:3}
o2 = {v1:10, v2:50, v3:100, v4:25}
function sum(){
    var _sum = 0;
    for(name in this){ // this는 o1, o2가 된다
        _sum += this[name];
    }
    return _sum;
}
// 만약 apply의 첫번째 인자로 null을 전달하면 apply가 실행된 함수 인스턴스는 전역객체(브라우저에서는 window)를 맥락으로 실행되게 된다.
alert(sum.apply(o1)) // 6
alert(sum.apply(o2)) // 185

// 객체 Function의 메소드 apply의 첫번째 인자는 함수가 실행될 맥락이다. 이렇게 생각하자. sum.apply(o1)은 함수 sum을 객체 o1의 메소드로 만들고 sum을 호출한 후에 sum을 삭제한다.
// sum의 o1 소속의 메소드가 된다는 것은 이렇게 바꿔 말할 수 있다. 함수 sum에서 this의 값이 전역객체가 아니라 o1이 된다는 의미다. 일반적인 객체지향 언어에서는 하나의 객체에 소속된 함수는 그 객체의 소유물이 된다. 하지만 JavaScript에서 함수는 독립적인 객체로서 존재하고, apply나 call 메소드를 통해서 다른 객체의 소유물인 것처럼 실행할 수 있다.

o1.sum = sum;
alert(o1.sum());
delete o1.sum();
```

### 객체
_객체란? 변수랑 메소드를 그룹핑한 것_
* 객체 지향 프로그래밍에서 기대할 수 있는 점: 재활용성
* 현실 세계를 사용자 중심적으로 필요한 관점만 뽑아서 객체를 만든다. 소프트웨어의 추상화

* 생성자
```js
//생성자 함수는 일반함수와 구분하기 위해서 첫글자를 대문자로 표시한다.
function Person(name){
    this.name = name;
    this.introduce = function(){
        return 'My name is '+this.name; 
    }   
}
var p1 = new Person('egoing');
document.write(p1.introduce()+"<br />");
 
var p2 = new Person('leezche');
document.write(p2.introduce());
```
* 전역객체
모든 객체는 전역객체의 property이다.
객체를 명시하지 않으면 암시적으로 window의 프로퍼티로 간주된다.
전역객체의 이름도 호스트환경에 따라서 다른데, 웹브라우저에서 전역객체는 window이지만 node.js에서는 global이다. 
```js
function func(){
    alert('Hello?');    
}
func();
window.func(); // window는 객체, func는 자동적으로 window의 method

var o = {'func':function(){
    alert('Hello?');
}}
o.func();
window.o.func();
```
* this
this는 함수 내에서 함수 호출 맥락(context)를 의미
```js
function func(){
    if(window === this){
        document.write("window === this");
    }
}
func(); 
```
객체의 소속인 메소드의 this는 그 객체를 가르킨다. 
```js
var o = {
    func : function(){
        if(o === this){
            document.write("o === this");
        }
    }
}
o.func();  
```
함수를 호출했을 때와 new를 이용해서 생성자를 호출했을 때의 차이
```js
var funcThis = null; 
 
function Func(){
    funcThis = this;
}
var o1 = Func();
if(funcThis === window){
    document.write('window <br />');
}
 
var o2 = new Func();
if(funcThis === o2){
    document.write('o2 <br />');
}
```
생성자는 빈 객체를 만든다. 그리고 이 객체내에서 this는 만들어진 객체를 가르킨다. 이것은 매우 중요한 사실이다. 생성자가 실행되기 전까지는 객체는 변수에도 할당될 수 없기 때문에 this가 아니면 객체에 대한 어떠한 작업을 할 수 없기 때문이다. 
```js
function Func(){
    document.write(o);  //output: undefined
}
var o = new Func();
```
함수리터럴: 이름 없이 몸체만 있는 함수
객체리터럴: var obj = {}; new Object();
보통 객체지향언어에서의 객체-메소드 관계: 객체(master)-메소드(slave)
javascript에서는 메소드가 누구의 소속이냐에 따라 this의 값이 그 소속 객체를 가르킨다.
함수의 메소드인 apply, call을 이용하면 this의 값을 제어할 수 있다. 
```js
var o = {}
var p = {}
function func(){
    switch(this){
        case o:
            document.write('o<br />');
            break;
        case p:
            document.write('p<br />');
            break;
        case window:
            document.write('window<br />');
            break;          
    }
}
func();
func.apply(o);
func.apply(p);
```
* 상속
Programmer가 Person의 기능을 상속하고 있는 것이다. 단순히 똑같은 기능을 갖게 되는 것이라면 상속의 의의는 사라질 것이다. 부모의 기능을 계승 발전할 수 있는 것이 상속의 가치다.
```js
function Person(name){
    this.name = name;  
}
Person.prototype.name=null;
Person.prototype.introduce = function(){
    return 'My name is '+this.name; 
}
function Programmer(name){
    this.name = name;
}
Programmer.prototype = new Person();
Programmer.prototype.coding = function(){
    return "coding everyday";
}
var p1 = new Programmer('egoing');
document.write(p1.introduce()+"<br />");
document.write(p1.coding());
```
* prototype
prototype은 말 그대로 객체의 원형이라고 할 수 있다. 함수는 객체다. 그러므로 생성자로 사용될 함수도 객체다. 객체는 프로퍼티를 가질 수 있는데 prototype이라는 프로퍼티는 그 용도가 약속되어 있는 특수한 프로퍼티다. prototype에 저장된 속성들은 생성자를 통해서 객체가 만들어질 때 그 객체에 연결된다. 
```js
// prototype chain
/* 생성자 Sub를 통해서 만들어진 객체 o가 Ultra의 프로퍼티 ultraProp에 접근 가능한 것은 prototype 체인으로 Sub와 Ultra가 연결되어 있기 때문이다. 내부적으로는 아래와 같은 일이 일어난다.

객체 o에서 ultraProp를 찾는다.
없다면 Sub.prototype.ultraProp를 찾는다.
없다면 Super.prototype.ultraProp를 찾는다.
없다면 Ultra.prototype.ultraProp를 찾는다.

prototype는 객체와 객체를 연결하는 체인의 역할을 하는 것이다.
*/
function Ultra(){}
Ultra.prototype.ultraProp = true;
 
function Super(){}
Super.prototype = new Ultra();
 
function Sub(){}
Sub.prototype = new Super();
 
var o = new Sub();
console.log(o.ultraProp);
```
* 표준 내장 객체의 확장
Object, Function, Array, String, Boolean, Number, Math, Date, RegExp
    * 배열 확장
```js
// 랜덤한 값 추출
var arr = new Array('seoul','new york','ladarkh','pusan', 'Tsukuba');
function getRandomValueFromArray(haystack){
    var index = Math.floor(haystack.length*Math.random());
    return haystack[index]; 
}
console.log(getRandomValueFromArray(arr));

//
Array.prototype.rand = function(){
    var index = Math.floor(this.length*Math.random());
    return this[index];
}
var arr = new Array('seoul','new york','ladarkh','pusan', 'Tsukuba');
console.log(arr.rand());
```
* Object
Object는 모든 객체의 prototype이 된다. 아무것도 상속받지 않는 순수한 객체이며 생성자 함수이다.
[Object API](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference)

ex) Object.prototype.toString() = function(){};
어떠한 메소드가 프로토타입 소속이라는 것은 Object 생성자 함수를 통해서 new Object();를 실행시키는 순간에 어떤 객체를 만들고 그 객체는 바로 우리가 호출하는 생성자에 프로토타입이라고 하는 특수한 property에 저장되어 있는 객체를 원형으로 하는 객체가 생성된다. 그렇게 생성된 객체는 toString이라는 메소드를 사용할 수 있게 된다.
```js
var o = new Object();
console.log('o.toString()', o.toString());
```
object.prototype 밑에 있는 메소드는 모든 객체들이 상속받는 공통의 기능이 된다.
    * object 확장
```js
Object.prototype.contain = function(neddle) {
    for(var name in this){
        if(this[name] === neddle){
            return true;
        }
    }
    return false;
}
var o = {'name':'egoing', 'city':'seoul'}
console.log(o.contain('egoing'));
var a = ['egoing','leezche','grapittie'];
console.log(a.contain('leezche'));
```
* 데이터 타입
숫자, 문자열, 불리언, null, undefined
객체가 아닌 데이터 타입을 원시 데이터 타입(primitive type)이라고 한다. 그 외의 모든 데이터 타입들은 객체다. 
    * 래퍼 객체(wrapper object): 필요한 기능성을 객체지향적으로 제공해야 하는 필요 또한 있기 때문에 원시 데이터 형을 객체처럼 다룰 수 있도록 하기 위한 객체를 자바스크립트는 제공
문자열은 분명히 프로퍼티와 메소드가 있다. 그렇다면 객체다. 그런데 왜 문자열이 객체가 아니라고 할까? 그것은 내부적으로 문자열이 원시 데이터 타입이고 문자열과 관련된 어떤 작업을 하려고 할 때 자바스크립트는 임시로 문자열 객체를 만들고 사용이 끝나면 제거하기 때문이다. 이러한 처리는 내부적으로 일어난다. 
```js
var str = 'coding';
console.log(str.length);        // 6
console.log(str.charAt(0));     // "C"

var str = 'coding';
str.prop = 'everybody';
console.log(str.prop);      // undefined
```
wrapper 객체가 있는 것: 숫자, 문자열, 불리언
wrapper 객체가 없는 것: null, undefined
```js
//복제
var a = 1;
var b = a;
b = 2;
console.log(a); // 1

//참조: 변수 b와 변수 a에 담긴 객체는 같다
var a = {'id':1};
var b = a;
b.id = 2;
console.log(a.id);  // 2
```
심볼릭 링크를 통해서 만든 파일은 원본 파일에 대한 주소 값이 담겨 있다. 프로그래밍에서 광범위하게 사용하는 라이브러리라는 개념도 일종의 참조라고 할 수 있다. 
```js
a = 1;

a = {'id': 1}
```
객체를 다른 말로는 참조 데이터 형(참조 자료형)이라고도 부른다. 기본 데이터형은 복제 되지만 참조 데이터형은 참조된다. 
    * 메소드의 매개변수의 경우
```js
// 원시 데이터 타입
var a = 1;
function func(b){
    b = 2;
}
func(a);
console.log(a); //1

// 참조 데이터 타입
// 함수 func의 파라미터 b로 전달된 값은 객체 a이다. **(b = a)** b를 새로운 객체로 대체하는 것은 (b = {'id':2}) b가 가르키는 객체를 변경하는 것이기 때문에 객체 a에 영향을 주지 않는다.
var a = {'id':1};
function func(b){
    b = {'id':2};
}
func(a);
console.log(a.id);  // 1

//파라미터 b는 객체 a의 레퍼런스. 속성이 소속된 객체를 대상으로 수정 작업한 것이어서 b의 변경이 a에 영향을 미친다.
var a = {'id':1};
function func(b){
    b.id = 2;
}
func(a);
console.log(a.id);  // 2

