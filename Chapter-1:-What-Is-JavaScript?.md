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

자바스크립트는 다중 패러다임 언어이다. (클라스형 함수형 둘다있음)
