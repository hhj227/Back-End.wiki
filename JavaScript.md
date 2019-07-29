### JavaScript Tips

* onClick, onCharge etc.. -> event
* 변수 앞에는 var을 써주는게 좋다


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
    if(document.querySelector('#night_day').value === 'night'){
      document.querySelector('body').style.backgroundColor = 'black';
      document.querySelector('body').style.color = 'white';
      document.querySelector('#night_day').value = 'day';
    } else {
      document.querySelector('body').style.backgroundColor = 'white';
      document.querySelector('body').style.color = 'black';
      document.querySelector('#night_day').value = 'night';
    }
  ">
```