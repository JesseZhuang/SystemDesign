# TiDB timeouts: lock wait, SELECT, and DML

Based on TiDB [`v8.5.8`](https://github.com/pingcap/tidb/tree/8b857efa20363d50a8fa2ea7dd9809a85a61b115) GA and the DML-timeout commit [`849a85c`](https://github.com/pingcap/tidb/commit/849a85c3795c3472b46f59a8f2917b880d7ee923) ([#70568](https://github.com/pingcap/tidb/pull/70568)).

## The three budgets

| Variable | Default | Limits | Error |
| --- | --- | --- | --- |
| `innodb_lock_wait_timeout` | 50 **s** | time spent **waiting for row locks** (pessimistic txn) | 1205 Lock wait timeout |
| `max_execution_time` | 0 ms (off) | total time of a **`SELECT`** | 3024 Max execution time exceeded |
| `tidb_dml_max_execution_time` | 0 ms (off) | total time of **`INSERT`/`UPDATE`/`DELETE`**, and separately of **`COMMIT`** | 3024 |

The rule that ties them together: when a statement waits for a lock,

```text
wait = min(lock-wait budget left, execution budget left)
```

The error code tells you which budget ran out first.

## `innodb_lock_wait_timeout`

- **It's per statement, not per row.** The clock starts at the statement's first lock wait and is shared by every row it locks, including internal retries after write conflicts.
- **It counts only waiting.** A slow scan with no contention never hits it.
- **It does nothing in optimistic transactions**, which don't wait for locks.

```sql
-- A: BEGIN; UPDATE accounts SET bal = bal - 10 WHERE id = 7;   -- holds the lock, stays idle
-- B:
UPDATE accounts SET bal = bal + 5 WHERE id = 7;   -- waits 50 s → 1205; B's txn is still open
```

Shared budget: if B's `UPDATE` waits 30 s on row 7 and then hits a locked row 8, it gets only 20 s more before 1205.

## `max_execution_time` (SELECT only)

Following MySQL, it applies only to `SELECT`. On v8.5.8 GA, **no DML has an execution limit**:

```sql
SET GLOBAL max_execution_time = 5000;
SELECT ... ;                       -- killed at ~5 s → 3024
INSERT INTO t2 SELECT ... ;        -- not a SELECT: runs until done or KILLed
UPDATE big SET ... ;               -- same
```

A watchdog checks every 100 ms and kills the **query**, not the connection. With `SELECT ... FOR UPDATE`, both budgets apply:

```sql
SET max_execution_time = 10000;   -- innodb_lock_wait_timeout = 50
SELECT * FROM accounts WHERE id = 7 FOR UPDATE;   -- row locked by A → fails at ~10 s with 3024, not 50 s with 1205
```

## `tidb_dml_max_execution_time` (new)

It works like `max_execution_time`, but for writes:

| Statement | Budget used |
| --- | --- |
| `SELECT`, including `FOR UPDATE` | `max_execution_time` |
| `INSERT` / `REPLACE` / `UPDATE` / `DELETE` (including `INSERT ... SELECT`) | `tidb_dml_max_execution_time` |
| `COMMIT` | a **fresh** `tidb_dml_max_execution_time` budget |

Example: a blocked `UPDATE` with `innodb_lock_wait_timeout = 50`:

| `tidb_dml_max_execution_time` | Fails at | Error |
| --- | --- | --- |
| 0 (off) | 50 s | 1205 |
| 5000 | ~5 s | 3024 |
| 60000 | 50 s (lock budget runs out first) | 1205 |

The budgets are per statement, not per transaction. With a 10 s budget, `BEGIN` + three 8 s `UPDATE`s + a 5 s `COMMIT` succeeds.

It skips modes that may already have committed part of the work:
- `BATCH ON ... LIMIT` (non-transactional DML);
- `tidb_dml_type = bulk`;
- the deprecated batch DML and `tidb_batch_commit`;
- `EXPLAIN ANALYZE` on DML.

An expired autocommit DML is stopped before its commit. If a commit is already in flight with an unknown outcome, that error is passed through instead of being reported as a timeout.

Per statement: `UPDATE /*+ SET_VAR(tidb_dml_max_execution_time=90000) */ t SET ...`.

### Availability

| Build | Has it? |
| --- | --- |
| master / `v26.9.0` | yes |
| hotfix `v8.5.8-20261021-849a85c`, `v8.5.6-20261016-b3f35a7` | yes |
| **v8.5.8 GA**, hotfix `v8.5.8-20261204-2541795` | **no** |

To check a build: `SELECT @@tidb_dml_max_execution_time;`. Builds without it return "Unknown system variable".

## Tips

- **Set the DML budget above the lock budget**, so that 1205 means contention (usually retryable) and 3024 means the statement itself is slow.
- **These aren't transaction limits.** For idle transactions that hold locks, use `tidb_idle_transaction_timeout`.
- **Client timeouts should be longer than the server budgets.** Otherwise the client gives up while the statement keeps running on the server, still holding its locks.
- **`SET GLOBAL` affects new connections only.** Recycle connection pools to apply it everywhere.

## Source map (v8.5.8)

- `pkg/sessionctx/variable/sysvar.go`: variable definitions.
- `pkg/sessionctx/stmtctx/stmtctx.go`: `GetLockWaitStartTime`, which sets the lock-wait start once per statement.
- `pkg/sessiontxn/isolation/repeatable_read.go`: the retry path checks the lock-wait budget.
- `pkg/executor/select.go`: `newLockCtx` passes the execution deadline to the lock request.
- `pkg/executor/adapter.go`: the SELECT-only limit in GA; `getMaxExecutionTime` in `849a85c`.
- `pkg/util/expensivequery/expensivequery.go`: the 100 ms watchdog.
- client-go [`txnkv/transaction/pessimistic.go`](https://github.com/tikv/client-go/blob/c3b50791b9fb/txnkv/transaction/pessimistic.go): `calculateEffectiveWaitTime` takes the minimum of the two budgets.
