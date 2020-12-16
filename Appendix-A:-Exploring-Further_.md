## Implied Scopes

범위는 때때로 명확하지 않은 장소에서 생성된다. 실제로 이러한 묵시적 범위는 프로그램 동작에 자주 영향을 주지않지만 이러한 문제가 발생하고 있음을 아는 것은 여전히 ​​유용하다.  

• Parameter scope  
• Function name scope  

### Parameter Scope

```js
// outer/global scope: RED(1)
function getStudentName(studentID) { 
    // function scope: BLUE(2)
    // ..
}
```

함수의 파라미터와 함수의 지역 변수 범위가 같다고 인식되지만 항상 참은 아니다. 단순 매개변수는 지역 변수 범위와 같을 수 있지만, 단순 매개변수가 아닌 초기화 값을 포함하거나 `...`등이 있으면 다르다.  

```js

// outer/global scope: RED(1)
function getStudentName(/*BLUE(2)*/ studentID = 0) { 
    // function scope: GREEN(3)
    // ..
}
```

매개변수 범위는 자체 범위를 갖고 함수의 범위는 매개변수 범위를 포함한 중첩 범위를 갖는다.  

```js
function getStudentName(studentID = maxID, maxID) { 
    // ..
}
```

위와 같은 함수는 TDZ 오류가 발생한다. maxID는 선언은 됐지만 초기화가 되지 않았기 때문이다. studentID = maxID에서 maxID는 선언과 초기화 둘다 되어있어야 한다.

```js
function getStudentName(maxID, studentID = maxID) { 
    // ..
}
```

순서를 바꾸면 오류가 사라진다.  

매개변수 안에 함수 표현식이 있을 경우 더 복잡해진다. 자체 클로저를 만든다.  

```js
function whatsTheDealHere(id, defaultID = () => id) { 
    id = 5;
    console.log( defaultID() ); 
}

whatsTheDealHere(3);
// 5
```

함수 표현식이 끝난다음 id = 5가 재할당 된 것을 볼 수 있다.

```js
function whatsTheDealHere(id, defaultID = () => id) { 
    var id = 5;
    console.log( defaultID() ); 
}

whatsTheDealHere(3);
// 3
```
id 가 var id = 5로 인해 섀도잉이 일어나고 있는 것을 볼 수 있고, 다른 범위를 형성하는 것을 볼 수 있다.  

다음은 더 이상해진다.

```js
function whatsTheDealHere(id, defaultID = () => id) { 
    var id;
    console.log(`local variable 'id': ${ id }`); 
    console.log(`parameter 'id' (closure): ${ defaultID() }` );
    console.log("reassigning 'id' to 5"); 

    id = 5;
    console.log(`local variable 'id': ${ id }`); 
    console.log(`parameter 'id' (closure): ${ defaultID() }` );
}

whatsTheDealHere(3);

// local variable 'id': 3 <--- ????? // parameter 'id' (closure): 3
// reassigning 'id' to 5
// local variable 'id': 5
// parameter 'id' (closure): 3
```

섀도잉 변수는 보통 undefined로 초기화 되는데 왜.. local variable 'id': 3가 나왔을까..  
호환 이유로 자바스크립트 스펙에서는 id를 undefined로 초기화하지 않는다. 대신 parameter 값으로 초기화 한다. 그리고 두 id는 독립된 범위를 형성한다.  

5가 할당된 이후에는 매개변수는 id는 3의 값을 지역 변수는 id는 5의 값을 갖는다.

따라서, 우리는 조심할 필요가 있다. 파라미터를 지역 변수로 섀도잉 하지말자.  

### Function Name Scope
함수 표현식의 이름 식별자는 외부 및 내부 기본 함수 범위 사이에 중첩 된 범위를 포함하는 암시적 범위에 있다.  
```js
var askQuestion = function ofTheTeacher(){
    // why is this not a duplicate declaration error? 
    let ofTheTeacher = "Confused, yet?";
};
```
let은 재선언을 허용하지 않는다. 이로써 둘은 다른 범위에 있는것을 알 수 있다. 따라서 