Chapter 3: Objects

this 바인딩에서 그 중심엔 객체가 있었다. 객체란 무엇인가 알아보자.  

## Syntax

객체는 두가지 형태로 제공된다. (리터럴, 생성된 폼)  

#### literal syntax
```js
var myObj = {
	key: value
	// ...
};
```

#### constructed form
```js
var myObj = new Object();
myObj.key = value;
```

두 가지 방식은 확실하게 동일한 객체를 생성한다. 유일한 차이점은 리터럴은 초기화시 키, 값으로 한번에 해줄 수 있지만 constructed form은 하나하나 추가해주어야한다.  

## Type

객체는 JS에서 6가지 primitive value중 하나다.  

- ```string```
- ```number```
- ```boolean```
- ```null```
- ```undefined```
- ```object```

primitive value는 그 자체가 object는 아니다. null같은 경우 언어적 실수로 typeof를 출력하면 object가 나오지만 객체는 아니다.  

__자바스크립트의 모든것은 객체라는 말은 잘못된 서술이다.__

반면, complex primitives라고 불라는 sub-type 객체들이 있다.  

함수는 객체의 하위 유형이다. ("callable object") 함수는 호출 가능한 동작이 연결됐을 뿐 일반 객체일 뿐이므로 "first class"라고 한다.  

배열 역시 추가 동작이있는 객체이다. 배열의 내부 구조는 객체보다 약간 더 구조화 돼있다.  

### Built-in Objects

일반적으로 내장 객체라고 하는 object sub-types들이 있다.

- ```String```
- ```String```
- ```String```
- ```String```
- ```String```
- ```String```
- ```String```
- ```String```