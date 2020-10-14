리눅스 시스템에서는 프로세스를 생성하는 system call인 fork, vfork 함수를 제공하고 있습니다. fork와 vfork는 프로세스 자신의 프로그램 이미지를 비롯하여 많은 정보를 복제한 자식 프로세스를 생성합니다.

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

<img src="https://user-images.githubusercontent.com/22424891/95941364-92849380-0e1b-11eb-9c9d-73a7c2ace683.png" height="300px"/>

자식 프로세스에게 pid를 0을 주는 이유는 자식 프로세스에서는 필요하면 getppid 시스템 호출로 부모 프로세스의 pid를 알아낼 수 있기 때문입니다. 하지만 부모 프로세스에서는 자식 프로세스의 pid를 알 수 있는 방법은 fork와 vfork에 의해 반환하는 pid를 기억하는 방법을 사용해야 합니다.  

- - - 
__WIFEXITED, WEXITSTATUS__

WIFEXITED : 자식 프로세스가 정상 종료한 경우 TRUE를 반환한다.  
WEXITSTATUS : 자식 프로세스의 전달 값을 반환한다. 

[capturing-exit-status-code-of-child-process](https://stackoverflow.com/questions/27306764/capturing-exit-status-code-of-child-process)  

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/wait.h>

int main(void)
{
    pid_t p = fork();
    if ( p == -1 ) {
        perror("fork failed");
        return EXIT_FAILURE;
    }
    else if ( p == 0 ) {
        execl("/bin/sh", "bin/sh", "-c", "./failprog", "NULL");
        return EXIT_FAILURE;
    }

    int status;
    if ( waitpid(p, &status, 0) == -1 ) {
        perror("waitpid failed");
        return EXIT_FAILURE;
    }

    if ( WIFEXITED(status) ) {
        const int es = WEXITSTATUS(status);
        printf("exit status was %d\n", es);
    }

    return EXIT_SUCCESS;
}
```