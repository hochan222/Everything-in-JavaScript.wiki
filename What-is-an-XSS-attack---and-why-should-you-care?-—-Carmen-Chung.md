https://www.youtube.com/watch?v=pGNs9O_YEyA&list=PLMY9nrA_sDPrVDt46wA15QuAIoAcfBI-N&index=12

XSS는 게시판이나 웹 메일 등에 자바 스크립트와 같은 스크립트 코드를 삽입 해 개발자가 고려하지 않은 기능이 작동하게 하는 치명적일 수 있는 공격이다. 또한 대부분의 웹 해킹 공격 기법과는 다르게 클라이언트 즉, 사용자를 대상으로 한 공격이다.

__What does React do to protect us?__

- Auto escapes string variables in views
- Passes a function as the event handler, rather than a string, in JSX

## 시연

충격... form 태그에 iframe 삽입했더니 적용된 페이지가 나옴..
쿠키 강탈까지..

__What can I do about this?__

- Reconsider using dangerouslySetInnerHTML
- Sanitise your inputs
- use a linter that detects improper usage and warns you to sanitise