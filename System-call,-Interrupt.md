## System call

### 실행 방법

```shell
make clean
make
make fs.img
sh bootxv6.sh
```

### 과제 요구사항
- getppid() 시스템 콜 구현
- 위의 시스템 콜을 호출하는 유저프로그램(Progect01_1) 구현

### 디자인과 구현
- sysproc.c 파일에 sys_getppid() 를 구현한다. 
  - 프로세스와 관련된 시스템콜이기 때문에 sysproc.c에 구현했다.

- 이때, proc.h를 살펴보면 proc의 struct를 확인할 수 있다.
  - proc구조체를 살펴보면 parent process구조체를 갖고있는 것을 알 수 있다. 이를 통해 parent process에 접근할 수 있다.

- 따라서, getpid() 의 로직은 myproc()를 통해 프로세스를 반환받고 pid에 접근하면 끝이 나지만, getppid()의 경우에는 myproc()를 통해 프로세스를 반환받고 parent에 접근한 후, pid에 접근해야 한다.

- 시스템콜의 로직 구현이 끝나면, 이 시스템 콜을 사용하기 위해 syscall.c에 등록해야 한다.
  - extern int sys_getppid(void); 와 [SYS_getppid] sys_getppid; 를 추가한다.

- syscall.h에 시스템콜 번호를 부여해야 한다. 21번까지 존재했으므로 22번을 부여했다.

- 구현한 시스템콜을 유저프로그램에서 호출해야 하기 때문에 user.h에 getppid를 추가하고, usys.S에 SYSCALL을 추가한다.

- 이제, 유저프로그램을 작성해야 한다.
  - project01_1.c 파일을 생성하고 구현한다. 이때, getpid()와 getppid()를 호출해 프로세스 pid를 얻을 수 있다.
  - 유저프로그램을 구현했으면, Makefile의 UPROGS와 EXTRA에 이 유저프로그램을 추가한다.

## Interrupt

### 실행 방법:

make clean
make
make fs.img
sh bootxv6.sh
project01_2

## 과제 요구사항
- 인터럽트 넘버가 128인 새로운 entrypoint를 구현하기
- 이 인터럽트는 “user interrup (trap number) called!” 를 출력하고 종료된다.
- 128번 인터럽트를 발생시키는 유저 어플리케이션을 구현한다.

## 디자인과 구현
- 우선, 인터럽트 13이 발생하는 것을 보기 위해 유저 프로그램을 먼저 구현했다.
  - project01_2.c 파일을 생성하고 구현한다. (ppt와 내용 동일)
  - 유저프로그램을 구현했으면, Makefile의 UPROGS와 EXTRA에 이 유저프로그램을 추가한다.

- 이 때, project01_2를 실행시켜 보면, entrypoint가 128인 인터럽트가 없기 때문에 인터럽트 13번이 발생하는 것을 확인할 수 있다.

- 우선 128번이라는 entrypoin 를 갖는 인터럽트를 정의해주어야 한다.
  - traps.h를 살펴보면, T_SYSTEM이 64번으로 정의되어 있는 것을 알 수 있다. 그러나, 128번은 없기 때문에 새로 정의해준다. 
  - ‘#define T_NEW_SYSCALL 128’ 를 작성함으로써 128번의 entrypoint를 갖는 인터럽트를 정의해주었다.

-  trap.c의 tvinit 함수를 살펴보면, 여기서 interrupt descriptors의 초기화가 이루어지는 것을 알 수 있다.
  - 이때, T_SYSCALL의 경우 DPR_USER가 설정되어 있어 user mode 에서 실행한다는 것을 알 수 있다.
  - 새로 만들 T_NEW_SYSCALL 역시 user mode에서 실행되기 때문에, 
  - tvinit 함수에 ‘SETGATE(idt[T_NEW_SYSCALL], 1, SEG_KCODE<<3, vectors[T_NEW_SYSCALL], DPL_USER);’ 를 추가해주었다.

- trap.c의 trap 함수를 살펴보면, 이 곳에서 trapno에 따라 다양한 인터럽트가 발생함을 알 수 있다.
  - 따라서 trap함수에 새로 만든 128번 인터럽트 발생시 수행할 내용을 추가했다.
```c
if(tf->trapno == T_NEW_SYSCALL){
    cprintf("user interrupt %d called!\n", tf->trapno);
    exit();
    return;
}
```
를 추가했다.

