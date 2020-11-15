용어 "lexical"는 컴파일의 첫 번째 단계 (어휘 분석/파싱)을 의미한다.

## Marbles, and Buckets, and Bubbles... Oh My!

<img src="https://user-images.githubusercontent.com/22424891/99192995-5eedae00-27b9-11eb-961c-2aef94575185.png" height="400px" />

각 범위는 상위 범위에 포함되며 컴파일 중에 결정된다.  

> 정확히는 studentID 매개변수는 파란색 범위에 포함되지 않는다. (하지만 우선 넘어가자! 뒤에 나옴)  

> id, name, log 는 변수가 아니고 속성이다.
  
JS 엔진은 변수 선언을 찾으면 소속된 범위를 질의한다. 변수/식별자에 대한 참조는 상위 범위에서는 가능하지만 하위 범위에서는 불가능하다.  
"shadows" scope에 속하지 않는 한 위 범위 규칙을 따른다.  

## A Conversation Among Friends

- Engine: JavaScript 프로그램의 시작부터 끝까지 컴파일 및 실행을 담당한다.
- Compiler: Engine의 친구 중 한 명으로 파싱 ​​및 코드 생성의 모든 더러운 작업을 처리한다.
- Scope Manager: 엔진의 또 다른 친구로 선언 된 모든 변수/식별자의 조회 목록을 수집하고 유지 관리하며 현재 실행중인 코드에 액세스 할 수있는 방법에 대한 일련의 규칙을 적용한다.

앞에서 본 다음 코드

```javascript
var students = [
  { id: 14, name: "Kyle" }, 
  { id: 73, name: "Suzy" }, 
  { id: 112, name: "Frank" }, 
  { id: 6, name: "Sarah" }
];

function getStudentName(studentID) { 
  for (let student of students) {
    if (student.id == studentID) { 
      return student.name;
    } 
  }
}

var nextStudent = getStudentName(73);

console.log(nextStudent);
// Suzy
```

에서 첫번째 명령문부터 보면, 우리는 하나의 선언문으로 보지만 Engine은 두 개의 별개의 작업으로 인식한다. 하나는 컴파일러가 컴파일 중에 처리하고 다른 하나는 엔진이 실행 중에 처리한다.  

컴파일러는 프로그램에서 가장 먼저 렉싱을 수행하여 토큰으로 분할 한 다음 트리(AST)로 구문 분석한다. 컴파일러가 코드를 생성하려면 더 많은 과정이있다. 다음은 컴파일러가 첫번째 구문을 처리하는 단계이다.

1. ```var student```를 만나면 컴파일러는 해당 특정 범위 버킷에 대해 students라는 변수가 이미 존재하는지 확인하기 위해 범위 관리자에게 요청한다. 존재 한다면 컴파일러는 이 선언을 무시하고 계속 진행한다. 그렇지 않으면 컴파일러는 (실행시) 스코프 관리자에게 해당 스코프 버킷에 학생이라는 새 변수를 생성하도록 요청하는 코드를 생성한다.
2. 그런 다음 컴파일러는 엔진이 나중에 실행할 코드를 생성하여 ```student = []``` 할당을 처리한다.

컴파일 과정에서 Scope Manager와 Compiler는 끊임없이 상호 작용하면서 코드를 생성한다.  

__Compiler__ : 안녕하세요, __Scope Manager (Global)__, students이라는 식별자에 대한 공식 선언을 찾았습니다. 들어 본 적이 있습니까?  
__(Global) Scope Manager__ : 아니요, 들어 본 적이 없어서 방금 만들었습니다.  
__Compiler__ : 안녕하세요, __Scope Manager__, getStudent-Name이라는 식별자에 대한 공식 선언을 찾았습니다. 들어 본 적이 있습니까?  
__(Global) Scope Manager__ : 아니요,하지만 방금 만들었습니다.  
__Compiler__ : Hey, ))Scope Manager__, getStudentName이 함수를 가리 키므로 새 범위 버킷이 필요합니다.  
__(Function) Scope Manager__ : 알겠습니다. 여기 범위 버킷이 있습니다.  
__Compiler__ : 안녕하세요, __Scope Manager (Function)__, studen-tID에 대한 공식 매개 변수 선언을 찾았습니다. 들어 본 적이 있습니까?  
...

그리고 런타임 과정에서는 Scope Manager와 Engine이 대화한다.


__(Global) Scope Manager__ : 네, 여기 변수가 있습니다.   
__Engine__ : Scope Manager, 목표물을 찾았습니다. students 참조를 찾았습니다, 들어 본 적이 있습니까?   
__(Global) Scope Manager__ : 예, 공식적으로 이 범위에 대해 선언되었으므로 여기에 있습니다.  
__Engine__ : 감사합니다. 저는 students들을 초기화하고 있습니다. 정의되어 사용할 준비가되었습니다.  
__Engine__ : 안녕하세요, __Scope Manager__ (Global), nextStudent의 대상 참조를 찾았습니다. 들어 본 적이 있습니까?  
__(Global) Scope Manager__ : 예,이 범위에 대해 공식적으로 선언되었으므로 여기에 있습니다.  
__Engine__ : 감사합니다. nextStudent를 undefined로 초기화하고 있으므로 사용할 준비가되었습니다.  
...

