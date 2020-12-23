[바로가기](https://core.ewha.ac.kr/publicview/C0101020140325134428879622?vmode=f)  

- [Copy-on-write(COW)](https://talkingaboutme.tistory.com/entry/Study-Copy-On-Write-COW)
  - write가 발생했을때 새로운걸 만듬. 내용이 시작되기전까지는 부모꺼 사용

## 프로세스와 관련한 시스템 콜

### fork() 시스템 콜

<img src="https://user-images.githubusercontent.com/22424891/103000192-e921f280-456d-11eb-88d0-971f96b11f33.png" height="300px" />

### exec() 시스템 콜

<img src="https://user-images.githubusercontent.com/22424891/103001519-82520880-4570-11eb-8680-9af33772372a.png" height="300px" />

### wait() 시스템 콜

- 프로세스 A가 wait() 시스템 콜을 호출하면
  - 커널은 child가 종료될 때까지 프로세스 A를 sleep 시킨다.(block 상태)
  - Child process가 종료되면 커널은 프로세스 A를 깨운다. (ready 상태)

<img src="https://user-images.githubusercontent.com/22424891/103002538-6ea7a180-4572-11eb-829f-0db92298489e.png" height="300px" />

### exit() 시스템 콜

- 프로세스를 종료 시킬 때 호출하는 시스템콜
- 자발적 종료
  - 마지막 statement 수행 후 exit() 시스템 콜을 통해
  - 프로그램에 명시적으로 적어주지 않아도 main 함수가 리턴되는 위치에 컴파일러가 넣어줌
- 비자발적 종료
  - 부모 프로세스가 자식 프로세스를 강제 종료시킴
    - 자식 프로세스가 한계치를 넘어서는 자원 요청
    - 자식에게 할당된 태스크가 더 이상 필요하지 않음
  - 키보드로 kill, break등을 친 경우
  - 부모가 종료하는 경우
    - 부모 프로세스가 종료하기 전에 자식들이 먼저 종료됨.

## 프로세스 간 협력

- 독점적 프로세스(Independent process)
  - 프로세스는 각자의 주소 공간을 가지고 수행되므로 원칙적으로 하나의 프로세스는 다른 프로세스의 수행에 영향을 미치지 못함
- 협력 프로세스(Cooperating process)
  - 프로세스 협력 매커니즘을 통해 하나의 프로세스가 다른 프로세스의 수행에 영향을 미칠 수 있음
- 프로세스 간 협력 매커니즘(IPC: Interprocess Communication)
  - 메시지를 전달하는 방법
    - message passing: 커널을 통해 메세지 전달
  - 주소 공간을 공유하는 방법
    - shared memory:서로 다른 프로세스 간에도 일부 주소 공간을 공유하게 하는 shared memory 메커니즘이 있음

> thread: thread는 사실상 하나의 프로세스이므로 프로세스 간 협력으로 보기는 어렵지만 동일한 process를 구성하는 thread들간에는 주소 공간을 공유하므로 협력이 가능  

### Message Passing

- Message system 
  - 프로세스 사이에 공유 변수(shared variable)를 일체 사용하지 않고 통신하는 시스템
- Direct Communication
  - 통신하려는 프로세스의 이름을 명시적으로 표
시
- Indirect Communication
  - mailbox 또는 port를 통해 메세지를 직접 전달.

<img src="https://user-images.githubusercontent.com/22424891/103003752-ba5b4a80-4574-11eb-8d27-b9f598405e15.png" height="300px" />


