## Global Unshadowing Trick

```javascript
var studentName = "Suzy";
function printStudent(studentName) { 
  console.log(studentName); 
  console.log(window.studentName);
}
printStudent("Frank");
// "Frank"
// "Suzy"
```

```javascript
var one = 1;
let notOne = 2; 
const notTwo = 3; 
class notThree {}

console.log(window.one);      // 1
console.log(window.notOne);   // undefined
console.log(window.notTwo);   // undefined
console.log(window.notThree); // undefined
45
```

## Copying Is Not Accessing

```js
var special = 42;
function lookingFor(special) { 
    var another = {
        special: special
    };

    function keepLooking() {
        var special = 3.141592;
        console.log(special); 
        console.log(another.special); // Ooo, tricky! 
        console.log(window.special);
    }
    keepLooking();
}

lookingFor(112358132134); 
// 3.141592
// 112358132134
// 42
```

## Illegal Shadowing

let(내부 범위)은 항상 외부 범위의 var를 섀도잉 할 수 있다. var(내부 범위)는 사이에 함수 경계가있는 경우에만 외부 범위의 let을 섀도잉 할 수 있다.

## Function Name Scope

```js

var askQuestion = function ofTheTeacher() { 
  console.log(ofTheTeacher);
};

askQuestion();
// function ofTheTeacher()...

console.log(ofTheTeacher);
// ReferenceError: ofTheTeacher is not defined
```

ofTheTeacher는 외부가 아닌 함수 내부에서 선언 될뿐만 아니라 읽기 전용으로도 정의된다.

```js
var askQuestion = function ofTheTeacher() { 
  "use strict";
  ofTheTeacher = 42; // TypeError

  //..
};

askQuestion();
// TypeError
```

## Arrow Functions

1. 화살표 함수는 익명 함수로만 사용할 수 있다. ( **O** / X )

    > Arrow functions are lexically anonymous, meaning they have no directly related identifier that references the function. **p.53** 
