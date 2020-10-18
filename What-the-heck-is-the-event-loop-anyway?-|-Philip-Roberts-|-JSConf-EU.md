[동영상 보기](https://youtu.be/8aGhZQkoFbQ)  

### How does JavaScript even work?

> v8?? chrome runtime??? 들어는 봤지만 자세히는 모른다.

그리고 또 물어본다.

#### What is Javascript?

A single-threaded, non-blocking, asynchronous, concurrent language.
It have call stack, an event loop, a callback queue some other apis and stuff.

라고 수도 없이 들어봤지만 여전히 그 의미를 정확히 모른다.

V8을 clone해서 찾아보았더니 setTimeout 이나 DOM, HTTP Request를 관리하는 코드들을 찾아 볼 수 없었다.

다음은 간략화된 Javascript Runtime 구조이다.

<img src="https://user-images.githubusercontent.com/22424891/96359296-43589e80-114c-11eb-9f94-f8c790272be1.png" height="350px"/>
 
자바스크립트는 싱글 쓰레드 프로그래밍 언어이다. 싱글 쓰레드 런타임을 가지고 있다는 뜻인데, 결국 한번에 하나의 싱글 콜 스택만 가질 수 있음을 의미한다. (== 하나의 프로그램은 동시에 하나의 코드만 실행 할 수 있다.)  

<img src="https://user-images.githubusercontent.com/22424891/96359366-1953ac00-114d-11eb-8d11-4432e722413e.png" height="400px"/>

Call Stack은 자료구조로 실행되는 순서를 기억하고 있다. 그리고 스택의 가장 위쪽에서 해당 함수를 꺼내게 되는데 이게 콜 스택이 하는 일의 전부이다.  

이 코드를 실행하면  
1. 실행되는 코드 자체를 의미하는 main 함수를 스택에 집어 넣게 된다.
2. 함수를 정의하게 된다.
3. 마지막에 printSquare(4)를 만나고 함수 호출이니, 스택에 함수를 추가한다.

<img src="https://user-images.githubusercontent.com/22424891/96359416-abf44b00-114d-11eb-8113-a580c20052b5.png" height="400px"/>

4. 호출되는 함수들을 stack에 넣고 무엇인가 return 할 때마다 스택 맨위에있는것을 꺼내게 된다.
5. printSquare는 return이 없지만 암묵적으로 return 한다.

<img src="https://user-images.githubusercontent.com/22424891/96359469-2a50ed00-114e-11eb-95b5-6e99df1210b9.png" height="400px"/>

만약 위의 경우 에러가 난다면 크롬 개발자 도구에서 스택의 꼬리를 물면서 Ooops!를 표시할 것이다.