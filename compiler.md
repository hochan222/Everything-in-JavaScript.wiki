### 컴파일 단계 완벽하게 이해하는가?
​
`전처리기`, `컴파일러`, `링커` 각각은 무엇이고 어떠한 흐름과 규칙으로 동작하는지 알아보자!!  
​
컴파일 과정 흐름도

<img src="https://user-images.githubusercontent.com/22424891/100708353-79499d80-33ef-11eb-997c-9a485d77100b.png" height="500px" />
<img src="https://user-images.githubusercontent.com/22424891/100708366-823a6f00-33ef-11eb-8d3a-c6a79a572ca2.png" height="300px" />
​
##### 컴파일/ 링크 개념 설명
​
> [컴파일/링크 개념1](https://kldp.org/node/71570)
​
##### 컴파일러 옵션 모음집
​
> [컴파일러 옵션](https://jangpd007.tistory.com/220)
​
##### 전처리기는 뭐지?
> 전처리기는 프로그램을 컴파일할 때 컴파일 직전에 실행되는 별도의 프로그램이다.
> 전처리기가 실행되면 각 코드파일에서 지시자(derectives)를 찾는다 지시자는 : #으로 시작해서 줄바꿈으로 끝나는 코드다.
>
> [전처리기](https://boycoding.tistory.com/145)
>
> [전처리기 #include "" 와 <>의 차이 ](https://m.blog.naver.com/tipsware/221344850696)
>
> [전처리 지시자와 분할컴파일](https://skyil.tistory.com/19)
>
> [표준함수를 위한 헤더파일과 소스파일은 어디있을까? ](https://blog.naver.com/tipsware/221275585536)
​
##### 선언과 정의의 차이점
​
> [선언과 정의](https://boycoding.tistory.com/143?category=1006674)
​
##### 링커란? 링킹이란?
> [링커란? 컴파일 과정,목적파일,빌드](https://jhnyang.tistory.com/40)
>
> 링킹 과정 도식화
>
> ![링커](img/linker.png)
​
##### 라이브러리의 명명법
​
​
> [정적라이브러리는 꼭 lib{Name}.확장자 로 명명해야하나요? ](https://stackoverrun.com/ko/q/1649677)
​
---
### Makefile 뽀사보자
메이크파일 개어렵당!!
​
[메이크파일 메뉴얼](http://korea.gnu.org/manual/4check/make-3.77/ko/make_9.html)
[메이크파일 모든옵션 테이블](http://korea.gnu.org/manual/4check/make-3.77/ko/make_9.html#SEC88)
[메이크파일 재귀적 사용](http://korea.gnu.org/manual/4check/make-3.77/ko/make_5.html#SEC49)  
​[Makefile](https://wiki.kldp.org/KoreanDoc/html/GNU-Make/GNU-Make.html#toc4)  

##### 메이크파일 와일드카드 사용법
​
> [와일드카드](http://korea.gnu.org/manual/release/make/make-cwryu/make-ko_4.html)
​
##### 메이크파일 Relink는 뭐지?
​
> 리링크 한번 컴파일 하고 나서 수정이 안되었으면 다시 컴파일/링크 안하는거!!
​
##### 메이크파일 지원함수
​
subst, wildcard, patsubst, notdir
​
> [메이크파일 지원함수 몇가지](https://m.blog.naver.com/PostView.nhn?blogId=komixer_die&logNo=30154063239&proxyReferer=https:%2F%2Fwww.google.com%2F)