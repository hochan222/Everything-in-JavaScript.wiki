# Next.js

- Zeit에서 만든 React Framework 이다.
    - Netflix, Github, Twitch, Hulu, Uber, Docker등등 에서 사용.

<img src="https://user-images.githubusercontent.com/22424891/95711433-b752fc80-0c9d-11eb-9f28-f5ad886f27c3.png" height="200">

- React는 UI를 만들기 위한 라이브러리다.

핵심적인 기능만 제공하고 그 외의 기능은 별도의 3rd party 라이브러리로 제공한다.

Next.js 는 React로 FrontEnd를 개발할 때 여러가지 유용한 기능을 제공한다.

- SSR(Server Side Rendering)
    - 깜빡인 없고 화면 렌더링 속도가 빠르다.
    - SEO를 적용하기 유리하다.
      - dynamic meta tags
- File System 기반 Routing
    - /about -> about.js
- Customizing
    - webpack configuration
    - babel configuration
- Code Splitting
    - Code Splitting은 웹팩의 가장 매력적인 기능 중 하나이다. JavaScript 번들은 사용자가 애플리케이션을로드 할 때 초기 경로에 필요한 코드 만 전송하도록 분할된다. 이렇게하면 구문 분석 및 컴파일해야하는 스크립트의 양이 최소화되어 페이지로드 시간이 빨라진다.
    - Next.js 는 별도의 경로를 갖는 기본 설계로 개발자가 의도적으로 구현하는 프로세스를 거치지 않고도 자동 코드 분할 을 제공 한다.
- Google Chrome 팀과 협력하여 최적화