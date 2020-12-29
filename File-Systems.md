[바로가기](https://core.ewha.ac.kr/publicview/C0101020140516150939191200?vmode=f)  

## File and File System

- File
  - "A named collection of related information"
  - 일반적으로 비휘발성의 보조기억장치에 저장
  - 운영체제는 다양한 저장 장치를 file이라는 동일한 논리적 단위로 볼 수 잇게 해줌
  - Operation
    - create, read, write, reposition (lseek), delete, open, close 등
- File attribute (혹은 파일의 metadata)
  - 파일 자체의 내용이 아니라 파일을 관리하기 위한 각종 정보들
    - 파일 이름, 유형, 저장된 위치, 파일 사이즈
    - 접근 권한(읽기, 쓰기, 실행), 시간 (생성, 변경, 사용), 소유자 등
- File system
  - 운영체제에서 파일을 관리하는 부분
  - 파일 및 파일의 메타데이터, 디렉토리 정보 등을 관리
  - 파일의 저장 밥법 결정
  - 파일 보호