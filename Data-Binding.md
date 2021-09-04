####  데이터 바인딩(Data Binding)은 HTML 화면 요소를 뷰 인스턴스의 데이터와 연결하는 것을 의미함.<br>
##  주요 문법<br>
* {{ }} 문법<br>
* v-bind 속성<br>

***
### 뷰 반응성
```javascript
<div id="app">
    {{ message }}
</div>

<script>
 new Vue({
     el: '#app',
     data: {
         message: 'Hello Vue!'
     }
});
</script>
```
data 속성의 message 값이 바뀌면 뷰 반응성에 의해 화면이 자동으로 갱신됨.<br><br>
만약 뷰 데이터가 변경되어도 값을 바꾸고 싶지 않다면 아래와 같이 **v-once** 속성을 사용.
```javascript
<div id="app" v-once>
    {{ message }}
</div>
```
***
### v-bind
v-bind 는 아이디, 클래스, 스타일 등의 **HTML 속성(attributes)값**에 뷰 데이터 값을 연결할 때 사용하는 데이터 연결 방식임.<br>
```javascript
<p v-bind:id="idA">아이디 바인딩</p>
```
* 추가로 v-bind: 문법을 :로 간소화 할 수 있음.<br>
    -> **v-bind:id**와 **:id**는 같은 동작을 함.

<br>
***
### 디렉티브
뷰 디렉티브(Directive)란 HTML 태그 안에 v- 접두사를 가지는 모든 속성들을 의미함.
``` javascript
<a v-if="flag">두잇 Vue.js</a>
```

