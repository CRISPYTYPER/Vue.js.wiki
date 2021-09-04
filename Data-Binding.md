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


***
### 디렉티브
뷰 디렉티브(Directive)란 HTML 태그 안에 v- 접두사를 가지는 모든 속성들을 의미함.
``` javascript
<a v-if="flag">두잇 Vue.js</a>
```
#### 동적인 웹 앱을 구현할 때 자주 사용하는 주요 디렉티브들
> * __v-if__ : 지정한 뷰 데이터 값의 참, 거짓 여부에 따라 해당 HTML 태그를 화면에 표시하거나 표시하지 않습니다.<br>
> * __v-for__ : 지정한 뷰 데이터의 개수만큼 해당 HTML 태그를 반복 출력합니다.<br>
> * __v-show__ : v-if와 유사하게 데이터의 진위 여부에 따라 해당 HTML 태그를 화면에 표시하거나 표시하지 않습니다.<br>
>    다만, v-if는 해당 태그를 완전히 삭제하지만 v-show는 css효과만 display:none;으로 주어 실제 태그는 남아 있고, 화면 상으로만 보이지 않습니다.<br>
> * __v-bind__ : HTML 태그의 기본 속성과 뷰 데이터 속성을 연결합니다.<br>
> * __v-on__ : 화면 요소의 이벤트를 감지하여 처리할 때 사용합니다.<br>
>    예를 들어, v-on:click은 해당 태그의 클릭 이벤트를 감지하여 특정 메서드를 실행할 수 있습니다.<br>
> * __v-model__ : 폼(form)에서 주로 사용되는 속성입니다. 폼에 입력한 값을 뷰 인스턴스의 데이터와 즉시 동기화 합니다.<br>
>    화면에 입력된 값을 저장하여 서버에 보내거나 watch와 같은 고급 속성을 이용하여 추가 로직을 수행할 수 있습니다.<br>
>    **\<input\>, \<select\>, \<textarea\>** 태그에만 사용할 수 있습니다.<br>

*** 
### 고급 템플릿 기법
#### computed 속성
computed속성 : 데이터 연산들을 정의하는 영역
#### computed 속성의 장점
1. data 속성 값의 변화에 따라 자동으로 다시 연산함.
2. 캐싱 - 미리 연산한 결과를 가지고 있다가 화면에 결과만 표시해줌.(동일한 연산 반복 X)
#### computed 속성과 methods 속성의 차이점
* methods 속성은 호출할 때만 해당 로직이 수행됨 (수동적)
* computed 속성은 대상 데이터의 값이 변경되면 자동적으로 수행됨 (능동적)


