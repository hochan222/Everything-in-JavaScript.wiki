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
- ```Number```
- ```Boolean```
- ```Object```
- ```Function```
- ```Array```
- ```Date```
- ```RegExp```
- ```Error```

다른 언어로 미뤄봤을 때 이것들은 예를들어 String class로 보일 수 있지만 JS에서는 그냥 함수일 뿐이다.  

```js
var strPrimitive = "I am a string";
typeof strPrimitive;			        // "string"
strPrimitive instanceof String;		        // false

var strObject = new String( "I am a string" );
typeof strObject; 			        // "object"
strObject instanceof String;		        // true

// inspect the object sub-type
Object.prototype.toString.call( strObject );	// [object String]
```

strPrimitive는 객체가 아니고 기본 리터럴이다.  
길이 확인, 개별 문자 접근등과 같은 작업을 수행하려면 String 객체가 필요하다.  

운좋게도 JS는 string primitive value를 String 객체로 강제 형변환을 시켜준다. JS 커뮤니티에서도 String 객체를 명시적으로 생성하는 것보다는 리터럴을 사용하는것을 강력하게 추천한다.  

```js
var strPrimitive = "I am a string";

console.log( strPrimitive.length );		// 13
console.log( strPrimitive.charAt( 3 ) );	// "m"
```

엔진이 자동으로 형변환 해준다!

42.359.toFixed(2)도 같은 경우이며 Boolean도 마찬가지이다.  

null, undefined는 객체 래퍼는 없고 기본 값만 있다. 반면에, 날짜 폼은 리터럴이 없으므로 객체 형식으로만 만들 수 있다.  

Object, Array, Function, RegExp는 모두 사용 형식과는 관련없이 모두 객체이다.  

## Contents

객체의 값들은 properties라 부르는 locations에 저장이된다.  

엔진 구현마다 다 다를수 있지만 일반적으로 컨테이너에 저장되는 것들은 객체 저장 위치의 포인터들인 property 이름들이다.  

```js
var myObject = {
	a: 2
};

myObject.a;		// 2

myObject["a"];	// 2
```

myObject에서 location a에 접근하기 위해 ```.```, ```[]``` 연산자를 사용한다. ```.a```문법은 흔히 프로퍼티에 접근하기 위해 사용하고, ```["a"]문법은 "key"에 접근하기 위해 사용된다. 사실 둘다 동일하다.  

```js
var wantA = true;
var myObject = {
	a: 2
};

var idx;

if (wantA) {
	idx = "a";
}

// later

console.log( myObject[idx] ); // 2
```

객체에서 속성의 이름은 항상 문자열이다. 만약 다른 값을 사용하면 문자열로 변환된다.  

```js
var myObject = { };

myObject[true] = "foo";
myObject[3] = "bar";
myObject[myObject] = "baz";

myObject["true"];		// "foo"
myObject["3"];			// "bar"
myObject["[object Object]"];	// "baz"
```

### Computed Property Names

