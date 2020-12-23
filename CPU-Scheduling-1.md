[바로가기](https://core.ewha.ac.kr/publicview/C0101020140328151311578473?vmode=f)  

## CPU and I/O Bursts in Program Execution

<img src="https://user-images.githubusercontent.com/22424891/103006392-8b91a400-4575-11eb-9671-4da0a3a3fbf1.png" height="300px" />

<img src="https://user-images.githubusercontent.com/22424891/103006950-e3300f80-4575-11eb-8e73-7156e6cf89fd.png" height="300px" />

- 여러 종류의 job(=process)가 섞여 있기 때문에 CPU 스케줄링이 필요하다
  - interactive job에게 적절한 response 제공 요망
  - CPU와 I/O 장치 등 시스템 자원을 골고루 효율적으로 사용

## 프로세스의 특성 분류

- 프로세스는 그 특성에 따라 다음 두가지로 나눔
  - I/O bound process
    - CPU를 잡고 계산하는 시간보다 I/O에 많은 시간이 필요한 job
    - (many short CPU bursts)
  - CPU-bound process
    - 계산 위주의 job
    - (few very long CPU bursts)

## CPU Scheduler & Dispatcher

- CPU Scheduler
  - Ready 상태의 프로세스 중에서 이번에 CPU를 줄 프로세스를 고른다.
- Dispatcher
  - CPU의 제어권을 CPU scheduler에 의해 선택된 프로세스에게 넘긴다.
  - 이 과정을 context switch라고 한다.

- CPU 스케줄링이 필요한 경우는 프로세스에게 다음과 같은 상태 변화가 있는 경우이다.
  - 1: Running -> Blocked (예: I/O 요청하는 시스템 콜)
  - 2: Running -> Ready (예: 할당시간만료로 timer interrupt)
  - 3: Blocked -> Ready (예: I/O 완료 후 인터럽트)
  - 4: Terminate

> 1, 4에서의 스케줄링은 nonpreemptive(=강제로 뺴앗지 않고 자진 반납)  
> 다른건 강제로 뺏음 preemptive  

