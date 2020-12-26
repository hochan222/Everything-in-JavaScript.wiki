[바로가기](https://core.ewha.ac.kr/publicview/C0101020140411151510275738?vmode=f)  
[바로가기](https://core.ewha.ac.kr/publicview/C0101020140415131030840772?vmode=f)  


<img src="https://user-images.githubusercontent.com/22424891/103145190-3aea9880-4779-11eb-8604-4bea07bd37e7.png" height="300px" />

- Deadlock
  - 일련의 프로세스들이 서로가 가진 자원을 기다리며 block된 상태
- Resource (자원) 
  - 하드웨어, 소프트웨어 등을 포함하는 개념
  - I/O device, CPU cycle, memory space, semaphore
  - 프로세스가 자원을 사용하는 절차
    - Request, Allocate, Use, Release

## Deadlock 발생의 4가지 조건

- Mutual exclusion (상호 배제)
  - 매 순간 하나의 프로세스만이 자원을 사용할 수 있음
- No preemption (비선점)
  - 프로세스는 자원을 스스로 내어 놓을 뿐 강제로 빼앗기지 않음
- Hold and wait (보유 대기)
  - 자원을 가진 프로세스가 다른 자원을 기다릴 때 보유 자원을 놓지 않고 계속 가지고 있음
  - 자원 가지고있는데 새로운 자원 요구할 때
- Circular wait (순환 대기)
  - 자원을 기다리는 프로세스간에 사이클이 형성되어야 함

### resource-Allocation Graph

<img src="https://user-images.githubusercontent.com/22424891/103145236-3d99bd80-477a-11eb-9277-d55f15ee3ef8.png" height="300px" />

## Deadlock의 처리 방법

- Deadlock Prevention
  - 자원 할당 시 Deadlock의 4사지 필요 조건 중 어느 하나가 만족되지 않도록 하는 것
  - Utilization 저하, throughput 감소, starvation 문제
- Deadlock Avoidance
  - 자원 요청에 대한 부가적인 정보를 이용해서 deadlock의 가능성이 없는 경우에만 자원을 할당
  - 시스템 state가 원래 state로 돌아올 수 있는 경우에만 자원 할당
  - Banker's Algorithm
  - 프로세스의 최대 요청으로 고려해서 계산.
  - <img src="https://user-images.githubusercontent.com/22424891/103145381-f06b1b00-477c-11eb-952f-3e892fe0a420.png" height="300px" />
- Deadlock Detection and recovery
  - Deadlock 발생은 허용하되 그에 대한 detection 루틴을 두어 deadlock 발견 시 recover
- Deadlock Ignorance (현대 운영체제 대부분 채택, 사람에게 맡김)
  - Deadlock을 시스템이 책임지지 않음
  - UNIX를 포함한 대부분의 OS가 채택
  - Deadlock이 매우 드물게 발생하므로 deadlock에 대한 조치 자체가 더 큰 overhead일 수 있음



 