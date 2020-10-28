자바스크립트에 대해 더 잘 알아보쟈! 파이똥!

### Language Specification

JS를 관리하는 기술 운영위원회 인 TC39은 공식 사양을 관리하며 정기적으로 만나 회의를 하고 변경사항에 대하여 투표 후 표준 조직인 ECMA에 제출한다.  

ES2019는 1995년 JS가 창시된 이래 번호가 매겨진 10 번째 사양 / 개정 버전이다. ECMA에서 호스팅하는 사양의 공식 URL에서 "10.0"을 찾을 수 있다. 
https://www.ecma-international.org/ecma-262/10.0/  

TC39의 구성원은 다양하고, 5단계 과정을 걸쳐서 표준을 제시한다. Stage 0의 TC39 회원이 옹호하는 누군가 제안한 아이디어부터 4단계의 JS 개정에 반영 될 수 있다.  
https://tc39.es/process-document/  

자바스크립트를 웹에서 사용한 많은 시간으로 인해 웹 컨텐츠 손상을 우려해 대부분의 경우 사양에 정의 된 JS와 브라우저 기반 JS 엔진에서 실행되는 JS는 동일하지만, 고려해야 할 몇 가지 차이점이 있다. (예를들어, 함수를 제정했는데 이미 유명한 프레임워크에서 사용하고 있는 함수명일 경우!)  

주로 Node.js(fs.write()...) 와 Web API(fetch(), getCurrentLocation(), getUserMedia()...)에 따라 전역으로 정의되는 사용 함수가 차이가 있다.  

충격적 사실 <code>console.log()</code>는 JS에 의해 정의되지 않는다. 다만, JS 표준을 준수할 뿐이다.  
 
### Multi-paradigm languages

자바스크립트는 다중 패러다임 언어이다. (클라스 지향적 또는 함수형 스타일 코드를 작성 할 수 있다.)  

### 폴리필과 트랜스파일링 도구

> “we don’t break the web!” -TC39 members-

TC39 구성원들이 말한 것과 같이 자바스크립트는 이전과의 호환성을 깨지 않으려고 많이 노력한다. 실제 이전 버전과의 호환성을 제일 중시한다. 이런 문법적 차이를 보완해주는 도구가 트랜스파일링 도구이며 대표적으로 바벨이있다. 바벨을 사용하여 최신 문법을 호환성있는 이전 문법의 버전으로 바꿀 수 있다.  
https://babeljs.io/  

> 개발자는 깔끔하고 새로운 구문 양식을 작성하는 데 집중해야하며, 나머지 호환성 문제는 도구에 의존하자!

이전 환경에 있는 것처럼 최신 문법을 사용 할 수 있게 API 메서드에 대한 정의를 제공하는 패던을 `polyfill` 이라고 한다.  

그 예로,

```js
promise
.then()
.catch()
.finally()
```
 Promise 프로토타입인 finally 메소드는 ES2019의 요소이다. 이전 환경에 사용할 경우 오류가 나는데 다음과같이 polyfill 할 수 있다.

```js
if (!Promise.prototype.finally) { 
  Promise.prototype.finally = function f(fn){
    return this.then( 
      function t(v){
        return Promise.resolve( fn() ) 
          .then(function t(){
              return v; 
          });
      },
      function c(e){
        return Promise.resolve( fn() ) 
          .then(function t(){
            throw e; 
          });
        }
     );
  }; 
}
```
공식 폴리필인 ES-Shim의 polyfill-s/shims을 사용하자.  

### JS: is it an interpreted script or a compiled program?

역사적으로 스크립팅, interpreted 언어는 한줄 단위로 실행이 되어왔다. 모든 컴파일링 언어는 구문 분석 과정이 존재한다.  

자바스크립트는 구문 분석된 JS는 최적화된 (이진)형식으로 변환되고 해당 "코드"가 후속 적으로 실행된다. 다시 라인별 실행 모드로 돌아가지 않는다.  

__자바스크립트의 전체 흐름이다.__

1. 프로그램이 개발자의 편집기를 떠난 후에는 Babel에 의해 변환되고 Webpack에 의해 압축 된 다음 JS 엔진에 매우 다른 형태로 전달된다.
2. JS 엔진은 코드를 AST로 구문 분석한다.
3. 그런 다음 엔진은 해당 AST를 일종의 바이트로 변환한다.
이진 중간 표현(IR)인 코드는 최적화 JIT(Just-In-Time) 컴파일러에 의해 더욱 세분화/변환됩다.
4. 마지막으로 JS VM이 프로그램을 실행한다.

확실한 것은 JS가 컴파일되기 때문에 코드가 실행되기 전에 정적 오류(예 : 잘못된 구문)에 대한 알림을 받는다.  

### Web Assembly (WASM)

WASM은 프로그램을 한 번 컴파일하고 다양한 시스템 환경에서 실행할 수 있는 일종의 VM으로 발전하고 있다. 따라서 WASM은 웹 전용이 아니며 WASM도 JS가 아니다. 아이러니하게도 WASM은 JS 엔진에서 실행되지만, WASM은 정적 타이핑 정보에 크게 의존하기 때문에 JS 언어는 WASM 프로그램을 소싱하는 데 가장 적합하지 않은 언어 중 하나이다. TypeScript도 WASM으로 트랜스 파일링하기에는 적합하지 않다.  

### Strict mode

Strict mode는 단순한 제한으로 생각해서는 안되며, JS 엔진이 코드를 최적화하고 효율적으로 실행할 수 있도록 최선의 작업 방법을 안내하는 가이드로 간주해야한다. 또한 린터와 함께 팀 공동 작업에서 실수를 방지한다. Strict mode는 컴파일 모드의 에러를 감지한다. 

```js
"use strict";
```

또한 범위를 제한 할 수 있으나 두가지를 동시에 사용하면 위 엄격모드만 활성화 된다.

```js
function something() {
  "use strict";
// all this code will run in strict mode
}
```

Strict Mode를 기본 값으로 사용하자!