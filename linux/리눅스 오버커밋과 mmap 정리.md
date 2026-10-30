# 리눅스 오버커밋과 mmap 정리

Oct 31, 2026 · @보성

## 1. 리눅스 오버커밋(Overcommit)

오버커밋은 커널이 실제 물리 메모리보다 많은 할당을 허용할지 정하는 정책이며, `vm.overcommit_memory`로 설정합니다.

| 모드 | 이름 | 동작 |
| --- | --- | --- |
| 0 (기본) | 휴리스틱 | 터무니없는 할당만 거부 |
| 1 | 항상 허용 | 희소 배열 등 과학 계산용 |
| 2 | 금지 | 스왑 + RAM × `overcommit_ratio`(기본 50%)를 넘으면 할당 실패 |

모드 0/1에서는 `malloc`이 성공해도 실제 접근 시 OOM killer에 종료될 수 있습니다. 모드 2는 그 실패를 할당 시점(`NULL` 반환)으로 앞당깁니다.

현재 상태는 `/proc/meminfo`의 `CommitLimit`, `Committed_AS`로 확인합니다. 커밋 비용은 "이 페이지를 내보낼 곳이 스왑밖에 없는가"를 기준으로 계산합니다.

## 2. 파일 기반 매핑 vs 익명 매핑

두 매핑의 차이는 메모리가 부족할 때 페이지를 내보낼 곳이 파일인지 스왑인지입니다.

| 구분 | 의미 | 예시 | 커밋 비용 |
| --- | --- | --- | --- |
| 파일 기반 + SHARED / 읽기 전용 | 디스크 파일을 주소 공간에 연결 | 실행 코드, 공유 라이브러리 | 0 (파일로 되돌리면 됨) |
| 파일 기반 + PRIVATE 쓰기 | 쓰기 시 Copy-on-Write 사본 생성 | 수정 가능한 데이터 영역 | 매핑 크기만큼 |
| 익명 | 연결된 파일 없이 0으로 채워진 메모리 | 힙, 스택, `.bss` | 매핑 크기만큼 |

`cat /proc/self/maps`에서 파일 경로가 있는 줄은 파일 기반, 비어 있거나 `[heap]`·`[stack]`인 줄은 익명 매핑입니다.

## 3. 로그 모니터링에 mmap 활용

`write()`와 `mmap`은 같은 페이지 캐시를 공유하므로, 방금 쓴 로그는 디스크 I/O 없이 읽힙니다. 다만 메모리가 부족하면 페이지 캐시는 회수될 수 있어 항상 보장되지는 않습니다.

주의할 점은 다음과 같습니다.

- 파일이 커지면 `fstat`으로 크기를 확인하고 다시 매핑해야 합니다.
- EOF 너머 페이지에 접근하거나 `copytruncate` 로테이션으로 파일이 잘리면 `SIGBUS`가 발생할 수 있습니다.
- `rename` 방식 로테이션이면 inode 변경 여부를 확인해야 합니다.
- 변경 알림은 `inotify`(`IN_MODIFY`)가 따로 필요합니다.

끝부분만 조금씩 읽는 tail 류라면 `inotify + pread`가 단순하고 안전합니다. 대용량 로그를 반복 분석할 때 `mmap`이 유리하며, 차이는 `perf stat`이나 `strace -c`로 측정해 비교합니다. 캐시 상주 여부는 `fincore` 명령이나 `mincore()`로 확인합니다.

## 4. /dev/zero

`/dev/zero`는 읽으면 0x00을 끝없이 돌려주고, 쓰면 버리는 문자 디바이스(주번호 1, 부번호 5)입니다.

| 디바이스 | 읽으면 | 쓰면 |
| --- | --- | --- |
| `/dev/null` | 바로 EOF | 버림 |
| `/dev/zero` | 0이 무한히 나옴 | 버림 |

주된 용도는 `dd if=/dev/zero`로 0으로 채운 파일을 만드는 것입니다. `MAP_ANONYMOUS`가 생기기 전에는 `/dev/zero`를 `mmap`해 익명 메모리를 얻었기 때문에, 오버커밋 문서에서 익명 매핑과 함께 묶여 있습니다.

## 5. mmap 주요 플래그

공유 방식 플래그는 반드시 하나를 고르고, 나머지는 OR로 조합합니다.

| 분류 | 플래그 | 핵심 |
| --- | --- | --- |
| 공유 방식 | `MAP_SHARED` | 변경이 다른 프로세스·원본 파일에 반영 |
| 공유 방식 | `MAP_PRIVATE` | Copy-on-Write, 내 전용 사본 |
| 공유 방식 | `MAP_SHARED_VALIDATE` | 미지원 플래그를 `EOPNOTSUPP`로 거부 (4.15+) |
| 주소 | `MAP_FIXED` | 주소 강제, 기존 매핑을 조용히 덮어씀 |
| 주소 | `MAP_FIXED_NOREPLACE` | 겹치면 `EEXIST`로 실패 (4.17+) |
| 성능 | `MAP_POPULATE` | 미리 페이지 폴트, 지연 시간 안정화 |
| 성능 | `MAP_LOCKED` | RAM 고정, 확실한 보장은 `mlock()` 별도 호출 |
| 성능 | `MAP_HUGETLB` | 2MB/1GB huge page로 TLB 미스 감소 |
| 오버커밋 | `MAP_NORESERVE` | 스왑 예약 안 함, 모드 2에서는 무시 |
| 특수 | `MAP_GROWSDOWN`, `MAP_STACK` | 스택용 |
| 특수 | `MAP_SYNC` | DAX 영속 메모리, `MAP_SHARED_VALIDATE` 필수 |
| 특수 | `MAP_UNINITIALIZED` | 0 초기화 생략, 임베디드 커널 전용 |

`MAP_FILE`, `MAP_DENYWRITE`, `MAP_EXECUTABLE`, `MAP_NONBLOCK`은 현재 리눅스에서 효과가 없습니다.

지연 시간에 민감한 큰 버퍼에는 아래 조합이 자주 쓰입니다. 효과는 `perf stat -e page-faults,dTLB-load-misses`로 전후 비교합니다.

```c
void *buf = mmap(NULL, 1UL << 30, PROT_READ | PROT_WRITE,
                 MAP_PRIVATE | MAP_ANONYMOUS | MAP_HUGETLB | MAP_POPULATE,
                 -1, 0);
if (buf == MAP_FAILED) perror("mmap");
mlock(buf, 1UL << 30);
```

## 근거 자료

- [커널 오버커밋 문서 (Overcommit Accounting)](https://www.kernel.org/doc/html/latest/mm/overcommit-accounting.html)
- [sysctl vm 설정 (overcommit\_memory, overcommit\_ratio)](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/vm.html)
- [/proc 파일시스템 문서 (CommitLimit, Committed\_AS)](https://www.kernel.org/doc/html/latest/filesystems/proc.html)
- [mmap(2)](https://man7.org/linux/man-pages/man2/mmap.2.html)
- [proc\_pid\_maps(5)](https://man7.org/linux/man-pages/man5/proc_pid_maps.5.html)
- [inotify(7)](https://man7.org/linux/man-pages/man7/inotify.7.html)
- [pread(2)](https://man7.org/linux/man-pages/man2/pread.2.html)
- [mincore(2)](https://man7.org/linux/man-pages/man2/mincore.2.html)
- [fincore(1)](https://man7.org/linux/man-pages/man1/fincore.1.html)
- [null(4) — /dev/null, /dev/zero](https://man7.org/linux/man-pages/man4/null.4.html)
- [mlock(2)](https://man7.org/linux/man-pages/man2/mlock.2.html)
- [커널 HugeTLB 문서](https://www.kernel.org/doc/html/latest/admin-guide/mm/hugetlbpage.html)
- [커널 DAX 문서](https://www.kernel.org/doc/html/latest/filesystems/dax.html)
