# TiDB: a failed statement doesn't roll back the whole transaction

Learned 2026-11-30 while working out how `tidb_dml_max_execution_time` (new in Pinterest TiDB `pre-release/v8.5.8`) behaves.

## Summary

- In TiDB, as in MySQL/InnoDB, an error inside `BEGIN ... COMMIT` rolls back **only the failed statement**. The transaction stays open, and the earlier statements' changes and locks are kept. The client decides whether to `ROLLBACK` or `COMMIT`.
- If the client sends `COMMIT` after the error, TiDB commits the statements that succeeded. That is still atomic, because they all land together or not at all. But it may not be what the app intended.
- TiDB doesn't retry a statement that timed out. It returns MySQL error **3024**: "Query execution was interrupted, maximum statement execution time exceeded".
- PostgreSQL behaves differently, which is why this is surprising: any error there aborts the whole transaction, and a later `COMMIT` acts as a `ROLLBACK`.
- The client decides whether there's an explicit transaction, through `BEGIN` or `autocommit=0`. TiDB's default is `autocommit=ON`, but some drivers turn it off when they connect.

## Atomicity covers what's committed, not what the app intended

Atomicity means that all the statements that **succeeded and are still in the transaction at COMMIT** take effect together, or none do. A failed statement is undone right away and never becomes part of the transaction. The database can't know that the app also wanted that statement. Sending `COMMIT` after an error tells it "commit what's left."

Other sessions still never see a partial transaction, and a crash can't leave half of what was committed applied. What can go wrong is the app's own business logic, if it ignores the error and commits anyway.

## Example (`SET tidb_dml_max_execution_time = 5000`)

```sql
BEGIN;
UPDATE orders SET status = 'paid' WHERE id = 1;   -- 4 s, OK (its own 5 s budget)
SELECT * FROM orders WHERE id = 1;                -- governed by max_execution_time, not the DML variable
INSERT INTO audit VALUES (...);                   -- 4 s, OK (its own 5 s budget)
-- app idles 30 s                                 -- not counted by either variable
DELETE FROM cart WHERE user_id = 7;               -- 6 s -> ERROR 3024 at ~5 s
                                                  -- TiDB discards only the DELETE; txn still open
ROLLBACK;   -- correct: UPDATE + INSERT discarded
-- COMMIT;  -- would commit UPDATE + INSERT WITHOUT the DELETE
```

## Row 1 vs row 2: inside `BEGIN` vs autocommit

| Case | What TiDB does |
|---|---|
| DML times out inside an explicit txn (`BEGIN` or `autocommit=0`) | Undoes that statement, returns 3024, txn stays open with earlier changes and locks |
| Autocommit DML times out | Rolls back the whole txn (which is just that one statement), returns 3024 |
| `COMMIT` times out before anything is written | Txn fails, returns 3024 |
| `COMMIT` times out with an unknown result | Closes the connection; the data may have committed |

For the statement that failed, the outcome is the same in both rows: none of its changes survive. The difference is everything else.

- **Autocommit:** the statement *is* the transaction. Rolling back the statement rolls back the transaction, so nothing is pending, no locks are held, and the client has nothing to clean up.
- **Explicit transaction:** the earlier statements are still pending, along with their row locks. The connection is still "in transaction" until the client sends `ROLLBACK` or `COMMIT`. If the client does neither, for example by returning the connection to a pool in that state, it blocks other writers to those rows. It also risks committing the leftovers later.

## Who sets autocommit

The client does. `autocommit` is a session variable. Its default is `ON`, and shared-vanilla-prod has the global set to `ON`.

- `BEGIN` / `START TRANSACTION` opens an explicit transaction regardless of `autocommit`.
- `SET autocommit = 0` makes the first statement open a transaction implicitly, and it stays open until `COMMIT`/`ROLLBACK`. TiDB treats this the same as `BEGIN` (`InTxn()` is true).
- Driver defaults:
  - Java JDBC: autocommit is on by default. `conn.setAutoCommit(false)` sends `SET autocommit=0`. Spring `@Transactional` does this for you and rolls back on exceptions.
  - Python PyMySQL and mysqlclient (PEP 249): **autocommit is off by default**. The driver sends `SET AUTOCOMMIT = 0` when it connects, so every statement is inside a transaction until `conn.commit()`.
  - Go `database/sql`: autocommit stays on; `db.Begin()` starts an explicit transaction.

## Where this is in the code (TiDB `pre-release/v8.5.8`)

- `sql/pkg/session/tidb.go` `finishStmt`: when a write statement fails, it calls `se.StmtRollback(ctx, false)`, which discards only that statement's changes from the transaction's memory buffer.
- `sql/pkg/session/tidb.go` `autoCommitAfterStmt`: it calls `RollbackTxn` on an error in only two cases:
  - `!sessVars.InTxn()`, meaning autocommit; or
  - a pessimistic transaction that hit `ErrDeadlock`.
  For every other error inside a transaction, it returns the error and leaves the transaction open.
- `sql/pkg/sessiontxn/isolation/{repeatable_read,readcommitted}.go` `handleAfterPessimisticLockError`: TiDB retries a statement internally only after a write conflict (until the lock wait timeout) or a single-statement deadlock that can be retried. There is no retry path for a timeout. Optimistic auto-retry is off by default.
- `innodb_rollback_on_timeout` is a no-op in TiDB (`sql/pkg/sessionctx/variable/noop.go`, `ScopeNone`, always `0`). There's no switch that makes errors abort the whole transaction.

## How other databases handle it

| Error inside a txn | MySQL/InnoDB | TiDB | PostgreSQL |
|---|---|---|---|
| Duplicate key, most errors | Statement rollback, txn open | Statement rollback, txn open | Whole txn aborted |
| Lock wait timeout | Statement rollback (whole txn if `innodb_rollback_on_timeout=ON`) | Statement rollback (no option) | n/a (`lock_timeout` errors abort txn) |
| Deadlock | Whole txn rolled back | Whole txn rolled back (pessimistic) | Whole txn aborted |
| Statement timeout | Statement rollback (`max_execution_time` is SELECT-only in MySQL) | Statement rollback (`tidb_dml_max_execution_time`) | Whole txn aborted (`statement_timeout`) |

Rolling back only the statement is deliberate in MySQL. It allows patterns like "INSERT; on duplicate key, UPDATE instead" inside one transaction without starting over.

## `tidb_dml_max_execution_time` reference

- Scope is GLOBAL and SESSION, in milliseconds. The default is `0` (off). It can be set per statement with `/*+ SET_VAR(tidb_dml_max_execution_time=N) */`.
- It applies to transactional INSERT, REPLACE, UPDATE, DELETE, and to COMMIT. `max_execution_time` stays SELECT-only.
- The budget is **per statement**. Each DML inside `BEGIN` gets the full budget, measured from that statement's start, and so does the `COMMIT`. There is no limit on the transaction as a whole. For autocommit DML, one budget covers both executing and committing.
- Time spent waiting for a row lock counts against the statement's budget. On shared-vanilla-prod, `innodb_lock_wait_timeout = 1` s, so a lock wait usually fails on its own first.
- Excluded: non-transactional DML, batch DML / `tidb_batch_commit`, pipelined DML, `EXPLAIN ANALYZE`, `LOAD DATA`, `IMPORT INTO`, and internal sessions.
- Time between statements is limited only by `tidb_idle_transaction_timeout` (0 = off on shared-vanilla-prod). A whole transaction's lifetime is limited by the TiDB server setting `performance.max-txn-ttl` (default 60 min).
- Not available on v8.1.x clusters; it needs a `pre-release/v8.5.8` build.

## Before turning the timeout on

- When a DML statement inside a transaction gets error 3024, the client must send `ROLLBACK` (or retry the whole transaction from `BEGIN`), not continue and `COMMIT`.
- Check that connection pools don't hand back a connection that is still in a transaction.
- A `COMMIT` timeout can have an unknown result: the data may have committed even though the client saw an error. Retries need to be idempotent.
- Retries with no backoff after a timeout can cause a retry storm.

## Not verified

- Whether the pessimistic row locks the timed-out statement already took are released right away or held until the transaction ends. Roll back promptly either way.
