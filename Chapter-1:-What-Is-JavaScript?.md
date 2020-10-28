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


