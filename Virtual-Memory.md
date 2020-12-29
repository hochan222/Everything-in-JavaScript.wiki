[바로가기](https://core.ewha.ac.kr/publicview/C0101020140509151648408460?vmode=f)  
[바로가기](https://core.ewha.ac.kr/publicview/C0101020140513133424380501?vmode=f)  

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

<img src="https://user-images.githubusercontent.com/22424891/103259068-3e7d5a00-49db-11eb-9eb2-fe8fc6646d3c.png" height="300px" />

> 대부분의 경우는 페이지 폴트는 나지 않는다 0.9xxxx

## Free frame이 없는 경우

> OS가 하는 역할, 빈페이지가 없을 경우 어떤 페이지를 쫓아내고 대체할지  

- Page replacement
  - 어떤 frame을 빼앗아올지 결정해야 함
  - 곧바로 사용되지 않을 page를 쫓아내는 것이 좋음
  - 동일한 페이지가 여러 번 메모리에서 쫓겨났다가 다시 들어올 수 있음
- Replacement Algorithm
  - page-fault rate을 최소화하는 것이 목표
  - 알고리즘의 평가
    - 주어진 page reference string에 대해 page fault를 얼마나 내는지 조사
  - <img src="https://user-images.githubusercontent.com/22424891/103259331-42f64280-49dc-11eb-8907-dc88f71691f1.png" height="300px" />

## Optimal Algorithm

- Min(OPT): 가장 먼 미래에 참조되는 page를 replace
- Page Fault를 가장 적게 하는 알고리즘
- Offline algorithm
- <img src="https://user-images.githubusercontent.com/22424891/103259380-78029500-49dc-11eb-8a44-6541097d0269.png" height="300px" />

## FIFO (First In First Out) Algorithm

- 먼저 들어온 것을 먼저 내쫓음

<img src="https://user-images.githubusercontent.com/22424891/103259458-d465b480-49dc-11eb-9622-343c79731a3b.png" height="300px" />

- FIFO Anomaly (Belady's Anomaly)
  - more frames => more page faults

## LRU (Least Recently Used) Algorithm

- LRU: 가장 오래 전에 참조된 것을 지움.

<img src="https://user-images.githubusercontent.com/22424891/103259516-0f67e800-49dd-11eb-97f1-e68fde6abd1e.png" height="300px" />

## LFU (Least Frequently Used) Algorithm

- LFU: 참조 횟수가 가장 적은 페이지를 지움

## 다양한 캐쉬 환경

- 캐슁 기법
  - 한정된 빠른 공간(=캐쉬)에 요청된 데이터를 저장해 두었다가 후속 요청시 캐쉬로부터 직접 서비스 하는 방식
  - paging system 외에도 cache memory, buffer caching, Web caching등 다양한 분야에서 사용

## Pageing System에서 LRU, LFU 가능한가?

이미 메모리에 있는 경우는 운영체제는 가장 최근, 자주 참조된것을 모르기 때문에 불가능하다.  
trap(page fault)이 발생할 때만 CPU 점유권이 운영체제에게 넘어온다.  

