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