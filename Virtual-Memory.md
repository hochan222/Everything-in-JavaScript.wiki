물리적인 주소변환은 운영체제가 관여하지 않는다.  
하지만, Virtual Memory는 운영체제가 관여한다.  

## Demand Paging

- 실제로 필요할 때 page를 메모리에 올리는 것
  - I/O 양의 감소
  - 메모리 사용량 감소
  - 빠른 응답 시간
  - 더 많은 사용자 수용
- Valid / Invalid bit의 사용
  - Invalid의 의미
    - 사용되지 않는 주소 영역인 경우
    - 페이지가 물리적 메모리에 없는 경우
  - 처음에는 모든 page entry가 invalid로 초기화
  - address translation 시에 invalid bit가 set되어있으면 page fault

## Memory에 없는 Page의 Page Table

<img src="https://user-images.githubusercontent.com/22424891/103258251-cbbeaf80-49d7-11eb-8b96-b429d8746979.png" height="300px" />

## Page Fault

- invalid page를 접근하면 MMU가 trap을 발생 시킴 (page fault trap)
- Kernel mode로 들어가서 page fault handler가 invoke됨
- 다음과 같은 순서로 page fault를 처리한다.
  - <img src="https://user-images.githubusercontent.com/22424891/103258423-3d96f900-49d8-11eb-8a63-4ceba6946ade.png" height="300px" />

