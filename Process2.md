[바로가기](https://core.ewha.ac.kr/publicview/C0101020140321141759959993?vmode=f)  
[바로가기2](https://core.ewha.ac.kr/publicview/C0101020140321143516139010?vmode=f)  

## Thread

- A thread (or lightweight process) is a basic unit of CPU utilization
- 프로세스 내부에 CPU 수행 단위가 여러개 있는것
- PCB에서 Program Count를 여러개둠

<img src="https://user-images.githubusercontent.com/22424891/102965986-48faa800-4532-11eb-84e7-bccc52d507ae.png" height="300px" />

- Thread의 구성
  - program counter
  - register set
  - stack space
- Thread가 동료 thread와 공유하는 부분(=task)
  - code section
  - data section
  - OS resources

> 전통적인 개념의 heavyweight process는 하나의 thread를 가지고 있는 task로 볼 수 있다.  

- 다중 스레드로 구성된 태스크 구조에서는 하나의 서버 스레드가 blocked(waiting) 상태인 동안에도 동일한 태스크 내의 다른 스레드가 실행(running) 되어 빠른 처리를 할 수 있다.
- 동일한 일을 수행하는 다중 스레드가 협력하여 높은 처리율(throughput)과 성능 향상을 얻을 수 있다.
- 스레드를 사용하면 병렬성을 높일 수 있다.

<img src="https://user-images.githubusercontent.com/22424891/102966506-53697180-4533-11eb-8f39-4f6bb08b70a4.png" height="300px" />

## Benefits of Threads

- Responsiveness (응답성)
  - eg) multi-threaded Web (웹브라우저) - if one thread is blocked(eg network) another thread continues(eg display)
- Resource Sharing
- Economy
  - creating & CPU switching thread (rather than a process)
  - solaris의 경우 위 두가지 overhead가 각각 30배 5배
- Utilization of MP(multi processor) Architectures

<img src="https://user-images.githubusercontent.com/22424891/102966910-33867d80-4534-11eb-9969-7bf6a54386e6.png" height="300px" />
