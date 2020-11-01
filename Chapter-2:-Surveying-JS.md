## Each File is a Program

JS에서 .js로 나눠진 파일들은 자체 별도 프로그램이다. JS는 파일을 프로그램으로 취급하기 때문에 한 파일이 실패 할 수 있으며 (파싱 / 컴파일 또는 실행 중에) 반드시 다음 파일이 처리되는 것을 막지는 않는다.  
상태를 공유하고 "global scope"를 통해 이 전역 범위 네임 스페이스에서 함께 혼합되어 여러 독립형 .js 파일들이 단일 프로그램으로 런타임에 전체로 작동한다.  

ES6 이후 JS는 일반적인 독립형 JS 프로그램 형식 외에도 모듈 형식도 지원한다. 모듈도 파일 기반이다. 

## Values

값은 데이터이며 프로그램이 상태를 유지하는 방법이다. JS에서 값은 primitive와 object 두 가지 형태로 제공됩니다.  

```js
1. console.log("name: ${ firstName }."); // name ${ firstName }.
2. console.log('name: ${ firstName }.'); // name ${ firstName }.
3. console.log(`name: ${ firstName }.`); // name holee.
```
3번째 방식이 interpolation(보간) 방식이다. 리터럴 문자열 문법을 없애므로 필요할 때만 사용하자.

__Primitive types__  

Javascript에서 기본으로 사용되는 자료형을 말한다. 그 종류로는 Boolean, Null, Undefined, Number, String, Symbol 이 있다.  

Null 이란 어떤 값이 의도적으로 비어있다는 것을 의미한다. 변수 값이 null로 정의는 되었으나, 그 값이 존재하지 않는다고 생각하면 된다.  
반면, Undefined는 변수로 정의되었으나, 어떠한 값을 할당받지 않은 상태임을 의미한다.  

```js
let sample;
console.log(sample); // undefined
sample = null;
console.log(sample); // null
```

__Arrays And Objects__  


