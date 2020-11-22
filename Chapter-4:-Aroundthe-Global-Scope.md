## Why Global Scope?

[Execution Context in JS](http://mohwa.github.io/blog/javascript/2015/10/13/execution-context-inJS/)  

JS 엔진이 single runtime context에서 어떻게 합쳐질까? Browser-executed applications에서 3가지 방법이 있다.  

1. ES 모듈을 직접 사용하는 경우 파일들은 JS enviroment에 개별적으로 불러와지고, 각 모듈은 접근해야하는 다른 모듈에 대한 참조를 가져온다.
2. 빌드 프로세스에서 번 들러를 사용하는 경우 일반적으로 모든 파일이 브라우저와 JS 엔진에 전달되기 전에 함께 연결되어 하나의 큰 파일 만 처리된다.
3. 만약 어느것도 아니면 global scope가 그 역할을 한다.

#### module.js
```js
var moduleOne = (function one(){ 
  // ..
})();

var moduleTwo = (function two(){
  // ..

  function callModuleOne() { 
    moduleOne.someMethod();
  }

  // ..
})();
```

이거랑 밑에 별도의 두 파일이랑 똑같이 전역으로 처리된다.  

#### moduleOne.js
```js
var moduleOne = (function one(){ 
  // ..
})();
```

#### moduleTwo.js
```js
var moduleTwo = (function two(){
  // ..

  function callModuleOne() { 
    moduleOne.someMethod();
  }

  // ..
})();
```

브라우저 환경에서 개별적으로 불러와지는 경우 전역 변수가 유일한 공유 리소스이다.  

전역범위는 그외에도 다음과 같은 역할을 수행한다.

- built-ins 제공
  - primitives: undefined, null, Infinity, NaN
  - natives: Date(), Object(), String(), etc.
  - global functions: eval(), parseInt(), etc.
  - namespaces: Math, Atomics, JSON
  - friends of JS: Intl, WebAssembly
- JS 엔진을 호스팅하는 환경에서 그것의 built-ins 제공
  - console (and its methods)
  - the DOM (window, document, etc)
  - timers (setTimeout(..), etc)
  - web platform APIs: navigator, history, geolocation, WebRTC, etc.

> Node도 전역으로 여러가지를 제공하지만 require(), __dirname, module, URL(등등)들은 기술적으로 global scope에 있지 않는다.  

# Where Exactly is this Global Scope?

global scope는 항상 최상단 scope(파일의 가장 바깥쪽 부분) 일까..? JS environment에 따라 다르게 처리할 수 도 있다.  

## Browser “Window”
