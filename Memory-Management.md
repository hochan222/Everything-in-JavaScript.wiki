[바로가기](https://core.ewha.ac.kr/publicview/C0101020140425151219100144?vmode=f)  
[바로가기](https://core.ewha.ac.kr/publicview/C0101020140429132440045277?vmode=f)  
[바로가기](https://core.ewha.ac.kr/publicview/C0101020140502151452123728?vmode=f)  
[바로가기](https://core.ewha.ac.kr/publicview/C0101020140509142939477563?vmode=f)  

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

- 메모리는 일반적으로 두 영역으로 나뉘어 사용
  - OS 상주 영역
    - interrupt vector와 함께 낮은 주소 영역 사용
  - 사용자 프로세스 영역
    - 높은 주소 영역 사용
- 사용자 프로세스 영역의 할당 방법
  - Contiguous allocation
    - 각각의 프로세스가 메모리의 연속적인 공간에 적재되도록 하는것 
    - 고정 분할 방식, 가변 분할 방식
  - Noncontiguous allocation
    - 하나의 프로세스가 메모리의 여러 영역에 분산되어 올라갈 수 있음
    - Paging
    - Segmentation
    - Paged Segmentation

## Contiguous Allocation

<img src="https://user-images.githubusercontent.com/22424891/103149832-b61b7100-47b0-11eb-93a3-ebd5971cd1e9.png" height="300px" />

- Dynamic Storage-Allocation Problem
  - 가변 분할 방식에서 size n 인 요청을 만족하는 가장 적절한 hole을 찾는 문제

- First-fit
  - Size가 n 이상인 것 중 최초로 찾아지는 hole에 할당
- Best-fit
  - Size가 n 이상인 가장 작은 hole을 찾아서 할당
  - Hole들의 리스트가 크기순으로 정렬되지 않은 경우 모든 hole의 리스트를 탐색 해야함
  - 많은 수의 아주 작은 hole들이 생성됨
- Worst-fit
  - 가장 큰 hole에 할당
  - 역시 모든 리스트를 탐색해야 함
  - 상대적으로 아주 큰 hole들이 생성됨

> First-fit과 best-fit이 worst-fit보다 속도와 공간 이용률 측면에서 효과적인 것으로 알려짐. (실험적인 결과)  

- Compaction
  - external fragmentation 문제를 해결하는 한가지 방법
  - 사용 중인 메모리 영역을 한군데로 몰고 hole들을 다른 한 곳으로 몰아 큰 block을 만드는 것
  - 매우 비용이 많이 드는 방법임
  - 최소한의 메모리 이동으로 compaction하는 방법(매우 복잡한 문제)
  - Compaction은 프로세스의 주소가 실행 시간에 동적으로 재배치 가능한 경우에만 실행될 수 있다. 

- Paging
  - Process의 virtual memory를 동일한 사이즈의 page 단위로 나눔
  - Virtual memory의 내용이 page 단위로 noncontiguous하게 저장됨
  - 일부는 backing storage에, 일부는 physical memory에 저장
  - <img src="https://user-images.githubusercontent.com/22424891/103149988-781f4c80-47b2-11eb-940c-6e312a44dd42.png" height="300px" />
  - <img src="https://user-images.githubusercontent.com/22424891/103150059-77d38100-47b3-11eb-988c-f11afc4b016e.png" height="300px" />
  - 프로세스마다 TLB는 하나씩 있음 따라서 다른 프로세스 사용할 땐 flush 시켜야댐
 
## Two-Level Page Table

- 현대의 컴퓨터는 address space가 매우 큰 프로그램 지원
  - 32 bit address 사용시 2^32B(4G)의 주소 공간
    - page size가 4k시 1m개의 page table entry 필요

<img src="https://user-images.githubusercontent.com/22424891/103150175-dc431000-47b4-11eb-98b5-3d6bf3d5f32d.png" height="300px" />

<img src="https://user-images.githubusercontent.com/22424891/103150105-0f38d400-47b4-11eb-8c34-c191fc655b4f.png" height="300px" />

## Multilevel Paging and Perfomance

- Address space가 더 커지면 다단계 페이지 테이블 필요.
- 각 단계의 페이지 테이블이 메모리에 존재하므로 logical address의 physical address 변환에 더 많은 메모리 접근 필요
- TLB를 통해 메모리 접근 시간을 줄일 수 있음
- 4단계 페이지 테이블을 사용하는 경우
  - 메모리 접근 시간이 100ns, TLB 접근 시간이 20ns이고
  - TLB hit ratio가 98%인 경우
  - effective memory access time = 128 nanoseconds
  - 결과적으로 주소 변환을 위해 28ns만 소요

## Valid(v) / Invalid(i) Bit in a Page Table

<img src="https://user-images.githubusercontent.com/22424891/103151287-fb936a80-47bf-11eb-8872-7b88a342cc04.png" height="300px" /> 

## Segmentation

- 프로그램은 의미 단위인 여러개의 segment로 구성
- Protection
  - valid bit
  - Read / Write / Execution 권한 bit
- Sharing

> 실제 써보면 segment 개수는 page 개수에비해 몇개 안된다. 따라서 낭비가 적다.  

## Segmentation with Paging

