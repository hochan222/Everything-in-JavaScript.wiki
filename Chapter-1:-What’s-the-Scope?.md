JS Engine은 프로그램이 시작하기 전에 어떻게 동작할까..?

## Compiled vs. Interpreted

Code compilation은 우리의 코드를 컴퓨터가 이해할 수 있는 instruction 목록으로 변환하는 일련의 단계이다.  

Interpretation은 프로그램을 기계가 이해할 수있는 명령어로 변환한다는 점에서 컴파일과 유사한 작업을 수행하지만, 처리 모델이 다르다. 한 번에 컴파일되는 프로그램과는 달리 소스 코드는 한 줄 씩 변환된다. 각 행 또는 명령문은 소스 코드의 다음 행 처리를 즉시 진행하기 전에 실행된다.  

<img src="https://user-images.githubusercontent.com/22424891/99183379-a0149c80-277e-11eb-9f87-c14c466a3c0e.png" height="300px" />

현대의 JS 엔진은 실제로 JS 프로그램을 처리 할 때 compilation과 interpretation의 다양한 변형을 사용합니다.  

## Compiling Code

JS가 컴파일되는지 안되는지가 왜 중요할까?  
=> Scope는 주로 컴파일 중에 결정되므로 compilation과 interpretation이 어떻게 관련되는지 이해하는 것이 중요하다.  

고전적인 컴파일러 이론에서 프로그램은 다음과 같은 세 가지 기본 단계에서 컴파일러에 의해 처리된다.  

1. __Tokenizing/Lexing__
  - 문자열을 token이라고 불리는 의미있는 덩어리로 나누는 작업이다. (예를 들어, `var a = 2;`는 `var, a, =, 2, ;`로 나뉜다. 공백은 token에서 의미있던 없건 간에 처리되지 않는다. (Tokenizing과 Lexing의 차이는 보통 미묘하고 학문적이지만, stateless와 stateful에 있다.)
2. __Parsing__
  - token의 stream (array)을 가져와서 프로그램의 문법적 구조로 나타내주는 트리를 만드는데 이것을 AST(추상 구문 트리)라고 한다. (`var a = 2;` 에서 가장 상위 node는 VariableDeclaration (설명: var)으로 시작하고 그 하위 node는 Identifier (설명: a) 그 하위는 NumericLiteral(설명 2)를 갖는 AssignmentExpression(설명 =) 가있다.)
3. __Code Generation__
  - AST를 가져와서 실행 가능한 코드로 만들어 준다. JS 엔진은 `var a = 2`에 대해 AST를 사용하고 이를 기계의 instructions로 변환하여 실제 변수를 생성하여 저장한다.(메모리 예약 포함)

[Looking for a clear definition of what a “tokenizer”, “parser” and “lexers” are and how they are related to each other and used?
](https://stackoverflow.com/questions/380455/looking-for-a-clear-definition-of-what-a-tokenizer-parser-and-lexers-are)  
> A tokenizer breaks a stream of text into tokens, usually by looking for whitespace (tabs, spaces, new lines).  
>A lexer is basically a tokenizer, but it usually attaches extra context to the tokens -- this token is a number, that token is a string literal, this other token is an equality operator.  
>A parser takes the stream of tokens from the lexer and turns it into an abstract syntax tree representing the (usually) program represented by the original text.  

JS 엔진은 이 세 단계보다 훨씬 더 복잡하다.구문 분석 및 코드 생성 과정에서 실행 성능을 최적화하는 단계가 있다.(중복된 요소를 축소한다던가...) 코드는 실행이 진행되는 동안 다시 컴파일되고 다시 최적화 될 수도 있다.  

JS 엔진은 작업과 최적화를 수행 할 시간이 충분하지 않는데 JS 컴파일은 다른 언어와 마찬가지로 빌드 단계에서 미리 발생하지 않기 때문이다.  
일반적으로 코드가 실행되기 직전에 마이크로 초 내에 발생해야한다. 이러한 제약 조건에서 가장 빠른 성능을 보장하기 위해 JS 엔진은 모든 종류의 트릭을 사용한다. (JIT 같이 컴파일을 지연시키는게 있다.)  

## Required: Two Phases

자바스크립트 프로그램 처리 과정을 두 단계로 나누면, 파싱과 컴파일이 먼저 일어나고 실행된다는 것이다. JS 명세는 ```compliation```가 명세돼있지는 않지만 본질적으로는 컴파일 후 실행된다. 이는 syntax errors, early errors와 hoisting으로 알 수 있다.  

## Syntax Errors from the Start

```javascript
var greeting = "Hello"; 

console.log(greeting);
greeting = ."Hi";
// SyntaxError: unexpected token .
```
다음 코드가 있다. 이 프로그램은 출력을 만들지 않는다. JS가 한줄 씩 하향식으로 출력되는 경우 구문 오류가 발생하기 전에 ```Hello```가 출력돼야하는데, 그렇지 않는다. 첫번째, 두번째 줄을 실행한 다음에 세번째 줄의 구문 오류를 알 수 있는 유일한 방법은 JS가 프로그램을 실행하기전에 전체 구문 분석을 하는 것이다.  

## Early Errors

