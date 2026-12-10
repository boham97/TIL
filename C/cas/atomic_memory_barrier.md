# Atomic 연산과 Memory Barrier 정리

## 왜 필요한가

CPU와 컴파일러는 성능을 위해 코드 실행 순서를 바꾼다.
싱글스레드에서는 문제가 없지만, 멀티스레드에서는 다른 스레드가 예상과 다른 순서로 값을 볼 수 있다.

c11 이전에는 메모리 베리어 `__sync_synchronize()` 항상 풀베리어
```c
// 스레드 A
data = 42;       // (1)
ready = 1;       // (2)  ← CPU가 (1)보다 먼저 실행할 수 있음

// 스레드 B
if (ready == 1)  // ready는 1인데
    print(data); // data가 아직 42가 아닐 수 있음
```

순서를 바꾸는 주체는 두 곳이다:
- **컴파일러**: -O2, -O3 최적화 시 명령어 순서 재배치
- **CPU**: 파이프라인, store buffer, 비순차 실행(out-of-order execution)


## Memory Order 5단계

약한 순서 → 강한 순서

| memory order | 의미 | 용도 |
|---|---|---|
| `relaxed` | 원자성만 보장, 순서 보장 없음 | 카운터, 아직 나만 보는 데이터 |
| `acquire` | 이 읽기 이후의 연산이 위로 올라오지 못함 | load에 사용 |
| `release` | 이 쓰기 이전의 연산이 아래로 내려가지 못함 | store에 사용 |
| `acq_rel` | acquire + release 둘 다 | CAS처럼 읽기+쓰기 동시 연산 |
| `seq_cst` | 모든 스레드가 같은 순서로 봄 (전체 순서 보장) | 가장 안전, 가장 비쌈 |


## acquire / release 짝

```c
// 스레드 A (생산자)
data = 42;
atomic_store_explicit(&ready, 1, memory_order_release);
//   ↑ release: 이 위의 모든 쓰기(data=42)가 반드시 먼저 완료됨

// 스레드 B (소비자)
if (atomic_load_explicit(&ready, memory_order_acquire) == 1)
//   ↑ acquire: 이 아래의 모든 읽기(data)가 반드시 이후에 실행됨
    print(data);  // 42 보장
```

핵심 원칙:
- **다른 스레드의 쓰기를 읽을 때 → acquire**
- **다른 스레드에게 보여줄 쓰기를 할 때 → release**


## C11 Atomic 연산 목록

헤더: `#include <stdatomic.h>` (C11, `-std=c11` 이상)

### 읽기/쓰기
```c
atomic_load(&var);              // 원자적 읽기
atomic_store(&var, val);        // 원자적 쓰기
```

### 교환
```c
atomic_exchange(&var, new_val);                        // swap, 이전 값 반환
atomic_compare_exchange_strong(&var, &expected, new);  // CAS
atomic_compare_exchange_weak(&var, &expected, new);    // CAS, spurious failure 허용 (루프 안에서 더 빠를 수 있음)
```

### 산술
```c
atomic_fetch_add(&var, val);   // 더하고 이전 값 반환
atomic_fetch_sub(&var, val);   // 빼고 이전 값 반환
```
예시 
```
atomic_int x = 10;

int old = atomic_fetch_add(&x, 5);
// old == 10  (연산 전 값)
// x   == 15  (연산 후 값)
```
### 비트
```c
atomic_fetch_or(&var, val);
atomic_fetch_and(&var, val);
atomic_fetch_xor(&var, val);
```

### 펜스
```c
atomic_thread_fence(memory_order);  // 특정 순서의 barrier만 삽입
atomic_signal_fence(memory_order);  // 컴파일러 재배치만 막음 (같은 스레드의 시그널 핸들러용)
```
자세한 내용은 아래 [atomic_thread_fence](#atomic_thread_fence) 참고.

모든 연산에 `_explicit` 버전이 있다. 안 붙이면 기본 `seq_cst`.


## _explicit 차이

```c
// 기본: 항상 seq_cst (가장 비쌈)
atomic_load(&q->tail);

// explicit: 필요한 만큼만 지정
atomic_load_explicit(&q->tail, memory_order_acquire);
```


## atomic_thread_fence

### 연산별 order와 펜스의 차이

- `atomic_store_explicit(&x, 1, memory_order_release)`: order가 **그 연산 하나**에 붙는다.
- `atomic_thread_fence(memory_order_release)`: 특정 변수와 상관없이 **펜스 앞뒤의 메모리 접근 전체**의 순서를 제한한다.

| 펜스 | 막는 재배치 |
|---|---|
| `relaxed` | 아무것도 안 함 (no-op) |
| `acquire` | 펜스 **앞의 load**보다 펜스 뒤의 읽기/쓰기가 먼저 실행되지 못함 |
| `release` | 펜스 앞의 읽기/쓰기가 펜스 **뒤의 store**보다 늦게 실행되지 못함 |
| `acq_rel` | acquire + release |
| `seq_cst` | acq_rel + store→load 재배치까지 막음, 모든 seq_cst 연산과 전체 순서를 이룸 |

### 동기화 조건

펜스는 반드시 **atomic 변수 접근과 짝**을 이뤄야 스레드 간 동기화가 생긴다.
release 펜스 뒤에 store가 있고, acquire 펜스 앞에 그 값을 읽는 load가 있어야 한다. 이 store/load는 `relaxed`여도 된다.

```c
// 스레드 A
data = 42;
atomic_thread_fence(memory_order_release);                   // (1)
atomic_store_explicit(&ready, 1, memory_order_relaxed);      // (2)

// 스레드 B
if (atomic_load_explicit(&ready, memory_order_relaxed) == 1) {  // (3) (2)가 쓴 값을 읽음
    atomic_thread_fence(memory_order_acquire);                  // (4)
    print(data);  // 42 보장
}
```

(3)이 (2)의 값을 읽었으므로 (1)과 (4)가 동기화되고, `data = 42`가 `print(data)`보다 먼저 일어난다(happens-before).
위의 acquire/release 짝 예제와 결과는 같다.

주의: `ready`가 일반 `int`라면 data race이고 UB(정의되지 않은 동작)다. 펜스가 있어도 공유 플래그는 atomic이어야 한다.

### 펜스의 쓰임새

**1. 스핀 루프 후 acquire 펜스**

```c
// 스핀하는 동안에는 relaxed, 성공했을 때만 acquire 비용을 냄
while (atomic_load_explicit(&ready, memory_order_relaxed) == 0)
    ;
atomic_thread_fence(memory_order_acquire);
```

ARM 같은 약한 메모리 모델에서는 루프를 돌 때마다 acquire load를 하는 것보다 저렴하다.

**2. 여러 store의 일괄 공개**

```c
a = 1; b = 2; c = 3;
atomic_thread_fence(memory_order_release);   // 위의 쓰기가 아래 store들보다 먼저 보임
atomic_store_explicit(&flag1, 1, memory_order_relaxed);
atomic_store_explicit(&flag2, 1, memory_order_relaxed);
```

release store는 그 store 하나에만 걸리지만, release 펜스는 **뒤에 오는 모든 store**에 걸린다.

**3. store→load 순서 보장 (seq_cst 펜스)**

acquire/release로는 "내 store를 먼저 보이게 한 뒤 상대 값을 load"하는 순서를 보장할 수 없다. Dekker/Peterson 같은 상호배제나 "깨어날 사람이 있는지 확인" 패턴이 여기에 해당한다.

```c
// x = y = 0

// 스레드 1
atomic_store_explicit(&x, 1, memory_order_relaxed);
atomic_thread_fence(memory_order_seq_cst);
r1 = atomic_load_explicit(&y, memory_order_relaxed);

// 스레드 2
atomic_store_explicit(&y, 1, memory_order_relaxed);
atomic_thread_fence(memory_order_seq_cst);
r2 = atomic_load_explicit(&x, memory_order_relaxed);

// seq_cst 펜스: r1 == 0 && r2 == 0 불가능
// acq_rel 펜스였다면: 가능 (x86에서도 store buffer 때문에 실제로 발생)
```

futex 대기자 확인(값을 바꾼 뒤 대기자 수를 읽는 경우)에서도 같은 문제가 생긴다.

### atomic_signal_fence

- CPU 명령어를 내지 않고 **컴파일러 재배치만** 막는다.
- 같은 스레드에서 실행되는 시그널 핸들러와 순서를 맞출 때만 쓴다. 다른 스레드와의 동기화에는 쓸 수 없다.
- GCC에서는 사실상 `asm volatile("" ::: "memory")`와 같다.

### 다른 API와의 대응

| C11 | GCC builtin | 비고 |
|---|---|---|
| `atomic_thread_fence(memory_order_seq_cst)` | `__atomic_thread_fence(__ATOMIC_SEQ_CST)` | `__sync_synchronize()`와 같은 풀배리어 |
| `atomic_thread_fence(memory_order_acquire)` | `__atomic_thread_fence(__ATOMIC_ACQUIRE)` | 리눅스 커널 `smp_rmb()`와 비슷한 용도 |
| `atomic_thread_fence(memory_order_release)` | `__atomic_thread_fence(__ATOMIC_RELEASE)` | 리눅스 커널 `smp_wmb()`와 비슷한 용도 |
| `atomic_signal_fence(...)` | `__atomic_signal_fence(...)` | 컴파일러 배리어 |


## __sync vs __atomic vs C11 atomic

| | `__sync` | `__atomic` | C11 `<stdatomic.h>` |
|---|---|---|---|
| 도입 | GCC 4.1 (2006) | GCC 4.7 (2012) | C11 표준 |
| memory order | 항상 full barrier (seq_cst) | 선택 가능 | 선택 가능 |
| 이식성 | GCC 전용 | GCC 전용 | 표준 (모든 C11 컴파일러) |
| C 표준 | 무관 (`-std=c89`도 가능) | 무관 | `-std=c11` 이상 |

```c
// __sync: 항상 full barrier, 선택지 없음
__sync_bool_compare_and_swap(&ptr, old, new);

// __atomic: memory order 선택 가능
__atomic_compare_exchange_n(&ptr, &old, new, false,
    __ATOMIC_ACQ_REL, __ATOMIC_RELAXED);

// C11: 표준, memory order 선택 가능
atomic_compare_exchange_strong_explicit(&ptr, &old, new,
    memory_order_acq_rel, memory_order_relaxed);
```


## x86에서 실제 CPU 명령어

| atomic 연산 | x86 명령어 |
|---|---|
| `atomic_load` (acquire) | `mov` (일반 load, x86은 load에 acquire 보장) |
| `atomic_store` (release) | `mov` (일반 store, x86은 store에 release 보장) |
| `atomic_store` (seq_cst) | `mov` + `mfence` 또는 `lock xchg` |
| CAS | `lock cmpxchg` |
| `atomic_fetch_add` | `lock xadd` |
| `atomic_exchange` | `lock xchg` |
| `atomic_thread_fence` (acquire / release / acq_rel) | 명령어 없음 (컴파일러 배리어만) |
| `atomic_thread_fence` (seq_cst) | `mfence` (또는 `lock or [rsp], 0`) |
| `atomic_signal_fence` (모든 order) | 명령어 없음 |

참고로 ARM64(GCC)에서는 acquire 펜스가 `dmb ishld`, release·acq_rel·seq_cst 펜스가 `dmb ish`로 나온다. x86과 달리 acquire/release에도 실제 명령어가 들어간다.

x86은 기본적으로 load-load, store-store 순서를 보장하므로 acquire/release가 추가 비용 없이 동작한다.
seq_cst만 추가 fence(`mfence`)가 필요하므로 더 비싸다.

이것이 `__sync`(항상 seq_cst)에서 `_explicit`(acquire/release)로 바꾸면 빨라지는 이유다.


## Lock-Free 큐 적용 예시

```c
// 새 노드 초기화: 아직 나만 보는 데이터 → relaxed
atomic_store_explicit(&node->next, 0, memory_order_relaxed);

// 공유 변수 읽기: 다른 스레드가 쓴 값을 봐야 함 → acquire
old_tail = atomic_load_explicit(&q->tail, memory_order_acquire);

// CAS: 읽기(acquire) + 쓰기(release) 동시 필요 → acq_rel
// 실패 시: 어차피 retry → relaxed
atomic_compare_exchange_strong_explicit(&q->tail, &old_tail, new_tail,
    memory_order_acq_rel,    // 성공 시
    memory_order_relaxed);   // 실패 시
```



## 참고

- Michael & Scott, "Simple, Fast, and Practical Non-Blocking and Blocking Concurrent Queue Algorithms", PODC 1996
  - https://www.cs.rochester.edu/u/scott/papers/1996_PODC_queues.pdf
- GCC Atomic Builtins: https://gcc.gnu.org/onlinedocs/gcc/_005f_005fatomic-Builtins.html
- C11 stdatomic.h: https://en.cppreference.com/w/c/atomic
