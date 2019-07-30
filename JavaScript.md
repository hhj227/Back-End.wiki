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
    * 객체 생성
```js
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

