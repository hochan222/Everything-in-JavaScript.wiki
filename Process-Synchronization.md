[바로가기](https://core.ewha.ac.kr/publicview/C0101020140404144354492628?vmode=f)  
[바로가기](https://core.ewha.ac.kr/publicview/C0101020140404151340260748?vmode=f)  
[바로가기](https://core.ewha.ac.kr/publicview/C0101020140408134626290222?vmode=f)  


## Race Condition

<img src="https://user-images.githubusercontent.com/22424891/103126106-944abd00-46d0-11eb-8d13-d6428882ab9c.png" height="300px" />

## OS에서 Race Condition은 언제 발생하는가?

- 여러 프로세스들이 동시에 공유 데이터를 접근하는 상황

- kernel 수행 중 인터럽트 발생 시
- Process가 system call을 하여 kernel mode로 수행중인데 context switch가 일어나는 경우
- Multiprocessor에서 shared memory내의 kernel data

<img src="https://user-images.githubusercontent.com/22424891/103126351-5bf7ae80-46d1-11eb-87bf-a801e3253acd.pn" height="300px" />

## The Critical-Section Problem

- n개의 프로세스가 공유 데이터를 동시에 사용하기를 원하는 경우
- 각 프로세스의 code segment에는 공유데이터를 접근하는 코드인 critical section이 존재
- 공유데이터에 접근하는 코드를 Critical Section이라고 한다.

## 프로그램적 해결법의 충족 조건

<img src="https://user-images.githubusercontent.com/22424891/103126841-f3a9cc80-46d2-11eb-99a5-3624b1b316a1.png" height="300px" />

- Peterson's Algorithm

<img src="https://user-images.githubusercontent.com/22424891/103127316-a0387e00-46d4-11eb-9f1b-255449d96300.png" height="300px" />

- Busy Waiting(=spin lock)

## Synchromization Hardware

- Test_and_set(a)

## Semaphores

- integer variable
- 아래의 두가지 atomic 연산에 의해서만 접근 가능
- <img src="https://user-images.githubusercontent.com/22424891/103144606-bfd0b480-476f-11eb-97ea-5ab5807cb582.png" height="300px" />
- p 연산은 세마포어 변수를 획득하는 과정이고, v 연산은 다 사용하고나서 반납하는 과정이다.

> busy-wait vs block / wake up

### Two type of semaphores

- Counting semaphore
  - 도메인이 0 이상인 임의의 정수값
  - 주로 resource counting에 사용
- Binary semaphore(=mutex)
  - 0 또는 1 값만 가질 수 있는 semaphore
  - 주로 mutual exclusion (lock/unlock)에 사용

## Deadlock and Starvation

- Deadlock
  - 둘 이상의 프로세스가 서로 상대방에 의해 충족될 수 있는 event를 무한히 기다리는 현상
  - <img src="https://user-images.githubusercontent.com/22424891/103144706-6d909300-4771-11eb-96d8-80b44c4eddb8.png" height="200px" />
- Starvation
  - indefinite blocking 프로세스가 suspend된 이유에 해당하는 세마포어 큐에서 빠져나갈 수 없는 현상

## Classical Problems of Synchronization

- Bounded-Buffer Problem (Producer-Consumer Problem)
- Readers and Writers Problem
- Dining-Philosophers Problem

### Bounded-Buffer Problem (Producer-Consumer Problem)

<img src="https://user-images.githubusercontent.com/22424891/103144782-88afd280-4772-11eb-853c-9d6506f049da.png" height="300px" />

### Readers and Writers Problem

### Dining-Philosophers Problem