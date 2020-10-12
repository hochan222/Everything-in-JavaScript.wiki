| No. | Question |
|:---:|:---|
| 1 | [What is ReactJS?](#1-what-is-reactjs) |
| 2 | [What are the major features of ReactJS?](#2-what-are-the-major-features-of-reactjs) |
| 3 | [What is JSX?](#3-what-is-jsx) |
| 4 | [What is the difference between Element and Component?](#4-what-is-the-difference-between-element-and-component) |
| 5 | [How to create components in ReactJS?](#5-how-to-create-components-in-reactjs) |

### 1. What is ReactJS?

#### (React란 무엇인가요?)

[React](https://reactjs.org/docs/hello-world.html)는 SPA (Single Page Application) 즉, 단일 페이지 응용 프로그램에서 사용자 인터페이스를 구성는데 사용되는 오픈 소스 프론트엔드 JS 라이브러리 입니다.  
웹 및 모바일 앱의 Layer 를 다루는데 사용됩니다. 리액트는 페이스북의 소프트웨어 엔지니어 [Jordan Walke](https://twitter.com/jordwalke) 에 의해 만들어졌습니다.  
리액트는 2011 년 페이스북 뉴스피드에 발표되었고, 2012년 인스타그램에 처음 구축되었습니다.

### 2. What are the major features of ReactJS?

#### (React의 특징은 무엇이 있을까요?)

React 의 주요 특징은 아래와 같습니다.

- RealDOM 을 조작하는데 많은 비용이 들어간다는 점을 고려하여 리액트는 RealDOM 대신 [VirtualDOM](https://www.youtube.com/watch?v=BYbgopx44vo)을 사용합니다.
  - Virtual DOM이라는 걸 도입하여 DOM을 직접 계산하지 않고 내부적으로 빠르게 diff를 계산하는 알고리즘을 만들었다. 처음에는 O(n3) 이였으나 결국 O(n)으로 만들었다.
- [서버 사이드 렌더링](https://subicura.com/2016/06/20/server-side-rendering-with-react.html)을 지원합니다.
  - React는 처음부터 서버 사이드 렌더링을 고려하여 설계했다.
- 단방향 데이터 흐름 또는 데이터 바인딩을 따릅니다.
  - props, useState
- UI 구성 요소를 재사용할 수 있도록 개발할 수 있습니다.

3. What is JSX?
(JSX란 무엇인가요?)
JSX 는 JS XML (ECMAScript로 XML 유사 구문 확장) 의 구문 표기법입니다. JSX 는 JS XML의 약자입니다.
HTML과 같은 문법과 함께 JS를 표현할 수 있습니다. 예를 들면 아래의 h1 태그안에 text 는 render 함수에 의해 JS 함수로 반환됩니다.

```html
render() {
  return (
    <div>
      <h1> Welcome to React world!!</h1>
    </div>
  );
}
```