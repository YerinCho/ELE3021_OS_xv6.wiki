# Project03 Wiki

## Implementing double indirect in xv6

### 실행 방법
```shell
make clean
make
make fs.img
sh bootxv6.sh
```


### 과제 요구사항

xv6가 더 큰 파일을 다루게 할 수 있게 하기 위해, inode에 double indirect를 구현


### 디자인 및 구현
1. double indirect를 위한 공간 확보

기존 xv6의 dinode의 direct에 할당된 공간 중 일부를
double indirect를 위한 공간으로 할당한다.

즉, NDIRECT의 크기를 12에서 11로 줄이고, 남은 공간을 double indirect의 공간으로 할당한다.
그리고 NDINDIRECT의 크기를 정의한다.
그러나 배열 addrs의 크기는 동일해야 하므로 NDIRECT + 2로 변경한다.


```c
#define NDIRECT 11
#define NINDIRECT (BSIZE / sizeof(uint))
#define NDINDIRECT NINDIRECT * NINDIRECT //double indirect이므로 NINDIRECT의 제곱
#define MAXFILE (NDIRECT + NINDIRECT + NDINDIRECT)
...
struct dinode {
  ...
  uint addrs[NDIRECT + 2];
}
```

`fs.h`를 위처럼 변경한다.
`file.h` 의 `inode` struct도 `dinode`처럼 변경한다.



```c
#define FSSIZE       200000
```
`param.h` 의 `FSSIZE` 역시 20000 이상으로 설정한다.

2. fs.c의 bmap 함수 수정(파일을 쓰는 로직)
```c
bn -=NINDIRECT;

  if(bn < NDINDIRECT){
    if((addr = ip->addrs[NDIRECT + 1]) == 0){
      ip->addrs[NDIRECT + 1] = addr = balloc(ip->dev);
    }
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;

    uint double_bn = bn / NINDIRECT;
    if((addr = a[double_bn]) == 0) {
      a[double_bn] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);

    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;

    if((addr=a[bn % NINDIRECT]) == 0) {
      a[bn % NINDIRECT] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);
    return addr;
  }
```

direct, single indirect로 할당한 공간 다음 공간을 할당해야 하기 때문에 bn에서 NINDIRECT 값을 빼 준다.
그리고, double indirect로 할당할 수 있는지 확인한다.
double indirect의 역할을 할 수 있게 2번의 메모리 할당을 해 준다.
이때, 일관성 문제를 위해 걸어둔 락에서 벗어나기 위해 적절히 brelse를 해주어야 한다.



3. fs.c의 itrunc 수정(파일을 삭제하는 로직)
```c
  if(ip->addrs[NDIRECT + 1]){
    bp = bread(ip->dev, ip->addrs[NDIRECT + 1]);
    a = (uint*)bp->data;
    for (i = 0; i < NINDIRECT; i++){
      if(a[i]){
        d_bp = bread(ip->dev, a[i]);
        d_a = (uint*)d_bp->data;
        for (j = 0; j < NINDIRECT; j++){
          if(d_a[j])
            bfree(ip->dev, d_a[j]);
        }
        brelse(d_bp);
        bfree(ip->dev, a[i]);
      }
    }
    brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT + 1]);
  }
```
bmap과 유사하다.
d_a[j]를 향하는 indirect block이 먼저 삭제되어야 한다.
그리고, d_a를 향하는 pointer들이 있는 a[i]가 삭제되어야 한다.
순차적으로 삭제 후 ip->addrs[NDIRECT + 1] 을 삭제한다.



#### 트러블슈팅
bmap을 구현하는 중, 첫번째 indirect block pointer를 할당하고 brelse를 하지 않아 bread 내에서 호출된 bget 에서 걸었던 락이 풀리지 않는 문제가 생겼다.
이외에는 큰 어려움은 없었다.