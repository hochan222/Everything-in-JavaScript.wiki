이제 우리는 this가 전적으로 call-site에 기반해서 바인딩 된다는 사실을 알았다.

## Call-site

this의 바인딩을 이해하려면 call-site(함수가 호출되는 코드의 위치)를 이해해야한다. call-site는 this가 무엇을 참조하고 있는가에 대한 답을 해줄 수 있다. 그러나 자바스크립트에서 특정 호출 패턴이 call-site를 숨길 수 있기 때문에 유심히 봐야한다.  

```js
function baz() {
    // call-stack is: `baz`
    // so, our call-site is in the global scope

    console.log( "baz" );
    bar(); // <-- call-site for `bar`
}

function bar() {
    // call-stack is: `baz` -> `bar`
    // so, our call-site is in `baz`

    console.log( "bar" );
    foo(); // <-- call-site for `foo`
}

function foo() {
    // call-stack is: `baz` -> `bar` -> `foo`
    // so, our call-site is in `bar`

    console.log( "foo" );
}

baz(); // <-- call-site for `baz`
```

## Nothing But Rules

call-site가 함수 실행중에 this가 어디를 가르키는가를 어떻게 결정하는가를 알아보자.  
4가지 규칙과 각각 경우에 적용되는 우선순위가 있다.  

### Default Binding

```js
function foo() {
	console.log( this.a );
}

var a = 2;

foo(); // 2
```

우선 ```var a = 2;```같이 전역선언된것은 global-object properties에 같은 이름으로 존재하는 것과 정확히 동치이다. 각각의 복사본이아니고 하나다.

기본 바인딩이 함수 호출에 적용되므로 ```foo()```함수 안의 this는 (global-object) 전역 객체를 가르킨다.  

```strict mode```일 경우 전역 객체는 적합하지 않아 ```undefined```로 설정된다.  

```js
function foo() {
	"use strict";

	console.log( this.a );
}

var a = 2;

foo(); // TypeError: `this` is `undefined`
```

## Implicit Binding

callsite가 context object를 가지고 있을 때다.(object와 관련될 때)

```js
function foo() {
	console.log( this.a );
}

var obj = {
	a: 2,
	foo: foo
};

obj.foo(); // 2
```

call-site는 obj context를 함수 참조를 결정하는데 사용한다. 그리고 call-site는 오직 가장 상단/마지막에있는 객체 속성참조 체인만 중요하다.  

```js
function foo() {
	console.log( this.a );
}

var obj2 = {
	a: 42,
	foo: foo
};

var obj1 = {
	a: 2,
	obj2: obj2
};

obj1.obj2.foo(); // 42
```

#### Implicitly Lost

