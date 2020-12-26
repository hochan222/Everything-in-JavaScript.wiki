[바로가기](https://core.ewha.ac.kr/publicview/C0101020140425151219100144?vmode=f)  

## Logical vs Physical Address

- Logical address (=virtual address)
  - 프로세스마다 독립적으로 가지는 주소 공간
  - 각 프로세스마다 0번지부터 시작
  - CPU가 보는 주소는 logical address임
- Physical address
  - 메모리에 실제 올라가는 위치

> 주소 바인딩: 주소를 결정하는 것  
> Symbolic Address -> Logical Address -> Physical Address  

## 주소 바인딩

- Complie time binding
  - 물리적 메모리 주소가 컴파일 시 알려짐
  - 시작 위치 변경시 재컴파일
  - 컴파일러는 절대코드 생성
- Load time binding
  - Loader의 책임하에 물리적 메모리 주소 부여
  - 컴파일러가 재배치가능 코드를 생성한 경우 가능
- Execution time binding (=Run time binding)
  - 수행이 시작된 이후에도 프로세스의 메모리 상 위치를 옮길 수 있음
  - CPU가 주소를 참조할 때마다 binding을 점검

<img src="https://user-images.githubusercontent.com/22424891/103145760-e64c1b00-4782-11eb-9665-cc76c99b486b.png" height="300px" />

### Memory-Management Unit (MMU)

- MMU (Memory-Management Unit)
  - logical address를 physical address로 매핑해 주는 Hardware device
- MMU scheme
  - 사용자 프로세스가 CPU에서 수행되며 생성해내는 모든 주소값에 대해 base register의 값을 더한다.
- user program
  - logical address만을 다룬다
  - 실제 physical address를 볼 수 없으며 알 필요가 없다.

<img src="https://user-images.githubusercontent.com/22424891/103145936-011f8f00-4785-11eb-91df-5dbb610cf11e.png" height="300px" />

<img src="https://user-images.githubusercontent.com/22424891/103145939-1b596d00-4785-11eb-9332-60df6a81daa7.png" height="300px" />

## Dynamic Loading

- 프로세스 전체를 메모리에 미리 다 올리는 것이 아니라 해당 루틴이 불려질 때 메모리에 load하는 것
- memory utilization의 향상
- 가끔씩 사용되는 많은 양의 코드의 경우 유용
- 운영체제의 특별한 지원없이 프로그램 자체에서 구현 가능 (OS는 라이브러리를 통해 지원 가능)

> Loading: 메모리로 올리는 것  

## Overlays

- 메모리에 프로세스의 부분 중 실제 필요한 정보만을 올림
- 프로세스의 크기가 메모리보다 클 때 유용
- 운영체제의 지원없이 사용자에 의해 구현
- 작은 공간의 메모리를 사용하던 초창기 시스템에서 수작업으로 프로그래머가 구현
  - "Manual Overlay"
  - 운영체제 지원없음
  - 프로그래밍이 매우 복잡

## Swapping

- Swapping
  - 프로세스를 일시적으로 메모리에서 backing store로 쫓아내는 것
- Backing store (=swap area)
  - 디스크
    - 많은 사용자의 프로세스 이미지를 담을 만큼 충분히 빠르고 큰 저장 공간
- Swap in / Swap out
  - 일반적으로 중기 스케줄러(swapper)에 의해 swap out시킬 프로세스 선정
  - priority-based CPU scheduling algorithm
    - priority가 낮은 프로세스를 swapped out 시킴
    - priority가 높은 프로세스를 메모리에 올려 놓음
  - Compile time 혹은 load time binding에서는 원래 메모리 위치로 swap in 해야함
  - Execution time binding에서는 추후 빈 메모리 영역 아무 곳에나 올릴 수 있음
  - swap time은 대부분 transfer time(swap되는 양에 비례하는 시간)임

<img src="https://user-images.githubusercontent.com/22424891/103146047-d6ced100-4786-11eb-8de5-38a12bd288ee.png" height="300px" />

## Dynamic Linking

- Linking을 실행 시간 (execution time)까지 미루는 기법
- Static linking
  - 라이브러리가 프로그램의 실행 파일 코드에 포함됨
  - 실행 파일의 크기가 커짐
  - 동일한 라이브러리를 각각의 프로세스가 메모리에 올리므로 메모리 낭비 (eg. printf함수의 라이브러리 코드)
- Dynamic linking
  - 라이브러리가 실행시 연결됨
  - 라이브러리 호출 부분에 라이브러리 루틴의 위치를 찾기위한 stub이라는 작은 코드를 둠
  - 라이브러리가 이미 메모리에 있으면 그 루틴의 주소로 가고 없으면 디스크에서 읽어옴
  - 운영체제의 도움이 필요

- - -

## Allocation of Physical Memory

