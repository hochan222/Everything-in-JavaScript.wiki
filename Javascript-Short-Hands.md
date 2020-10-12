#### The Nullish Coalescing Operator

?? 연산자는 null 과 undefined 인지 확인하여 ||와 비슷한 동작을 한다.

```js
function myFn(variable1, variable2) {
  let var2 = variable2 ?? "default value"
  return variable1 + var2
}

myFn("this has", " no default value") //returns "this has no default value"
myFn("this has no") //returns "this has no default value"
myFn("this has no", 0) //returns "this has no 0"
```

```js
function myFn(variable1, variable2) {
  variable2 ??= "default value"
  return variable1 + variable2
}

myFn("this has", " no default value") //returns "this has no default value"
myFn("this has no") //returns "this has no default value"
myFn("this has no", 0) //returns "this has no 0"
```

- - -

#### The double bitwise NOT operator

같은 값에 두 번 사용하면 Math.floor 와 같은 결과를 얻습니다.

```js
let  x  =  3.8
let  y  = ~ x  // 이것은 x를-(3 + 1)로 바꿉니다. 기억하세요, 숫자는 정수로 바뀝니다
let  z  = ~ y  // 이것은 y (-4)를-(-4 + 1) (3)로 바꿉니다.

// 따라서 다음을 수행 할 수 있습니다.

let  flooredX  = ~~ x  // 위의 두 단계를 동시에 수행합니다.
```

- - -

#### Object property assignment

```js
let name:string = "Fernando";
let age:number = 36;
let id:number = 1;

type User = {
  name: string,
  age: number,
  id: number
}

//Old way
let myUser: User = {
  name: name,
  age: age,
  id: id
}

//new way
let myNewUser: User = {
  name,
  age,
  id
}
```