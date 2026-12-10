# FUTEX(2) — 리눅스 프로그래머 매뉴얼 (한국어 번역)

> **원문**: Linux man-pages `futex(2)` (2021-08-27판, mkerrisk/man-pages 저장소 `man2/futex.2`)
> **저작권**: Page by b.hubert, Copyright (C) 2015 Thomas Gleixner, Copyright (C) 2015 Michael Kerrisk
> **라이선스**: 원문 표기 그대로 "may be freely modified and distributed" (자유롭게 수정·배포 가능)
> **원문 링크**: https://www.man7.org/linux/man-pages/man2/futex.2.html
>
> 번역 메모: 상수 이름, 함수 이름, 인자 이름, 코드는 원문 그대로 두었습니다. 코드 안의 주석만 한국어로 옮겼습니다.

---

## 이름 (NAME)

futex — 빠른 사용자 공간 잠금(fast user-space locking)

## 개요 (SYNOPSIS)

```c
#include <linux/futex.h>      /* FUTEX_* 상수 정의 */
#include <sys/syscall.h>      /* SYS_* 상수 정의 */
#include <unistd.h>

long syscall(SYS_futex, uint32_t *uaddr, int futex_op, uint32_t val,
             const struct timespec *timeout,   /* 또는: uint32_t val2 */
             uint32_t *uaddr2, uint32_t val3);
```

*참고*: glibc는 `futex()` 래퍼를 제공하지 않으므로 `syscall(2)`을 사용해야 합니다.

---

## 설명 (DESCRIPTION)

`futex()` 시스템 호출은 어떤 조건이 참이 될 때까지 기다리는 방법을 제공합니다. 주로 공유 메모리 동기화에서 블로킹 수단으로 쓰입니다. futex를 사용하면 동기화 연산의 대부분은 사용자 공간에서 수행됩니다. 사용자 공간 프로그램은 조건이 참이 될 때까지 비교적 오래 블록해야 할 가능성이 클 때에만 `futex()` 시스템 호출을 사용합니다. 그 밖의 `futex()` 연산은 특정 조건을 기다리고 있는 프로세스나 스레드를 깨우는 데 쓰일 수 있습니다.

futex는 32비트 값이며, 아래에서는 이를 **futex word**라고 부릅니다. 이 값의 주소를 `futex()` 시스템 호출에 넘깁니다. (futex는 64비트 시스템을 포함한 모든 플랫폼에서 32비트 크기입니다.) 모든 futex 연산은 이 값에 의해 좌우됩니다. 프로세스 간에 futex를 공유하려면 `mmap(2)`이나 `shmat(2)` 등으로 만든 공유 메모리 영역에 futex를 둡니다. (따라서 futex word의 가상 주소는 프로세스마다 다를 수 있지만, 이 주소들은 모두 물리 메모리의 같은 위치를 가리킵니다.) 멀티스레드 프로그램에서는 모든 스레드가 공유하는 전역 변수에 futex word를 두는 것으로 충분합니다.

스레드를 블록하도록 요청하는 futex 연산을 실행하면, 커널은 futex word가 호출한 스레드가 (`futex()` 호출 인자 중 하나로) 넘긴 기대값과 같을 때에만 블록합니다. futex word 값을 읽고, 그 값을 기대값과 비교하고, 실제로 블록하는 과정은 원자적으로 일어납니다. 또한 같은 futex word에 대해 다른 스레드가 동시에 수행하는 연산들과 전순서(total order) 관계를 가집니다. 이처럼 futex word는 사용자 공간의 동기화와 커널의 블로킹 구현을 연결하는 역할을 합니다. 원자적 compare-and-exchange 연산이 공유 메모리를 바꿀 수 있는 것처럼, futex를 통한 블로킹은 원자적 **compare-and-block** 연산입니다.

futex의 용도 중 하나는 락 구현입니다. 락의 상태(획득됨 / 획득되지 않음)는 공유 메모리에 있는 원자적으로 접근되는 플래그로 표현할 수 있습니다. 경합이 없는 경우, 스레드는 원자 명령으로 락 상태를 읽거나 바꿀 수 있습니다. 예를 들어 원자적 compare-and-exchange 명령으로 "획득되지 않음"을 "획득됨"으로 바꿀 수 있습니다. (이런 명령은 전적으로 사용자 모드에서 실행되며, 커널은 락 상태에 대한 정보를 전혀 유지하지 않습니다.) 반면에 다른 스레드가 이미 락을 잡고 있어서 락을 얻지 못하는 경우도 있습니다. 이때 스레드는 락 플래그를 futex word로, "획득됨" 상태를 나타내는 값을 기대값으로 하여 `futex()` wait 연산에 넘길 수 있습니다. 이 `futex()` 연산은 락이 여전히 획득된 상태일 때(즉 futex word 값이 여전히 "획득됨 상태"와 일치할 때)에만 블록합니다. 락을 해제할 때 스레드는 먼저 락 상태를 "획득되지 않음"으로 되돌린 다음, futex word로 쓰인 락 플래그에서 블록된 스레드들을 깨우는 futex 연산을 실행해야 합니다. (이 부분은 불필요한 깨우기를 피하도록 더 최적화할 수 있습니다.) futex 사용법에 대한 자세한 내용은 `futex(7)`을 참고하십시오.

기본적인 wait와 wake-up 기능 외에도, 더 복잡한 사용 사례를 지원하기 위한 futex 연산들이 있습니다.

futex를 사용하는 데 명시적인 초기화나 해제는 필요하지 않습니다. 커널은 특정 futex word에 대해 (아래에서 설명할) `FUTEX_WAIT` 같은 연산이 수행되는 동안에만 futex(즉 커널 내부 구현물)를 유지합니다.

### 인자 (Arguments)

`uaddr` 인자는 futex word를 가리킵니다. 모든 플랫폼에서 futex는 4바이트 정수이며, 4바이트 경계에 정렬되어 있어야 합니다. futex에 수행할 연산은 `futex_op` 인자로 지정합니다. `val`은 `futex_op`에 따라 의미와 용도가 달라지는 값입니다.

나머지 인자(`timeout`, `uaddr2`, `val3`)는 아래에서 설명할 일부 futex 연산에서만 필요합니다. 필요하지 않은 인자는 무시됩니다.

몇몇 블로킹 연산에서 `timeout` 인자는 연산의 타임아웃을 지정하는 `timespec` 구조체를 가리키는 포인터입니다. 그러나 위 프로토타입과 달리, 일부 연산에서는 이 인자의 하위 4바이트를 연산마다 의미가 정해지는 정수로 사용합니다. 이런 연산에서 커널은 `timeout` 값을 먼저 `unsigned long`으로, 그다음 `uint32_t`로 캐스트합니다. 이 페이지의 나머지 부분에서는 이렇게 해석된 인자를 `val2`라고 부릅니다.

`uaddr2` 인자가 필요한 경우, 이는 연산이 사용하는 두 번째 futex word를 가리키는 포인터입니다.

마지막 정수 인자 `val3`의 해석은 연산에 따라 다릅니다.

### futex 연산 (Futex operations)

`futex_op` 인자는 두 부분으로 이루어집니다. 수행할 연산을 지정하는 **명령**과, 연산의 동작을 바꾸는 0개 이상의 **옵션**을 비트 OR한 값입니다. `futex_op`에 포함할 수 있는 옵션은 다음과 같습니다.

#### `FUTEX_PRIVATE_FLAG` (Linux 2.6.22부터)

이 옵션 비트는 모든 futex 연산에 사용할 수 있습니다. futex가 프로세스 전용(process-private)이며 다른 프로세스와 공유되지 않는다는 것(즉 같은 프로세스의 스레드들 사이의 동기화에만 쓰인다는 것)을 커널에 알려 줍니다. 이를 통해 커널은 추가적인 성능 최적화를 할 수 있습니다.

편의를 위해 `<linux/futex.h>`는 아래 나열된 모든 연산에 대해, `FUTEX_PRIVATE_FLAG`를 OR한 값에 해당하는 `_PRIVATE` 접미사 상수들을 정의합니다. 따라서 `FUTEX_WAIT_PRIVATE`, `FUTEX_WAKE_PRIVATE` 등이 있습니다.

#### `FUTEX_CLOCK_REALTIME` (Linux 2.6.28부터)

이 옵션 비트는 `FUTEX_WAIT_BITSET`, `FUTEX_WAIT_REQUEUE_PI`, (Linux 4.5부터) `FUTEX_WAIT`, (Linux 5.14부터) `FUTEX_LOCK_PI2` 연산에서만 사용할 수 있습니다.

이 옵션이 설정되면 커널은 타임아웃을 `CLOCK_REALTIME` 시계 기준으로 측정합니다.

설정되지 않으면 커널은 타임아웃을 `CLOCK_MONOTONIC` 시계 기준으로 측정합니다.

`futex_op`에 지정하는 연산은 다음 중 하나입니다.

#### `FUTEX_WAIT` (Linux 2.6.0부터)

이 연산은 주소 `uaddr`가 가리키는 futex word의 값이 여전히 기대값 `val`인지 검사하고, 그렇다면 그 futex word에 대한 `FUTEX_WAKE` 연산을 기다리며 잠듭니다. futex word 값을 읽는 것은 원자적 메모리 접근(즉 해당 아키텍처의 원자적 기계 명령 사용)입니다. 이 읽기, 기대값과의 비교, 잠들기 시작은 원자적으로 수행되며, 같은 futex word에 대한 다른 futex 연산들과 전순서 관계를 가집니다. 스레드가 잠들기 시작하면 그 스레드는 이 futex word의 **대기자(waiter)**로 간주됩니다. futex 값이 `val`과 다르면 호출은 즉시 `EAGAIN` 오류로 실패합니다.

기대값과 비교하는 목적은 **깨우기 신호 유실(lost wake-up)을 막는 것**입니다. 호출한 스레드가 이전 값을 보고 블록하기로 결정한 뒤에 다른 스레드가 futex word 값을 바꾸고, 그 값 변경 후이자 이 `FUTEX_WAIT` 연산 전에 `FUTEX_WAKE` 연산(또는 비슷한 깨우기)을 실행했다면, 호출한 스레드는 값이 바뀐 것을 관찰하고 잠들지 않습니다.

`timeout`이 NULL이 아니면, 가리키는 구조체가 대기 타임아웃을 지정합니다. (이 간격은 시스템 시계 단위로 올림되며, 일찍 만료되지 않는 것이 보장됩니다.) 타임아웃은 기본적으로 `CLOCK_MONOTONIC` 시계로 측정되지만, Linux 4.5부터는 `futex_op`에 `FUTEX_CLOCK_REALTIME`을 지정하여 `CLOCK_REALTIME` 시계를 선택할 수 있습니다. `timeout`이 NULL이면 호출은 무기한 블록합니다.

*참고*: `FUTEX_WAIT`에서 `timeout`은 **상대값**으로 해석됩니다. `timeout`을 절대값으로 해석하는 다른 futex 연산들과 다른 점입니다. 절대 타임아웃을 갖는 `FUTEX_WAIT`와 같은 동작을 원하면 `val3`에 `FUTEX_BITSET_MATCH_ANY`를 지정한 `FUTEX_WAIT_BITSET`을 사용하십시오.

`uaddr2`와 `val3` 인자는 무시됩니다.

#### `FUTEX_WAKE` (Linux 2.6.0부터)

이 연산은 주소 `uaddr`의 futex word에서 (예: `FUTEX_WAIT` 안에서) 기다리고 있는 대기자를 최대 `val`개까지 깨웁니다. `val`에는 보통 1(대기자 하나만 깨움)이나 `INT_MAX`(모든 대기자를 깨움)를 지정합니다. 어떤 대기자가 깨어나는지에 대해서는 아무것도 보장하지 않습니다. (예를 들어 스케줄링 우선순위가 높은 대기자가 낮은 대기자보다 먼저 깨어난다는 보장은 없습니다.)

`timeout`, `uaddr2`, `val3` 인자는 무시됩니다.

#### `FUTEX_FD` (Linux 2.6.0부터 Linux 2.6.25까지)

이 연산은 `uaddr`의 futex와 연결된 파일 디스크립터를 만듭니다. 호출자는 사용 후 반환된 파일 디스크립터를 닫아야 합니다. 다른 프로세스나 스레드가 그 futex word에 `FUTEX_WAKE`를 수행하면, 이 파일 디스크립터는 `select(2)`, `poll(2)`, `epoll(7)`에서 읽기 가능 상태로 표시됩니다.

이 파일 디스크립터로 비동기 알림을 받을 수 있습니다. `val`이 0이 아니면, 다른 프로세스나 스레드가 `FUTEX_WAKE`를 실행할 때 호출자는 `val`로 넘긴 시그널 번호를 받습니다.

`timeout`, `uaddr2`, `val3` 인자는 무시됩니다.

본질적으로 경쟁 조건(race)을 안고 있었기 때문에 `FUTEX_FD`는 Linux 2.6.26부터 제거되었습니다.

#### `FUTEX_REQUEUE` (Linux 2.6.0부터)

이 연산은 `FUTEX_CMP_REQUEUE`(아래 참고)와 같은 작업을 수행하지만, `val3` 값을 이용한 검사를 하지 않습니다. (`val3` 인자는 무시됩니다.)

#### `FUTEX_CMP_REQUEUE` (Linux 2.6.7부터)

이 연산은 먼저 `uaddr` 위치에 여전히 `val3` 값이 들어 있는지 검사합니다. 그렇지 않으면 `EAGAIN` 오류로 실패합니다. 그렇다면 `uaddr`의 futex에서 기다리는 대기자를 최대 `val`개까지 깨웁니다. 대기자가 `val`개보다 많으면, 나머지 대기자는 원본 futex(`uaddr`)의 대기 큐에서 제거되어 대상 futex(`uaddr2`)의 대기 큐로 옮겨집니다. `val2` 인자는 `uaddr2`의 futex로 옮길(requeue) 대기자 수의 상한을 지정합니다.

`uaddr`에서 읽는 것은 원자적 메모리 접근(즉 해당 아키텍처의 원자적 기계 명령 사용)입니다. 이 읽기, `val3`과의 비교, 대기자 재배치는 원자적으로 수행되며, 같은 futex word에 대한 다른 연산들과 전순서 관계를 가집니다.

`val`에는 보통 0이나 1을 지정합니다. (`INT_MAX`를 지정하는 것은 의미가 없습니다. `FUTEX_CMP_REQUEUE`가 `FUTEX_WAKE`와 같아지기 때문입니다.) `val2`로 지정하는 상한값은 보통 1이나 `INT_MAX`입니다. (0을 지정하는 것은 의미가 없습니다. `FUTEX_CMP_REQUEUE`가 `FUTEX_WAIT`와 같아지기 때문입니다.)

`FUTEX_CMP_REQUEUE`는 이전의 `FUTEX_REQUEUE`를 대체하기 위해 추가되었습니다. 차이점은 `uaddr`의 값을 검사함으로써 특정 조건에서만 재배치가 일어나도록 보장할 수 있다는 점이며, 이를 통해 일부 사용 사례에서 경쟁 조건을 피할 수 있습니다.

`FUTEX_REQUEUE`와 `FUTEX_CMP_REQUEUE`는 깨어난 대기자들이 모두 다른 futex를 획득해야 하는 경우에 `FUTEX_WAKE`를 쓰면 생길 수 있는 "thundering herd"(한꺼번에 몰려 깨어나는) 현상을 피하는 데 쓸 수 있습니다. 여러 대기자 스레드가 futex로 구현된 대기 큐 B에서 기다리는 다음 상황을 생각해 봅시다.

```c
lock(A)
while (!check_value(V)) {
    unlock(A);
    block_on(B);
    lock(A);
};
unlock(A);
```

깨우는 스레드가 `FUTEX_WAKE`를 사용하면 B에서 기다리던 모든 대기자가 깨어나서 모두 락 A를 얻으려고 합니다. 하지만 이렇게 모든 스레드를 깨우는 것은 무의미합니다. 하나를 제외한 모든 스레드가 곧바로 다시 락 A에서 블록되기 때문입니다. 반면 requeue 연산은 대기자 하나만 깨우고 나머지 대기자는 락 A로 옮깁니다. 깨어난 대기자가 A를 해제하면 다음 대기자가 진행할 수 있습니다.

#### `FUTEX_WAKE_OP` (Linux 2.6.14부터)

이 연산은 둘 이상의 futex를 동시에 다뤄야 하는 일부 사용자 공간 사용 사례를 지원하기 위해 추가되었습니다. 가장 대표적인 예는 `pthread_cond_signal(3)`의 구현입니다. 여기서는 mutex 구현에 쓰이는 futex와, 조건 변수에 연결된 대기 큐 구현에 쓰이는 futex, 두 개에 대한 연산이 필요합니다. `FUTEX_WAKE_OP`를 사용하면 이런 경우를 높은 경합이나 잦은 컨텍스트 스위칭 없이 구현할 수 있습니다.

`FUTEX_WAKE_OP` 연산은 다음 코드를, 넘겨받은 두 futex word 중 어느 쪽에 대한 다른 futex 연산들과도 전순서를 이루도록 원자적으로 실행하는 것과 같습니다.

```c
uint32_t oldval = *(uint32_t *) uaddr2;
*(uint32_t *) uaddr2 = oldval op oparg;
futex(uaddr, FUTEX_WAKE, val, 0, 0, 0);
if (oldval cmp cmparg)
    futex(uaddr2, FUTEX_WAKE, val2, 0, 0, 0);
```

즉 `FUTEX_WAKE_OP`는 다음을 수행합니다.

- `uaddr2`에 있는 futex word의 원래 값을 저장하고, `uaddr2`의 futex 값을 바꾸는 연산을 수행합니다. 이는 원자적 read-modify-write 메모리 접근(즉 해당 아키텍처의 원자적 기계 명령 사용)입니다.
- `uaddr`의 futex word에 대한 futex에서 대기자를 최대 `val`개까지 깨웁니다.
- `uaddr2`의 futex word 원래 값에 대한 검사 결과에 따라, `uaddr2`의 futex word에 대한 futex에서 대기자를 최대 `val2`개까지 깨웁니다.

수행할 연산과 비교는 `val3` 인자의 비트에 인코딩됩니다. 그림으로 나타내면 다음과 같습니다.

```
+---+---+-----------+-----------+
|op |cmp|   oparg   |  cmparg   |
+---+---+-----------+-----------+
  4   4       12          12    <== 비트 수
```

코드로 표현하면 다음과 같습니다.

```c
#define FUTEX_OP(op, oparg, cmp, cmparg) \
                (((op & 0xf) << 28) | \
                ((cmp & 0xf) << 24) | \
                ((oparg & 0xfff) << 12) | \
                (cmparg & 0xfff))
```

위에서 `op`와 `cmp`는 각각 아래에 나열된 코드 중 하나입니다. `oparg`와 `cmparg` 구성 요소는 아래에서 따로 언급하는 경우를 제외하면 리터럴 숫자 값입니다.

`op` 구성 요소는 다음 값 중 하나입니다.

```c
FUTEX_OP_SET        0  /* uaddr2 = oparg; */
FUTEX_OP_ADD        1  /* uaddr2 += oparg; */
FUTEX_OP_OR         2  /* uaddr2 |= oparg; */
FUTEX_OP_ANDN       3  /* uaddr2 &= ~oparg; */
FUTEX_OP_XOR        4  /* uaddr2 ^= oparg; */
```

추가로, 다음 값을 `op`에 비트 OR하면 피연산자로 `(1 << oparg)`가 사용됩니다.

```c
FUTEX_OP_ARG_SHIFT  8  /* 피연산자로 (1 << oparg) 사용 */
```

`cmp` 필드는 다음 중 하나입니다.

```c
FUTEX_OP_CMP_EQ     0  /* if (oldval == cmparg) 깨움 */
FUTEX_OP_CMP_NE     1  /* if (oldval != cmparg) 깨움 */
FUTEX_OP_CMP_LT     2  /* if (oldval < cmparg) 깨움 */
FUTEX_OP_CMP_LE     3  /* if (oldval <= cmparg) 깨움 */
FUTEX_OP_CMP_GT     4  /* if (oldval > cmparg) 깨움 */
FUTEX_OP_CMP_GE     5  /* if (oldval >= cmparg) 깨움 */
```

`FUTEX_WAKE_OP`의 반환값은 futex `uaddr`에서 깨어난 대기자 수와 futex `uaddr2`에서 깨어난 대기자 수의 합입니다.

#### `FUTEX_WAIT_BITSET` (Linux 2.6.25부터)

이 연산은 `FUTEX_WAIT`와 같지만, `val3`을 이용해 32비트 비트 마스크를 커널에 넘긴다는 점이 다릅니다. 이 비트 마스크는 최소 한 비트가 설정되어 있어야 하며, 대기자의 커널 내부 상태에 저장됩니다. 자세한 내용은 `FUTEX_WAKE_BITSET` 설명을 참고하십시오.

`timeout`이 NULL이 아니면, 가리키는 구조체가 대기 연산의 **절대** 타임아웃을 지정합니다. `timeout`이 NULL이면 연산은 무기한 블록할 수 있습니다.

`uaddr2` 인자는 무시됩니다.

#### `FUTEX_WAKE_BITSET` (Linux 2.6.25부터)

이 연산은 `FUTEX_WAKE`와 같지만, `val3` 인자를 이용해 32비트 비트 마스크를 커널에 넘긴다는 점이 다릅니다. 이 비트 마스크는 최소 한 비트가 설정되어 있어야 하며, 어떤 대기자를 깨울지 고르는 데 쓰입니다. 선택은 "wake" 비트 마스크(즉 `val3` 값)와 대기자의 커널 내부 상태에 저장된 비트 마스크(`FUTEX_WAIT_BITSET`으로 설정된 "wait" 비트 마스크)를 비트 AND하여 이루어집니다. AND 결과가 0이 아닌 대기자는 모두 깨어나고, 나머지 대기자는 계속 잠들어 있습니다.

`FUTEX_WAIT_BITSET`과 `FUTEX_WAKE_BITSET`을 쓰면 같은 futex에서 블록된 여러 대기자 중 일부만 골라 깨울 수 있습니다. 그러나 사용 사례에 따라서는 futex 하나에서 이 비트 마스크 다중화 기능을 쓰는 것이 단순히 futex 여러 개를 쓰는 것보다 비효율적일 수 있다는 점에 유의하십시오. 비트 마스크 다중화를 쓰면 커널이 깨어날 필요가 없는 대기자(즉 "wait" 비트 마스크에 해당 비트가 설정되지 않은 대기자)까지 포함해 그 futex의 모든 대기자를 검사해야 하기 때문입니다.

비트 마스크의 32비트가 모두 설정된 값에 해당하는 상수 `FUTEX_BITSET_MATCH_ANY`를 `FUTEX_WAIT_BITSET`과 `FUTEX_WAKE_BITSET`의 `val3` 인자로 쓸 수 있습니다. `timeout` 인자 처리 방식의 차이를 제외하면, `FUTEX_WAIT` 연산은 `val3`을 `FUTEX_BITSET_MATCH_ANY`로 지정한 `FUTEX_WAIT_BITSET`과 같습니다. 즉 어떤 깨우는 쪽이든 깨울 수 있게 합니다. `FUTEX_WAKE` 연산은 `val3`을 `FUTEX_BITSET_MATCH_ANY`로 지정한 `FUTEX_WAKE_BITSET`과 같습니다. 즉 어떤 대기자든 깨웁니다.

`uaddr2`와 `timeout` 인자는 무시됩니다.

### 우선순위 상속 futex (Priority-inheritance futexes)

리눅스는 일반 futex 락에서 생길 수 있는 우선순위 역전 문제를 다루기 위해 우선순위 상속(PI) futex를 지원합니다. 우선순위 역전이란, 높은 우선순위 태스크가 낮은 우선순위 태스크가 잡고 있는 락을 기다리며 블록되어 있는 동안, 중간 우선순위 태스크들이 계속해서 낮은 우선순위 태스크를 CPU에서 선점해 버리는 문제입니다. 그 결과 낮은 우선순위 태스크는 락을 해제하는 쪽으로 전혀 진행하지 못하고, 높은 우선순위 태스크는 계속 블록된 상태로 남습니다.

우선순위 상속은 우선순위 역전 문제를 다루는 메커니즘입니다. 이 메커니즘에서는 높은 우선순위 태스크가 낮은 우선순위 태스크가 잡은 락 때문에 블록되면, 낮은 우선순위 태스크의 우선순위를 일시적으로 높은 우선순위 태스크 수준으로 올립니다. 그러면 중간 수준의 태스크에게 선점당하지 않고 락 해제를 향해 진행할 수 있습니다. 효과를 보려면 우선순위 상속은 전이적(transitive)이어야 합니다. 즉 높은 우선순위 태스크가 더 낮은 우선순위 태스크의 락에서 블록되었는데, 그 태스크 역시 다른 중간 우선순위 태스크의 락에서 블록되어 있다면(임의 길이의 사슬에서도 마찬가지로), 그 태스크들 모두(더 일반적으로는 락 사슬에 있는 모든 태스크)의 우선순위가 높은 우선순위 태스크와 같은 수준으로 올라가야 합니다.

사용자 공간 관점에서 futex를 PI 인식(PI-aware) futex로 만드는 것은, futex word 값에 대한 사용자 공간과 커널 사이의 정책 합의(아래 설명)와 아래에서 설명할 PI-futex 연산의 사용입니다. (앞에서 설명한 다른 futex 연산들과 달리, PI-futex 연산은 매우 특정한 IPC 메커니즘을 구현하기 위해 설계되었습니다.)

아래에서 설명할 PI-futex 연산은 futex word 값의 사용 방식에 정책을 강제한다는 점에서 다른 futex 연산과 다릅니다.

- 락이 획득되지 않았으면 futex word 값은 0이어야 합니다.
- 락이 획득되었으면 futex word 값은 소유 스레드의 스레드 ID(TID; `gettid(2)` 참고)여야 합니다.
- 락이 소유되어 있고 락을 두고 경합하는 스레드가 있으면, futex word 값에 `FUTEX_WAITERS` 비트가 설정되어 있어야 합니다. 즉 값은 다음과 같습니다.

  ```
  FUTEX_WAITERS | TID
  ```

  (PI futex word가 소유자 없이 `FUTEX_WAITERS`만 설정된 상태는 유효하지 않다는 점에 유의하십시오.)

이 정책이 적용되면, 사용자 공간 애플리케이션은 사용자 모드에서 실행되는 원자 명령(예: x86 아키텍처의 `cmpxchg` 같은 compare-and-swap 연산)으로 획득되지 않은 락을 얻거나 락을 해제할 수 있습니다. 락 획득은 단순히 compare-and-swap으로 이전 값이 0이면 futex word 값을 호출자의 TID로 원자적으로 설정하는 것입니다. 락 해제는 compare-and-swap으로 이전 값이 기대한 TID이면 futex word 값을 0으로 설정하는 것입니다.

futex가 이미 획득된 상태(즉 0이 아닌 값)이면, 대기자는 `FUTEX_LOCK_PI`나 `FUTEX_LOCK_PI2` 연산을 사용해 락을 얻어야 합니다. 다른 스레드가 락을 기다리고 있으면 futex 값에 `FUTEX_WAITERS` 비트가 설정되며, 이 경우 락 소유자는 `FUTEX_UNLOCK_PI` 연산을 사용해 락을 해제해야 합니다.

호출자가 커널로 들어갈 수밖에 없는 경우(즉 `futex()` 호출이 필요한 경우), 호출자는 이른바 RT-mutex를 직접 다루게 됩니다. RT-mutex는 필요한 우선순위 상속 의미를 구현하는 커널 잠금 메커니즘입니다. RT-mutex를 획득한 후, 호출한 스레드가 사용자 공간으로 돌아가기 전에 futex 값이 그에 맞게 갱신됩니다.

커널이 사용자 공간으로 돌아가기 **전에** futex word 값을 갱신한다는 점이 중요합니다. (이렇게 해야 futex word 값이 소유자가 있는데 값이 0이라거나, 대기자가 있는데 `FUTEX_WAITERS` 비트가 설정되지 않았다거나 하는 유효하지 않은 상태로 끝날 가능성이 없어집니다.)

futex에 연결된 RT-mutex가 커널에 있는데(즉 블록된 대기자가 있는데) futex/RT-mutex의 소유자가 예기치 않게 종료되면, 커널은 RT-mutex를 정리하고 다음 대기자에게 넘깁니다. 이때 사용자 공간 값도 그에 맞게 갱신되어야 합니다. 이것이 필요하다는 것을 알리기 위해 커널은 futex word에 새 소유자의 스레드 ID와 함께 `FUTEX_OWNER_DIED` 비트를 설정합니다. 사용자 공간은 `FUTEX_OWNER_DIED` 비트가 있는지로 이 상황을 감지할 수 있으며, 죽은 소유자가 남긴 오래된 상태를 정리할 책임은 사용자 공간에 있습니다.

PI futex는 `futex_op`에 아래 값 중 하나를 지정하여 다룹니다. PI futex 연산은 짝을 이루어 사용해야 하며, 몇 가지 추가 요구 사항이 있다는 점에 유의하십시오.

- `FUTEX_LOCK_PI`, `FUTEX_LOCK_PI2`, `FUTEX_TRYLOCK_PI`는 `FUTEX_UNLOCK_PI`와 짝을 이룹니다. `FUTEX_UNLOCK_PI`는 값 정책에 따라 호출한 스레드가 소유한 futex에 대해서만 호출해야 하며, 그렇지 않으면 `EPERM` 오류가 발생합니다.
- `FUTEX_WAIT_REQUEUE_PI`는 `FUTEX_CMP_REQUEUE_PI`와 짝을 이룹니다. 이는 PI가 아닌 futex에서 별개의 PI futex로 수행해야 합니다(그렇지 않으면 `EINVAL` 오류). 또한 `val`(깨울 대기자 수)은 1이어야 합니다(그렇지 않으면 `EINVAL` 오류).

PI futex 연산은 다음과 같습니다.

#### `FUTEX_LOCK_PI` (Linux 2.6.18부터)

이 연산은 사용자 모드 원자 명령으로 락 획득을 시도했으나 futex word가 0이 아닌 값이라서, 구체적으로는 락 소유자의 (PID 네임스페이스별) TID가 들어 있어서 실패한 뒤에 사용합니다.

이 연산은 주소 `uaddr`의 futex word 값을 검사합니다. 값이 0이면 커널은 futex 값을 호출자의 TID로 원자적으로 설정하려고 시도합니다. futex word 값이 0이 아니면 커널은 `FUTEX_WAITERS` 비트를 원자적으로 설정합니다. 이는 futex 소유자에게 futex 값을 0으로 설정하는 방식으로는 사용자 공간에서 원자적으로 futex를 해제할 수 없다는 것을 알리는 신호입니다. 그다음 커널은 다음을 수행합니다.

1. 소유자 TID에 해당하는 스레드를 찾으려고 시도합니다.
2. 소유자를 대신해 커널 상태를 만들거나 재사용합니다. (첫 번째 대기자라면 이 futex에 대한 커널 상태가 없으므로, RT-mutex를 잠그는 것으로 커널 상태를 만들고 futex 소유자를 RT-mutex의 소유자로 만듭니다. 기존 대기자가 있으면 기존 상태를 재사용합니다.)
3. 대기자를 futex에 붙입니다(즉 대기자를 RT-mutex 대기자 목록에 넣습니다).

대기자가 둘 이상이면 대기자는 우선순위 내림차순으로 큐에 들어갑니다. (우선순위 순서에 대한 정보는 `sched(7)`의 `SCHED_DEADLINE`, `SCHED_FIFO`, `SCHED_RR` 스케줄링 정책 설명을 참고하십시오.) 소유자는 대기자의 CPU 대역폭(대기자가 `SCHED_DEADLINE` 정책으로 스케줄링되는 경우)이나 대기자의 우선순위(대기자가 `SCHED_RR`이나 `SCHED_FIFO` 정책으로 스케줄링되는 경우)를 상속받습니다. 이 상속은 중첩 잠금의 경우 락 사슬을 따라가며, 데드락 감지도 수행합니다.

`timeout` 인자는 락 시도의 타임아웃을 지정합니다. `timeout`이 NULL이 아니면, 가리키는 구조체가 `CLOCK_REALTIME` 시계 기준의 **절대** 타임아웃을 지정합니다. `timeout`이 NULL이면 연산은 무기한 블록합니다.

`uaddr2`, `val`, `val3` 인자는 무시됩니다.

#### `FUTEX_LOCK_PI2` (Linux 5.14부터)

이 연산은 `FUTEX_LOCK_PI`와 같지만, `timeout`을 측정하는 시계를 선택할 수 있다는 점이 다릅니다. 기본적으로 `timeout`에 지정된 (절대) 타임아웃은 `CLOCK_MONOTONIC` 시계 기준으로 측정되지만, `futex_op`에 `FUTEX_CLOCK_REALTIME` 플래그를 지정하면 `CLOCK_REALTIME` 시계 기준으로 측정됩니다.

#### `FUTEX_TRYLOCK_PI` (Linux 2.6.18부터)

이 연산은 `uaddr`의 락 획득을 시도합니다. futex word가 0이 아니어서 사용자 공간의 원자적 획득이 성공하지 못했을 때 호출합니다.

커널은 사용자 공간보다 더 많은 상태 정보에 접근할 수 있기 때문에, futex word(즉 사용자 공간이 접근할 수 있는 상태 정보)에 오래된 상태(`FUTEX_WAITERS` 및/또는 `FUTEX_OWNER_DIED`)가 들어 있는 경우에도 커널이 수행하면 락 획득에 성공할 수 있습니다. 이는 futex 소유자가 죽었을 때 생길 수 있습니다. 사용자 공간은 이 상황을 경쟁 조건 없이 처리할 수 없지만, 커널은 이를 바로잡고 futex를 획득할 수 있습니다.

`uaddr2`, `val`, `timeout`, `val3` 인자는 무시됩니다.

#### `FUTEX_UNLOCK_PI` (Linux 2.6.18부터)

이 연산은 `uaddr` 인자로 주어진 futex 주소에서 `FUTEX_LOCK_PI`나 `FUTEX_LOCK_PI2`로 기다리고 있는 대기자 중 우선순위가 가장 높은 대기자를 깨웁니다.

`uaddr`의 사용자 공간 값을 (소유자의) TID에서 0으로 원자적으로 바꿀 수 없을 때 호출합니다.

`uaddr2`, `val`, `timeout`, `val3` 인자는 무시됩니다.

#### `FUTEX_CMP_REQUEUE_PI` (Linux 2.6.31부터)

이 연산은 `FUTEX_CMP_REQUEUE`의 PI 인식 변형입니다. `uaddr`에서 `FUTEX_WAIT_REQUEUE_PI`로 블록된 대기자들을 PI가 아닌 원본 futex(`uaddr`)에서 PI 대상 futex(`uaddr2`)로 옮깁니다.

`FUTEX_CMP_REQUEUE`처럼 이 연산은 `uaddr`의 futex에서 기다리는 대기자를 최대 `val`개까지 깨웁니다. 그러나 `FUTEX_CMP_REQUEUE_PI`에서는 `val`이 반드시 1이어야 합니다(주된 목적이 thundering herd를 피하는 것이기 때문입니다). 나머지 대기자는 원본 futex(`uaddr`)의 대기 큐에서 제거되어 대상 futex(`uaddr2`)의 대기 큐에 추가됩니다.

`val2`와 `val3` 인자는 `FUTEX_CMP_REQUEUE`에서와 같은 목적으로 쓰입니다.

#### `FUTEX_WAIT_REQUEUE_PI` (Linux 2.6.31부터)

PI가 아닌 futex(`uaddr`)에서 기다리다가, (다른 태스크의 `FUTEX_CMP_REQUEUE_PI` 연산을 통해) PI futex(`uaddr2`)로 옮겨질 수 있습니다. `uaddr`에서의 대기 연산은 `FUTEX_WAIT`와 같습니다.

다른 태스크의 `FUTEX_WAKE` 연산으로 대기자가 `uaddr2`로 옮겨지지 않고 `uaddr`의 대기에서 빠질 수도 있습니다. 이 경우 `FUTEX_WAIT_REQUEUE_PI` 연산은 `EAGAIN` 오류로 실패합니다.

`timeout`이 NULL이 아니면, 가리키는 구조체가 대기 연산의 **절대** 타임아웃을 지정합니다. `timeout`이 NULL이면 연산은 무기한 블록할 수 있습니다.

`val3` 인자는 무시됩니다.

`FUTEX_WAIT_REQUEUE_PI`와 `FUTEX_CMP_REQUEUE_PI`는 상당히 특정한 사용 사례, 즉 우선순위 상속을 인식하는 POSIX 스레드 조건 변수를 지원하기 위해 추가되었습니다. 사용자 공간과 커널이 동기화된 상태를 유지하도록 이 두 연산은 항상 짝을 이루어 사용해야 한다는 것이 기본 생각입니다. 그래서 `FUTEX_WAIT_REQUEUE_PI` 연산에서 사용자 공간 애플리케이션은 `FUTEX_CMP_REQUEUE_PI` 연산에서 일어날 재배치의 대상을 미리 지정합니다.

---

## 반환값 (RETURN VALUE)

오류가 발생하면 (그리고 `futex()`를 `syscall(2)`로 호출했다고 가정하면) 모든 연산은 -1을 반환하고 오류를 나타내도록 `errno`를 설정합니다.

성공 시 반환값은 연산에 따라 다르며, 다음과 같습니다.

| 연산 | 성공 시 반환값 |
|---|---|
| `FUTEX_WAIT` | 호출자가 깨어났으면 0을 반환합니다. 깨우기는 이전에 우연히 같은 futex word 메모리 위치를 썼던 무관한 코드의 일반적인 futex 사용 패턴 때문에도 일어날 수 있다는 점에 유의하십시오(예: 일반적인 futex 기반 Pthreads mutex 구현은 일부 조건에서 이런 일을 일으킬 수 있습니다). 따라서 호출자는 반환값 0이 **가짜 깨우기(spurious wake-up)**일 수 있다고 항상 보수적으로 가정하고, 계속 블록할지 여부는 futex word 값(즉 사용자 공간 동기화 체계)으로 판단해야 합니다. |
| `FUTEX_WAKE` | 깨어난 대기자 수를 반환합니다. |
| `FUTEX_FD` | futex와 연결된 새 파일 디스크립터를 반환합니다. |
| `FUTEX_REQUEUE` | 깨어난 대기자 수를 반환합니다. |
| `FUTEX_CMP_REQUEUE` | 깨어났거나 `uaddr2`의 futex word에 대한 futex로 옮겨진 대기자의 총수를 반환합니다. 이 값이 `val`보다 크면, 그 차이가 `uaddr2`의 futex로 옮겨진 대기자 수입니다. |
| `FUTEX_WAKE_OP` | 깨어난 대기자의 총수를 반환합니다. 이는 `uaddr`과 `uaddr2`의 futex word에 대한 두 futex에서 깨어난 대기자 수의 합입니다. |
| `FUTEX_WAIT_BITSET` | 호출자가 깨어났으면 0을 반환합니다. 실제로 이를 올바르게 해석하는 방법은 `FUTEX_WAIT`를 참고하십시오. |
| `FUTEX_WAKE_BITSET` | 깨어난 대기자 수를 반환합니다. |
| `FUTEX_LOCK_PI` | futex를 성공적으로 잠갔으면 0을 반환합니다. |
| `FUTEX_LOCK_PI2` | futex를 성공적으로 잠갔으면 0을 반환합니다. |
| `FUTEX_TRYLOCK_PI` | futex를 성공적으로 잠갔으면 0을 반환합니다. |
| `FUTEX_UNLOCK_PI` | futex를 성공적으로 해제했으면 0을 반환합니다. |
| `FUTEX_CMP_REQUEUE_PI` | 깨어났거나 `uaddr2`의 futex word에 대한 futex로 옮겨진 대기자의 총수를 반환합니다. 이 값이 `val`보다 크면, 그 차이가 `uaddr2`의 futex로 옮겨진 대기자 수입니다. |
| `FUTEX_WAIT_REQUEUE_PI` | 호출자가 `uaddr2`의 futex word에 대한 futex로 성공적으로 옮겨졌으면 0을 반환합니다. |

---

## 오류 (ERRORS)

**`EACCES`**
futex word 메모리에 대한 읽기 권한이 없습니다.

**`EAGAIN`**
(`FUTEX_WAIT`, `FUTEX_WAIT_BITSET`, `FUTEX_WAIT_REQUEUE_PI`) 호출 시점에 `uaddr`가 가리키는 값이 기대값 `val`과 같지 않았습니다.

*참고*: 리눅스에서 기호 이름 `EAGAIN`과 `EWOULDBLOCK`(둘 다 커널 futex 코드의 서로 다른 부분에서 나타남)은 같은 값입니다.

**`EAGAIN`**
(`FUTEX_CMP_REQUEUE`, `FUTEX_CMP_REQUEUE_PI`) `uaddr`가 가리키는 값이 기대값 `val3`과 같지 않습니다.

**`EAGAIN`**
(`FUTEX_LOCK_PI`, `FUTEX_LOCK_PI2`, `FUTEX_TRYLOCK_PI`, `FUTEX_CMP_REQUEUE_PI`) `uaddr`(`FUTEX_CMP_REQUEUE_PI`의 경우 `uaddr2`)의 futex 소유자 스레드 ID가 종료하려는 중이지만, 아직 내부 상태 정리를 처리하지 않았습니다. 다시 시도하십시오.

**`EDEADLK`**
(`FUTEX_LOCK_PI`, `FUTEX_LOCK_PI2`, `FUTEX_TRYLOCK_PI`, `FUTEX_CMP_REQUEUE_PI`) `uaddr`의 futex word가 이미 호출자에 의해 잠겨 있습니다.

**`EDEADLK`**
(`FUTEX_CMP_REQUEUE_PI`) `uaddr2`의 futex word에 대한 PI futex로 대기자를 옮기는 도중 커널이 데드락을 감지했습니다.

**`EFAULT`**
필수 포인터 인자(즉 `uaddr`, `uaddr2`, `timeout`)가 유효한 사용자 공간 주소를 가리키지 않습니다.

**`EINTR`**
`FUTEX_WAIT`나 `FUTEX_WAIT_BITSET` 연산이 시그널에 의해 중단되었습니다(`signal(7)` 참고). Linux 2.6.22 이전 커널에서는 가짜 깨우기에서도 이 오류가 반환될 수 있었지만, Linux 2.6.22부터는 더 이상 그렇지 않습니다.

**`EINVAL`**
`futex_op`의 연산이 타임아웃을 사용하는 연산인데, 넘겨받은 `timeout` 인자가 유효하지 않습니다(`tv_sec`이 0보다 작거나, `tv_nsec`이 1,000,000,000보다 작지 않음).

**`EINVAL`**
`futex_op`에 지정된 연산이 포인터 `uaddr`와 `uaddr2` 중 하나 또는 둘 다를 사용하는데, 그중 하나가 유효한 객체를 가리키지 않습니다. 즉 주소가 4바이트 정렬되어 있지 않습니다.

**`EINVAL`**
(`FUTEX_WAIT_BITSET`, `FUTEX_WAKE_BITSET`) `val3`으로 넘긴 비트 마스크가 0입니다.

**`EINVAL`**
(`FUTEX_CMP_REQUEUE_PI`) `uaddr`과 `uaddr2`가 같습니다(즉 같은 futex로 옮기려고 시도했습니다).

**`EINVAL`**
(`FUTEX_FD`) `val`로 넘긴 시그널 번호가 유효하지 않습니다.

**`EINVAL`**
(`FUTEX_WAKE`, `FUTEX_WAKE_OP`, `FUTEX_WAKE_BITSET`, `FUTEX_REQUEUE`, `FUTEX_CMP_REQUEUE`) 커널이 `uaddr`의 사용자 공간 상태와 커널 상태 사이의 불일치를 감지했습니다. 즉 `uaddr`에서 `FUTEX_LOCK_PI`나 `FUTEX_LOCK_PI2`로 기다리는 대기자를 감지했습니다.

**`EINVAL`**
(`FUTEX_LOCK_PI`, `FUTEX_LOCK_PI2`, `FUTEX_TRYLOCK_PI`, `FUTEX_UNLOCK_PI`) 커널이 `uaddr`의 사용자 공간 상태와 커널 상태 사이의 불일치를 감지했습니다. 이는 상태가 손상되었거나, 커널이 `uaddr`에서 `FUTEX_WAIT`나 `FUTEX_WAIT_BITSET`으로 기다리는 대기자를 발견했다는 뜻입니다.

**`EINVAL`**
(`FUTEX_CMP_REQUEUE_PI`) 커널이 `uaddr2`의 사용자 공간 상태와 커널 상태 사이의 불일치를 감지했습니다. 즉 `uaddr2`에서 `FUTEX_WAIT`나 `FUTEX_WAIT_BITSET`으로 기다리는 대기자를 감지했습니다.

**`EINVAL`**
(`FUTEX_CMP_REQUEUE_PI`) 커널이 `uaddr`의 사용자 공간 상태와 커널 상태 사이의 불일치를 감지했습니다. 즉 `uaddr`에서 `FUTEX_WAIT`나 `FUTEX_WAIT_BITSET`으로 기다리는 대기자를 감지했습니다.

**`EINVAL`**
(`FUTEX_CMP_REQUEUE_PI`) 커널이 `uaddr`의 사용자 공간 상태와 커널 상태 사이의 불일치를 감지했습니다. 즉 `uaddr`에서 (`FUTEX_WAIT_REQUEUE_PI` 대신) `FUTEX_LOCK_PI`나 `FUTEX_LOCK_PI2`로 기다리는 대기자를 감지했습니다.

**`EINVAL`**
(`FUTEX_CMP_REQUEUE_PI`) 대기자를, 그 대기자의 짝이 되는 `FUTEX_WAIT_REQUEUE_PI` 호출에서 지정한 futex가 아닌 다른 futex로 옮기려고 시도했습니다.

**`EINVAL`**
(`FUTEX_CMP_REQUEUE_PI`) `val` 인자가 1이 아닙니다.

**`EINVAL`**
유효하지 않은 인자입니다.

**`ENFILE`**
(`FUTEX_FD`) 시스템 전체의 열린 파일 총수 제한에 도달했습니다.

**`ENOMEM`**
(`FUTEX_LOCK_PI`, `FUTEX_LOCK_PI2`, `FUTEX_TRYLOCK_PI`, `FUTEX_CMP_REQUEUE_PI`) 커널이 상태 정보를 담을 메모리를 할당할 수 없었습니다.

**`ENOSYS`**
`futex_op`에 유효하지 않은 연산이 지정되었습니다.

**`ENOSYS`**
`futex_op`에 `FUTEX_CLOCK_REALTIME` 옵션이 지정되었는데, 함께 지정된 연산이 `FUTEX_WAIT`, `FUTEX_WAIT_BITSET`, `FUTEX_WAIT_REQUEUE_PI`, `FUTEX_LOCK_PI2` 중 어느 것도 아닙니다.

**`ENOSYS`**
(`FUTEX_LOCK_PI`, `FUTEX_LOCK_PI2`, `FUTEX_TRYLOCK_PI`, `FUTEX_UNLOCK_PI`, `FUTEX_CMP_REQUEUE_PI`, `FUTEX_WAIT_REQUEUE_PI`) 실행 시간 검사 결과 해당 연산을 사용할 수 없습니다. PI-futex 연산은 모든 아키텍처에 구현되어 있지 않으며, 일부 CPU 변종에서는 지원되지 않습니다.

**`EPERM`**
(`FUTEX_LOCK_PI`, `FUTEX_LOCK_PI2`, `FUTEX_TRYLOCK_PI`, `FUTEX_CMP_REQUEUE_PI`) 호출자가 `uaddr`(`FUTEX_CMP_REQUEUE_PI`의 경우 `uaddr2`)의 futex에 자신을 붙일 수 없습니다. (사용자 공간의 상태 손상 때문일 수 있습니다.)

**`EPERM`**
(`FUTEX_UNLOCK_PI`) 호출자가 futex word가 나타내는 락을 소유하고 있지 않습니다.

**`ESRCH`**
(`FUTEX_LOCK_PI`, `FUTEX_LOCK_PI2`, `FUTEX_TRYLOCK_PI`, `FUTEX_CMP_REQUEUE_PI`) `uaddr`의 futex word에 있는 스레드 ID가 존재하지 않습니다.

**`ESRCH`**
(`FUTEX_CMP_REQUEUE_PI`) `uaddr2`의 futex word에 있는 스레드 ID가 존재하지 않습니다.

**`ETIMEDOUT`**
`futex_op`의 연산이 `timeout`에 지정된 타임아웃을 사용했는데, 연산이 끝나기 전에 타임아웃이 만료되었습니다.

---

## 버전 (VERSIONS)

futex는 Linux 2.6.0에서 처음으로 안정 커널 릴리스에 포함되었습니다.

최초의 futex 지원은 Linux 2.5.7에 병합되었지만, 위에서 설명한 것과는 의미가 달랐습니다. 이 페이지에서 설명하는 의미를 갖는 4인자 시스템 호출은 Linux 2.5.40에서 도입되었습니다. 다섯 번째 인자는 Linux 2.5.70에서, 여섯 번째 인자는 Linux 2.6.7에서 추가되었습니다.

## 표준 준수 (CONFORMING TO)

이 시스템 호출은 리눅스 전용입니다.

## 참고 사항 (NOTES)

POSIX 세마포어와 여러 POSIX 스레드 동기화 메커니즘(mutex, 조건 변수, 읽기-쓰기 락, 배리어)을 포함한 여러 고수준 프로그래밍 추상화가 futex를 이용해 구현되어 있습니다.

---

## 예제 (EXAMPLES)

아래 프로그램은 부모 프로세스와 자식 프로세스가 공유 익명 매핑 안에 있는 futex 한 쌍을 이용해 공유 자원인 터미널에 대한 접근을 동기화하는 예를 보여 줍니다. 두 프로세스는 각각 `nloops`개(명령행 인자이며 생략하면 기본값 5)의 메시지를 터미널에 쓰며, 번갈아 가며 메시지를 쓰도록 보장하는 동기화 프로토콜을 사용합니다. 이 프로그램을 실행하면 다음과 같은 출력을 볼 수 있습니다.

```
$ ./futex_demo
Parent (18534) 0
Child  (18535) 0
Parent (18534) 1
Child  (18535) 1
Parent (18534) 2
Child  (18535) 2
Parent (18534) 3
Child  (18535) 3
Parent (18534) 4
Child  (18535) 4
```

### 프로그램 소스

```c
/* futex_demo.c

   사용법: futex_demo [nloops]
                    (기본값: 5)

   부모와 자식이 공유 익명 매핑 안에 있는 futex 한 쌍을 이용해
   공유 자원인 터미널에 대한 접근을 동기화하는 프로그램에서
   futex 사용법을 보여 준다. 두 프로세스는 각각 'num-loops'개의
   메시지를 터미널에 쓰며, 번갈아 가며 메시지를 쓰도록 보장하는
   동기화 프로토콜을 사용한다.
*/
#define _GNU_SOURCE
#include <stdio.h>
#include <errno.h>
#include <stdatomic.h>
#include <stdint.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>
#include <sys/mman.h>
#include <sys/syscall.h>
#include <linux/futex.h>
#include <sys/time.h>

#define errExit(msg)    do { perror(msg); exit(EXIT_FAILURE); \
                        } while (0)

static uint32_t *futex1, *futex2, *iaddr;

static int
futex(uint32_t *uaddr, int futex_op, uint32_t val,
      const struct timespec *timeout, uint32_t *uaddr2, uint32_t val3)
{
    return syscall(SYS_futex, uaddr, futex_op, val,
                   timeout, uaddr2, val3);
}

/* 'futexp'가 가리키는 futex를 획득한다: 값이 1이 될 때까지
   기다린 다음, 값을 0으로 설정한다. */

static void
fwait(uint32_t *futexp)
{
    long s;

    /* atomic_compare_exchange_strong(ptr, oldval, newval)은
       다음과 같은 동작을 원자적으로 수행한다:

           if (*ptr == *oldval)
               *ptr = newval;

       검사 결과가 참이어서 *ptr이 갱신되었으면 true를 반환한다. */

    while (1) {

        /* futex를 사용할 수 있는가? */
        const uint32_t one = 1;
        if (atomic_compare_exchange_strong(futexp, &one, 0))
            break;      /* 그렇다 */

        /* futex를 사용할 수 없다. 기다린다. */

        s = futex(futexp, FUTEX_WAIT, 0, NULL, NULL, 0);
        if (s == -1 && errno != EAGAIN)
            errExit("futex-FUTEX_WAIT");
    }
}

/* 'futexp'가 가리키는 futex를 해제한다: futex 값이 현재 0이면
   값을 1로 설정하고 futex 대기자를 깨워서, 상대방이 fwait()에서
   블록되어 있다면 진행할 수 있게 한다. */

static void
fpost(uint32_t *futexp)
{
    long s;

    /* atomic_compare_exchange_strong()은 위의 주석에서
       설명했다. */

    const uint32_t zero = 0;
    if (atomic_compare_exchange_strong(futexp, &zero, 1)) {
        s = futex(futexp, FUTEX_WAKE, 1, NULL, NULL, 0);
        if (s  == -1)
            errExit("futex-FUTEX_WAKE");
    }
}

int
main(int argc, char *argv[])
{
    pid_t childPid;
    int nloops;

    setbuf(stdout, NULL);

    nloops = (argc > 1) ? atoi(argv[1]) : 5;

    /* futex를 담을 공유 익명 매핑을 만든다.
       futex를 프로세스 간에 공유하므로, 이후에는
       "공유" futex 연산(즉 "_PRIVATE" 접미사가 붙지 않은
       연산)을 사용한다. */

    iaddr = mmap(NULL, sizeof(*iaddr) * 2, PROT_READ | PROT_WRITE,
                MAP_ANONYMOUS | MAP_SHARED, -1, 0);
    if (iaddr == MAP_FAILED)
        errExit("mmap");

    futex1 = &iaddr[0];
    futex2 = &iaddr[1];

    *futex1 = 0;        /* 상태: 사용 불가 */
    *futex2 = 1;        /* 상태: 사용 가능 */

    /* 공유 익명 매핑을 상속받는 자식 프로세스를
       만든다. */

    childPid = fork();
    if (childPid == -1)
        errExit("fork");

    if (childPid == 0) {        /* 자식 */
        for (int j = 0; j < nloops; j++) {
            fwait(futex1);
            printf("Child  (%jd) %d\n", (intmax_t) getpid(), j);
            fpost(futex2);
        }

        exit(EXIT_SUCCESS);
    }

    /* 부모는 여기로 내려온다. */

    for (int j = 0; j < nloops; j++) {
        fwait(futex2);
        printf("Parent (%jd) %d\n", (intmax_t) getpid(), j);
        fpost(futex1);
    }

    wait(NULL);

    exit(EXIT_SUCCESS);
}
```

---

## 함께 보기 (SEE ALSO)

`get_robust_list(2)`, `restart_syscall(2)`, `pthread_mutexattr_getprotocol(3)`, `futex(7)`, `sched(7)`

다음 커널 소스 파일:

- `Documentation/pi-futex.txt`
- `Documentation/futex-requeue-pi.txt`
- `Documentation/locking/rt-mutex.txt`
- `Documentation/locking/rt-mutex-design.txt`
- `Documentation/robust-futex-ABI.txt`

Franke, H., Russell, R., and Kirwood, M., 2002. *Fuss, Futexes and Furwocks: Fast Userlevel Locking in Linux* (Ottawa Linux Symposium 2002 발표집), http://kernel.org/doc/ols/2002/ols2002-pages-479-495.pdf

Hart, D., 2009. *A futex overview and update*, http://lwn.net/Articles/360699/

Hart, D. and Guniguntala, D., 2009. *Requeue-PI: Making Glibc Condvars PI-Aware* (2009 Real-Time Linux Workshop 발표집), http://lwn.net/images/conf/rtlws11/papers/proc/p10.pdf

Drepper, U., 2011. *Futexes Are Tricky*, http://www.akkadia.org/drepper/futex.pdf

futex 예제 라이브러리: ftp://ftp.kernel.org/pub/linux/kernel/people/rusty/ 의 `futex-*.tar.bz2`

---

*Linux — 2021-08-27 — FUTEX(2)*
