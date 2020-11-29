지금까지 변수와 Scope에 대해 알아보았다. 기초를 쌓았으니 조금 더 큰 범위인 프로그램 전체 관점과 범위에서 보자! 다양한 로직에서 변수에대한 Scope 제한이 필요한 이유를 알아보자.  

## Least Exposure

함수가 자기 자신의 Scope를 가지는건 이해된다. 하지만 Scope를 생성하기위해 block이 필요한 이유는 무엇인가?  

소프트웨어 엔지니어링은 일반적으로 소프트웨어 보안에 적용되는 "최소 권한의 원칙"(POLP)이라고하는 기본 원칙을 명확히 한다. 그리고 현재 논의에 적용되는 이 원칙의 변형은 일반적으로 "Least Exposure"(POLE)로 표시된다.  

POLP는 소프트웨어 아키텍처에 대한 방어 태세를 표현한다. 시스템 구성 요소는 최소한의 권한, 최소한의 액세스, 최소한의 노출로 작동하도록 설계되어야한다. 각 부분이 최소한으로 필요한 기능으로 연결되면 한 부분의 손상이나 실패가 나머지 시스템에 미치는 영향을 최소화하기 때문에 보안 관점에서 전체 시스템이 더 강력해지기 때문이다.  

POLP가 시스템 수준 구성 요소 설계에 대한것이라면, POLE Exposure variant은 더 낮은 수준에 초점을 맞춘 것이다.  

왜 프로그램에서 전역 변수 선언을 하면 안될까? 이유에 대해 생각할 필요가 있다. 다음 세가지 문제가 있다.  

- __Naming Collisions__
  - 식별자가 전역으로 선언 될 경우 겹칠 가능성이있고 버그의 가능성을 증가시킬 수 있다.
- __Unexpected Behavior__
  - 다른 개발자가 의도하지 않은 방향으로 사용할 수 있으므로 예상치 못한 동작이 일어날 수 있다.
- __Unintended Dependency__
  - 지금 당장은 문제가 없지만 나중에 다른 개발자들이 리팩토링할 때 함부로 건드릴 수 가 없다. 코드 복잡도가 커진다.

변수/함수 범위 지정에 적용되는 POLE은 기본적으로 필요한 최소값만 노출하고 나머지는 가능한 한 비공개로 유지한다.  

```js
function diff(x,y) { 

  if (x > y) {
    let tmp = x; 
    x = y;
    y = tmp;
  }

  return y - x; 
}

diff(3,7);      // 4
diff(7,5);      // 2
```

POLE 원칙에 따르면 가장 가능한 범위 내부에 숨겨져야 한다. 그래서 tmp는 if문 scope안에서 let으로 선언 됐다.  

## Hiding in Plain (Function) Scope

```js
var cache = {};

function factorial(x) { 
  if (x < 2) 
    return 1; 

  if (!(x in cache)) {
    cache[x] = x * factorial(x - 1); 
  }

  return cache[x]; 
}

factorial(6);
// 720

cache;
// {
// "2": 2,
// "3": 6,
// "4": 24,
// "5": 120,
//     "6": 720
// }

factorial(7);
// 5040
```

팩토리얼 함수이다. dp사용을 위해 cache를 전역으로 설정했다. 아래 코드로 우리는 함수 scope로 제한하는 것이 왜 필요한지를 알 수 있다.  

```js
// outer/global scope

function hideTheCache() {
  // "middle scope", where we hide `cache` 
  var cache = {};

  return factorial;
    
  // **********************

  function factorial(x) { 
    // inner scope
    if (x < 2) return 1; 
    if (!(x in cache)) {
      cache[x] = x * factorial(x - 1); 
    }
    return cache[x]; 
  }
}

var factorial = hideTheCache();

factorial(6);
// 720

factorial(7);
// 5040
```

변수를 숨기기 위한 목적으로만 사용되는 함수는 새 함수를 정의하는 대신 함수 표현식을 사용하는 것이 더 나은 해결책 일 수 있다.  

```js
var factorial = (function hideTheCache() { 
  var cache = {};

  function factorial(x) { 
    if (x < 2) return 1; 
    if (!(x in cache)) {
      cache[x] = x * factorial(x - 1); 
    }
    return cache[x]; 
  }

  return factorial; 
})();

factorial(6);
// 720

factorial(7);
// 5040
```

와... 생각도 못했다. 깔끔하네...

## Invoking Function Expressions Immediately

__즉시 실행 함수 표현(IIFE, Immediately Invoked Function Expression)__

```js
// outer scope

(function(){
// inner hidden scope
})();

// more outer scope
```

단, 화살표, 비화살표 함수에 따라 this 바인딩 변경등 return, this, break, continue가 있는 경우 원하는 동작이 이뤄지지 않을 수 있으니 이 경우 조심하거나 쓰지 않는것을 추천한다.  

## Scoping with Blocks

모든 {..} 중괄호 쌍이 block을 생성하는 것은 아니다. let과 const가 있어야 block이 생성된다.  

- 객체 리터럴은 {..} 중괄호 쌍을 사용하여 키-값 목록을 구분하지만 이러한 객체 값은 block이 아니다.
- 클래스는 본문에 {..} 중괄호를 사용하지만 이것은 block이나 scope가 아니다.
- 함수는 본문 주위에 {..}를 사용하지만 기술적으로는 block이 아니다. 함수 본문에 대한 단일 문이다. 그러나 function scope이다.
- switch 문의 {..} 중괄호 쌍은 block/scope를 정의하지 않는다.

명시 적 독립형 {..} 블록은 항상 유효한 JS 구문 이었지만 ES6의 let/const 이전에는 범위가 될 수 없었다.  

블록 범위 지정을 지원하는 대부분의 언어에서 명시 적 블록 범위는 하나 또는 몇 개의 변수에 대해 좁은 범위 조각을 만드는 데 매우 일반적인 패턴이다. 따라서 POLE 원칙에 따라 JS에서도 더 널리 퍼진이 패턴을 수용해야한다. (명시적) 블록 범위 지정을 사용하여 식별자 노출을 가능한 최소한으로 줄이자.  

```js
if (somethingHappened) {
  // this is a block, but not a scope

  {
    // this is both a block and an
    // explicit scope
    let msg = somethingHappened.message(); 
    notifyOthers(msg);
  }

  // ..

  recoverFromSomething();
}
```

__명시적 블록 범위가 있는 또 다른 예:__

```js
function getNextMonthStart(dateStr) { 
  var nextMonth, year;
  {
    let curMonth;
    [ , year, curMonth ] = dateStr.match( 
            /(\d{4})-(\d{2})-\d{2}/
        ) || [];
    nextMonth = (Number(curMonth) % 12) + 1;
  }

  if (nextMonth == 1) { 
    year++;
  }

  return `${ year }-${ 
            String(nextMonth).padStart(2,"0")
       }-01`;
}

getNextMonthStart("2019-12-25"); // 2020-01-01
```

위에 curMonth는 다음 부분밖에 사용하지 않았기때문에 명시적으로 범위를 좁혀주었다.  
POLE 원칙의 이점은 기본적으로 범위 노출을 최소화하려는 마음가짐을 습관으로 채택 할 때 가장 잘 달성된다. 프로그램이 확장됨에 따라 이 원칙의 이점은 많이질 것이다.  

## var and let

