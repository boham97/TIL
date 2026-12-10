# PostgreSQL 로우락

Dec 10, 2026 · @보성

## 한 줄 결론

같은 행을 UPDATE/DELETE하면 **행 락**끼리 충돌해서, 뒤 세션이 앞 세션의 COMMIT/ROLLBACK까지 기다린다. UPDATE가 테이블에 잡는 ROW EXCLUSIVE 락끼리는 충돌하지 않으므로 다른 행 수정은 동시에 된다.

## 행 락 4단계

| 요청 \\ 현재 | FOR KEY SHARE | FOR SHARE | FOR NO KEY UPDATE | FOR UPDATE |
| --- | --- | --- | --- | --- |
| FOR KEY SHARE |  |  |  | X |
| FOR SHARE |  |  | X | X |
| FOR NO KEY UPDATE |  | X | X | X |
| FOR UPDATE | X | X | X | X |

| 락 | 자동으로 잡는 경우 |
| --- | --- |
| FOR KEY SHARE | FK 검사 때 참조되는 부모 행 |
| FOR SHARE | 명시적 `SELECT ... FOR SHARE`만 |
| FOR NO KEY UPDATE | 키를 안 바꾸는 일반 UPDATE |
| FOR UPDATE | DELETE, PK/UNIQUE 값을 바꾸는 UPDATE |

- 키 = PK/UNIQUE 컬럼. 부분·표현식 인덱스는 빠진다.
- 4단계로 나눈 이유: FOR KEY SHARE × FOR NO KEY UPDATE가 빈칸이라, 부모의 일반 컬럼을 UPDATE하는 중에도 자식 INSERT(FK 검사)가 막히지 않는다.
- DELETE는 FOR KEY SHARE가 아니라 FOR UPDATE다. 그래야 자식 INSERT의 FOR KEY SHARE와 충돌해서 FK가 지켜진다.

## FK를 안 쓰면

같은 행 UPDATE/DELETE끼리만 막힌다. 일반 SELECT, INSERT, 다른 행 수정은 막히지 않는다.

## 다른 행인데 막히는 경우

- 데드락: 여러 행을 서로 다른 순서로 고칠 때. 수정 순서를 통일한다.
- 유니크 값 겹침: 앞 세션이 같은 값을 넣고 커밋 전이면 뒤 세션이 기다린다.

## 대기 다루기

막힌 세션은 데드락이 아니면 끝없이 기다린다. `lock_timeout`, `NOWAIT`, `SKIP LOCKED`로 피하고, 누가 막고 있는지는 아래로 본다.

```sql
SELECT pid, pg_blocking_pids(pid) AS blocked_by, query
  FROM pg_stat_activity
 WHERE cardinality(pg_blocking_pids(pid)) > 0;
```

## 참고

- [PostgreSQL 문서 – 13.3 Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [PostgreSQL 문서 – 13.3.2 Row-Level Locks](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-ROWS)
- [관련 대화: PostgreSQL 트랜잭션 락 충돌](https://claude.ai/chat/31a36b9f-d5d6-4dfc-9d1e-3f3541e9c6cf)
