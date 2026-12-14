# Oracle Class — Performance: AWR, ADDM, and SQL Tuning Advisor (Dec 12, 2026)

Lab: Oracle Database 23ai Free on Docker, CDB with `pdb1` and `pdb1_clone` in READ WRITE.
Connection as SYS (password in local `.env`, never in this file).

## 1. Verify Status

```sql
SHOW PDBS;
SELECT log_mode FROM v$database;
SELECT name, open_mode FROM v$pdbs;
SELECT SYS_CONTEXT('USERENV','CON_NAME') FROM dual;  -- should display CDB$ROOT
```

## 2. AWR Configuration

```sql
SET LINESIZE 200
SET PAGESIZE 100

SELECT dbid, snap_interval, retention FROM dba_hist_wr_control;
-- Result: snap_interval +00000 01:00:00 (every 1 hour)
--         retention     +00008 00:00:00 (8 days) — default values

SELECT snap_id, begin_interval_time, end_interval_time
FROM dba_hist_snapshot
ORDER BY snap_id DESC
FETCH FIRST 5 ROWS ONLY;
```

Notes:
- Oracle also creates a snapshot when starting up and shutting down the database.
- If the container is stopped, hourly snapshots will not accumulate.

## 3. Manual Snapshot

`EXEC` gave ORA-06550 due to syntax; the package exists and is VALID in the Free edition.
The approach that worked, at the CDB root:

```sql
BEGIN
  DBMS_WORKLOAD_REPOSITORY.CREATE_SNAPSHOT();
END;
/

SELECT snap_id, TO_CHAR(end_interval_time,'DD-MON HH24:MI') AS end_time
FROM dba_hist_snapshot ORDER BY snap_id DESC FETCH FIRST 3 ROWS ONLY;
-- Snapshot 6 created (12-DEC 13:42 container time)
```

Package check:

```sql
SELECT object_name, object_type, status
FROM dba_objects
WHERE object_name = 'DBMS_WORKLOAD_REPOSITORY';
-- PACKAGE / PACKAGE BODY / SYNONYM, all VALID
```

## 4. Measurable Workload in pdb1

```sql
ALTER SESSION SET CONTAINER = pdb1;

CREATE TABLE carga_awr AS
SELECT LEVEL AS id, 'fila_' || LEVEL AS texto, SYSDATE AS fecha
FROM dual CONNECT BY LEVEL <= 50000;

SELECT COUNT(*) FROM carga_awr WHERE texto LIKE '%999%';

SELECT /*+ FULL(c) */ COUNT(*) FROM carga_awr c, carga_awr d
WHERE c.id = d.id AND MOD(c.id, 100) = 0;

COMMIT;
```

Close the interval from the root:

```sql
ALTER SESSION SET CONTAINER = CDB$ROOT;

BEGIN
  DBMS_WORKLOAD_REPOSITORY.CREATE_SNAPSHOT();
END;
/
-- Snapshot 7
```

## 5. AWR Report for Interval 6→7

```sql
@?/rdbms/admin/awrrpt.sql
-- report_type: text | num_days: 1 | begin_snap: 6 | end_snap: 7
-- report_name: awr_6_7.txt
```

The file is saved in the directory where SQL*Plus was executed (inside the container).
Locate it and copy it to the host:

```bash
docker exec oracledb-free find /opt/oracle -name 'awr_6_7.txt' 2>/dev/null
docker cp oracledb-free:/path/awr_6_7.txt ~/awr_6_7.txt
grep -n -i -A 15 -E "Top (5|10).*Foreground Events" ~/awr_6_7.txt
```

### Report Interpretation (awr_6_7.txt)

- **Top 10 Foreground Events**: DB CPU 59.2% first (the database is working, not waiting);
  direct path write 18.4% (the CTAS writes directly to datafiles, bypassing the buffer cache);
  db file sequential read 8.4% (272 reads, 2 ms average, healthy);
  followed by log file switch completion and direct path sync, typical of a workload generating redo.
- **SQL ordered by Elapsed Time**: CTAS heads the list at 1.0 s (15.2% of DB time, 67% I/O);
  second is CREATE_SNAPSHOT itself at 0.8 s (creating the snapshot also takes work).
- **Load Profile**: Total DB Time for the interval ≈ 7 seconds. Small workload, healthy interval.

## 6. ADDM for the Same Interval

```sql
@?/rdbms/admin/addmrpt.sql
-- begin_snap: 6 | end_snap: 7 | report_name: addm_6_7.txt
```

### Result (addm_6_7.txt)

- "There are no findings to report."
- DB time 7 seconds, Average Active Sessions (AAS) 0.01.
- ADDM only reports findings above a DB time impact threshold;
  with low activity, it concludes there was no significant activity.
- If AAS is lower than the number of CPUs, the database is not saturated.

## 7. SQL Tuning Advisor

On the query with a leading wildcard, which cannot use an index. In `pdb1`:

```sql
ALTER SESSION SET CONTAINER = pdb1;

DECLARE
  v_task VARCHAR2(30);
BEGIN
  v_task := DBMS_SQLTUNE.CREATE_TUNING_TASK(
    sql_text    => 'SELECT COUNT(*) FROM carga_awr WHERE texto LIKE ''%999%''' ,
    task_name   => 'tune_carga_like',
    description => 'Dec 12 class - LIKE with leading wildcard');
  DBMS_SQLTUNE.EXECUTE_TUNING_TASK(task_name => 'tune_carga_like');
END;
/

SELECT DBMS_SQLTUNE.REPORT_TUNING_TASK('tune_carga_like') FROM dual;
```

Note: the first attempt threw ORA-01756 due to a missing quote at the end of LIKE.
When nesting a string inside another, each internal quote is doubled and three quotes go at the end.
If the task name already exists, use another (e.g., `tune_carga_like2`) in all three locations.

## Class Summary

1. AWR by default: snapshot every 1 hour, retention 8 days.
2. Manual snapshot with BEGIN...END block in CDB$ROOT.
3. Workload measured between two snapshots and AWR report interpreted by events, SQL, and Load Profile.
4. ADDM with no findings at AAS 0.01: low activity, healthy database.
5. SQL Tuning Advisor run on LIKE with a leading wildcard.
