```c
//fork() 함수.
//Parent Process, Child Process에 관한 예제.

#include <stdio.h>
#include <unistd.h> // pid_t 타입, fork() 함수가 포함된 헤더

int main()
{ 
  pid_t pid; // pid_t 타입은 프로세스아이디(PID)를 저장하는 타입.

  /* fork another process */ pid = fork(); // fork() 함수는 현재 실행중인 프로세스를 복사하여 실행한다.

  if (pid < 0) { /* error occurred */

  // pid가 음수일 경우는 fork() 실패. 
    fprintf(stderr, "Fork Failed"); 
    exit(-1); 
  } else if (pid == 0) { 
  /* child process */

  // Child Process는 pid로 0을 리턴. 
    printf("Child Process is running\n"); 
    sleep (10); 
    execlp("/bin/ls", "ls", NULL); // 아래에서 설명. 
  } else { 
  /* parent process */ 

  /* parent will wait for the child to complete */ 
  wait (NULL);

  /* wait()의 프로토타입은 pid_t wait(int* status)이다.
  status는 Child Process 종료 시의 상태정보를 저장하고,
  리턴값인 pid_t는 종료된 Child Process의 PID를 리턴한다.
  Child Process가 종료된 후에 Parent Process가 실행된다. */ 
    printf ("Child Complete\n"); 
    exit(0); // 실행된 Parent Process의 나머지 부분. 
  }
}
```