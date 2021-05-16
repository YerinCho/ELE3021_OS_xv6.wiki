# Project02 Wiki
2018007783 조예린

## FCFS

### 실행방법
```shell
make clean
make SCHEDULING_FLAG=FCFS
make fs.img
sh bootxv6.sh
```

### 과제 요구사항
- 먼저 생성(fork())된 프로세스가 먼저 스케줄링 된다.
- 기본적으로 스케줄링된 프로세스는 종료되기 전까지는 switch-out 되지 않는다.
- 그러나 만일 프로세스가 스케줄링 된 이후 200 ticks가 지날 때까지 종료되거나 SLEEPING 상태로 전환되지 않으면 강제 종료시킨다.
- 만약 실행 중인 프로세스가 SLEEPING 상태로 전환되면(IO, sleep 등) 다음으로 생성된 프로세스가 스케줄링된다.
- SLEEPING상태이면서 먼저 생성된 프로세스가 깨어나면 다시 그프로세스가 스케줄링된다.

### 디자인 및 구현

1. proc.h 수정
```c
struct proc {
  uint sz;                     // Size of process memory (bytes)
  pde_t* pgdir;                // Page table
  char *kstack;                // Bottom of kernel stack for this process
  enum procstate state;        // Process state
  int pid;                     // Process ID
  struct proc *parent;         // Parent process
  struct trapframe *tf;        // Trap frame for current syscall
  struct context *context;     // swtch() here to run process
  void *chan;                  // If non-zero, sleeping on chan
  int killed;                  // If non-zero, have been killed
  struct file *ofile[NOFILE];  // Open files
  struct inode *cwd;           // Current directory
  char name[16];               // Process name (debugging)

  int pticks;                  // Running time after scheduled
};
```
- pticks를 추가했다. 스케줄링된 당시의 ticks를 저장한다.

2. FCFS 구현
```c
#ifdef FCFS
    // FCFS scheduler
    struct proc *first_p = 0;
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
      if(p->state == RUNNABLE) { // RUNNABLE == ready state
        if(first_p == 0) {
          first_p = p;
        }
        else {
          if(first_p->pid > p->pid) {
            first_p = p;
          }
        }
      }

    }
    if(first_p != 0) {
      c->proc = first_p;
      switchuvm(first_p);
      first_p->state = RUNNING;
      first_p->pticks = ticks;

      swtch(&(c->scheduler), first_p->context);
      switchkvm();

      c->proc = 0;
    }
```
```c
if(first_p->pid > p->pid) {
  first_p = p;
}
```
- pid가 작은 프로세스가 먼저 생성된 프로세스이므로 pid가 가장 작은 프로세스를 찾는다.
```c
first_p->pticks = ticks;
```
- 200 ticks가 지나면 강제로 종료시켜야 하기 때문에 현재의 ticks를 저장시킨다.


3. trap.c 수정
```c
if (ticks - myproc()->pticks >= 200) {
   kill(myproc()->pid);
}
```
- 현재 ticks 에서 스케줄링되었던 당시의 pticks를 빼면 스케줄링 후에 얼마큼의 ticks가 지났는지 알 수 있다.

- 200 ticks가 지났다면 프로세스를 종료시킨다.

  

### 실행 결과

1. without yield / sleep
![스크린샷 2021-05-16 오후 10.50.08](/Users/yerin/Desktop/스크린샷 2021-05-16 오후 10.50.08.png)
- pid가 작은 순서대로 실행되고 종료된다.

2. with yield

![스크린샷 2021-05-16 오후 10.52.30](/Users/yerin/Desktop/스크린샷 2021-05-16 오후 10.52.30.png)

3. with sleep

![스크린샷 2021-05-16 오후 10.54.14](/Users/yerin/Desktop/스크린샷 2021-05-16 오후 10.54.14.png)


sleep 시간을 프로세스별로 다르게 주었다.
![스크린샷 2021-05-16 오후 11.03.31](/Users/yerin/Desktop/스크린샷 2021-05-16 오후 11.03.31.png)

4. 무한 루프
![스크린샷 2021-05-16 오후 11.06.20](/Users/yerin/Desktop/스크린샷 2021-05-16 오후 11.06.20.png)
- 200 ticks가 지나면 프로세스가 종료되며 루프를 탈출하고 ok를 출력한다.

### 트러블슈팅
딱히 없었다.



## Multilevel Queue

### 실행 방법
```shell
make clean
make SCHEDULING_FLAG=MQ
make fs.img
sh bootxv6.sh
```



### 과제 요구사항

1. 2개의 스케줄러(RR, FCFS)
2. pid가 짝수면 RR, 홀수면 FCFS
3. RR 큐가 FCFS보다 우선순위가 높다.
4. FCFS 큐는 먼저 생성된 프로세스를 우선으로 처리한다.
5. Sleeping상태인 프로세스는 무시한다.



### 디자인 및 구현

1. Multilevel queue 스케줄러 추가

(전체 로직)

```c
#elif MQ
// Multilevel Queue scheduler(RR and FCFS)
struct proc *sched_p = 0;
for(;;) {
  sched_p = 0;
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
    if (p->pid % 2 != 0 || p->state != RUNNABLE) {
      continue;
    }
    sched_p = p;
    c->proc = sched_p;
    switchuvm(sched_p);
    sched_p->state = RUNNING;
    sched_p->pticks = ticks;

    swtch(&(c->scheduler), sched_p->context);
    switchkvm();

    c->proc = 0;
  }
  if (sched_p == 0) break;
}

for (p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
  if (p->pid % 2 == 0 || p->state != RUNNABLE) continue;

  if (sched_p == 0 || sched_p->pid > p->pid) {
    sched_p = p;
  }
}

if (sched_p != 0 && sched_p->pid % 2 != 0) {      
  c->proc = sched_p;
  switchuvm(sched_p);
  sched_p->state = RUNNING;
  sched_p->pticks = ticks;

  swtch(&(c->scheduler), sched_p->context);
  switchkvm();
  
  c->proc = 0;
}
```

```c
if (p->pid % 2 != 0 || p->state != RUNNABLE) {
  continue;
}
...
if (sched_p == 0) break;
```
-  무한루프를 돌면서 pid가 짝수인 프로세스를 찾는다. 만약 짝수인 프로세스가 없거나 모두 Sleeping 상태면 루프를 탈출한다.
- pid가 짝수인 프로세스가 있다면 context switching을 한다.
- 무한루프를 탈출한 경우는 FCFS를 하는 경우이므로 FCFS를 한다. 이는 우선적으로 만들었던 FCFS와 동일한 로직이다.

2. trap 수정
```c
#elif MQ
if (myproc()->pid % 2 == 0) {
  yield();
}
else {
  if (ticks - myproc()->pticks >= 200) {
     kill(myproc()->pid);
  }
}
```
- pid가 짝수인 경우에만 yield를 하고, 그 외의 경우는 fcfs와 동일하다.


### 실행 결과
이는, 주어진 테스트를 실행한 결과이다.

1. Without sleep & yield
   ![스크린샷 2021-05-16 오후 11.27.21](/Users/yerin/Desktop/스크린샷 2021-05-16 오후 11.27.21.png)
   ![스크린샷 2021-05-16 오후 11.27.29](/Users/yerin/Desktop/스크린샷 2021-05-16 오후 11.27.29.png)
- pid가 짝수인 프로세스 먼저 실행되는데, RR 스케줄링으로 인해 P6과 P8이 번갈아가면서 스케줄링된다.
- P6과 P8이 모두 끝나면 먼저 생성된 프로세스가 먼저 스케줄링됨을 알 수 있다.

2. With yield
   ![스크린샷 2021-05-16 오후 11.29.34](/Users/yerin/Desktop/스크린샷 2021-05-16 오후 11.29.34.png)
- yield를 하더라도 RR의 대상인 P10과 P12가 있기 때문에 P9과 P11이 먼저 스케줄링 되지 않음을 알 수 있다.

3. With sleep
   ![스크린샷 2021-05-16 오후 11.31.58](/Users/yerin/Desktop/스크린샷 2021-05-16 오후 11.31.58.png)
-    역시 순차적으로 sleep에 들어가고 깨어나기 때문에 첫번째 경우와 비슷한 결과이다.
-    이 역시 하드웨어 상황이나 sleep의 시간에 따라 달라질 수 있다.
-    그러나, 깨어난 짝수 pid가 존재한다면, 먼저 실행되고 종료됨은 변하지 않는다.



#### 트러블슈팅
Multilevel queue를 구현할 때는 그렇게 큰 트러블 슈팅은 없었다.

## Multilevel Feedback Queue

### 실행 방법
```shell
make clean
make SCHEDULING_FLAG=MLFQ
make fs.img
sh bootxv6.sh
```


### 디자인 및 구현
1. proc 구조체 변경
```c
struct proc {
...
  int pticks;                  // Running time after scheduled
  int level;                   // Level of process, default level is 0
  int priority;                // priority of process when level is 1
  int monopolized;             // If non-zero, monopolize cpu
};
```
- level, priority, monopolized 변수를 추가했다.

2. Multilevel feedback queue 스케줄러 추가

(전체 로직)

```c
#elif MLFQ
    // Multilevel Feedback Queue scheduler
    struct proc *sched_p = 0;
    for(;;) {
      sched_p = 0;
      for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
        if (p->level != 0 || p->state != RUNNABLE) {
          continue;
        }
        sched_p = p;
        c->proc = sched_p;
        switchuvm(sched_p);
        sched_p->state = RUNNING;
        sched_p->pticks = ticks;

        swtch(&(c->scheduler), sched_p->context);
        switchkvm();

        c->proc = 0;
      }
      if (sched_p == 0) break;
    }

    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
        if (p->level!= 1 || p->state != RUNNABLE) {
          continue;
        }
        if (sched_p == 0) {
          sched_p = p;
        }
        if (sched_p->priority < p->priority) {
          sched_p = p;
        }
        if (sched_p->priority == p->priority && sched_p->pid > p->pid) {
          sched_p = p;
        }
    }
    if (sched_p != 0 && sched_p->level == 1) {
      c->proc = sched_p;
      switchuvm(sched_p);
      sched_p->state = RUNNING;
      sched_p->pticks = ticks;

      swtch(&(c->scheduler), sched_p->context);
      switchkvm();

      c->proc = 0;
    }
```
- 짝수, 홀수 대신 level을 비교해서 스케줄링을 한다. 처음에는 level이 0인 프로세스들만 우선적으로 스케줄링한다.
```c
if (sched_p->priority < p->priority) {
    sched_p = p;
}
if (sched_p->priority == p->priority && sched_p->pid > p->pid) {
    sched_p = p;
}
```
- 구현했던 FCFS와 동일하지만, 우선순위에 따라서 스케줄링의 대상이 바뀐다.

2. trap 수정
```c
#elif MLFQ
    if (myproc()->level == 0 && ticks - myproc()->pticks >= 4 && myproc()->monopolized == 0) {
      myproc()->level = 1;
      yield();
    }
    if (myproc()->level == 1 && ticks - myproc()->pticks >= 8 && myproc()->monopolized == 0) {
      if (myproc()->priority > 0) {
        myproc()->priority--;
      }
      yield();
    }
#elif DEFAULT
      yield();
#endif
  }
#ifdef MLFQ
  if (ticks % 200 == 0) {
    boostpriority();
  }
```
- 각 레벨이고, 레벨에 따른 pticks, 그리고 독점이 아니라는 조건이 맞으면 레벨을 변경하거나 우선순위를 변경한다.
- 200이 지남에 따라 우선순위를 모두 초기화시킨다.


### 실행 결과
이는, 주어진 테스트를 실행한 결과이다.

![스크린샷 2021-05-16 오후 11.50.43](/Users/yerin/Desktop/스크린샷 2021-05-16 오후 11.50.43.png)

- 각 테스트에 따른 실행 결과이다.



#### 트러블슈팅

구현해야 하는 시스템콜이 많았던 점, proc의 구조체의 변수가 꽤 많이 추가되어서 이를 고려해야하는 점이 어렵게 다가왔다. 특히, 독점 조건에 대해서, 처음에는 proc.c 내부에 구현했지만 정상적으로 스케줄링이 되지 않아 trap.c로 구현 위치를 바꾸었던 점에서 구현 시간이 꽤 걸렸다.


# 여담
과제 제출하기 20분 전에 제출해야하는 위키가 날라가서 20분만에 휘갈겨 써서 위키 퀄리티가 후집니다.
