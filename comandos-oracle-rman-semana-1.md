# Oracle and RMAN Commands — Week 1 (Phase 1, 1Z0-083)

Date: December 10, 2026
Container: `oracledb-free` (Oracle 23ai Free)
CDB: `FREE` · PDBs: `pdb1` (con_id 4) and `pdb1_clone` (con_id 6)

> No passwords in this file. Where it says `<your_env_password>`
> use the SYS password saved in your local `.env`, which is never committed to Git.

## Connection

```bash
docker exec -it oracledb-free sqlplus sys/<your_env_password> as sysdba
docker exec -it oracledb-free rman target sys/<your_env_password>@//localhost:1521/FREE
```

## Initial Verification

```sql
SHOW PDBS;
SELECT log_mode FROM v$database;
SELECT name, creation_scn, creation_time FROM v$pdbs;
SELECT CURRENT_SCN FROM v$database;
```

## Container Memory

The container originally had a 1 GB limit and was at 90% (929 MB).
Oracle 23ai Free needs at least 2 GB.

```bash
docker stats --no-stream
docker update --memory 4g --memory-swap 4g oracledb-free
docker stats --no-stream
```

In `docker-compose.yml`, the persistent limit is `mem_limit: 4g`
at the `oracle-db:` service level. Note: the file already had 4G under
`deploy.resources.limits`, but standard `docker compose` ignores
`deploy` (it only applies in Swarm), which is why it remained at 1 GB.

```yaml
oracle-db:
  mem_limit: 4g
```

Never use `docker compose down -v`: data lives in volumes.

## Clone pdb1 to pdb1_clone

```sql
CREATE PLUGGABLE DATABASE pdb1_clone FROM pdb1;
ALTER PLUGGABLE DATABASE pdb1_clone OPEN;
ALTER PLUGGABLE DATABASE pdb1_clone SAVE STATE;
SHOW PDBS;
```

Data verification (the `empleados` table belongs to SYS, not `app_user`):

```sql
ALTER SESSION SET CONTAINER = pdb1_clone;
SELECT * FROM sys.empleados;
```

Expected: `(1, 'Jovanni')`.

## Unplug / Plug the Clone

```sql
ALTER SESSION SET CONTAINER = CDB$ROOT;
ALTER PLUGGABLE DATABASE pdb1_clone UNPLUG INTO '/tmp/pdb1_clone.xml';
DROP PLUGGABLE DATABASE pdb1_clone KEEP DATAFILES;
CREATE PLUGGABLE DATABASE pdb1_clone USING '/tmp/pdb1_clone.xml';
ALTER PLUGGABLE DATABASE pdb1_clone OPEN;
ALTER PLUGGABLE DATABASE pdb1_clone SAVE STATE;
```

## Parallelism

Alert log warning: `parallel_max_servers` insufficient.

```sql
SHOW PARAMETER parallel_max_servers;
ALTER SYSTEM SET parallel_max_servers = 4 SCOPE=BOTH;
SHOW PARAMETER parallel_max_servers;
```

## Put CDB into ARCHIVELOG Mode

PDB backup in 23ai requires ARCHIVELOG mode. Closing the PDB is not enough:
with `pdb1` in MOUNTED, the backup still failed with RMAN-06817.

```sql
SHUTDOWN IMMEDIATE;
STARTUP MOUNT;
ALTER DATABASE ARCHIVELOG;
ALTER DATABASE OPEN;
SELECT log_mode FROM v$database;
SHOW PDBS;
```

## RMAN Backup of pdb1

```text
BACKUP PLUGGABLE DATABASE pdb1;
LIST BACKUP OF PLUGGABLE DATABASE pdb1;
VALIDATE BACKUPSET <n>;
```

## Clone Backup

```text
BACKUP PLUGGABLE DATABASE pdb1_clone;
LIST BACKUP OF PLUGGABLE DATABASE pdb1_clone;
```

Dec 10 example: BS Key 3, Full 542.41M, tag `TAG20261210T153859`,
Ckp SCN `4927235`, files 31, 32, and 33.

## Restore: Point-in-Time Recovery (PITR)

Loss simulation, only on the clone:

```sql
ALTER SESSION SET CONTAINER = pdb1_clone;
DELETE FROM sys.empleados;
COMMIT;
SELECT * FROM sys.empleados;
```

A standard `RESTORE` + `RECOVER` is complete recovery: it reapplies
the `DELETE` and the table ends up empty. For a logical deletion,
redo must be stopped before the `DELETE`, using `SET UNTIL SCN` or
`SET UNTIL TIME`.

If the `UNTIL` is prior to the `CREATION_SCN` of the current clone, RMAN
fails with RMAN-20513. The clone was recreated during the plug operation,
so the target point must be after its creation. In this lab, the valid
point was the Ckp SCN of the clone backup.

```sql
ALTER SESSION SET CONTAINER = CDB$ROOT;
ALTER PLUGGABLE DATABASE pdb1_clone CLOSE IMMEDIATE;
```

```text
RUN {
  SET UNTIL SCN = 4927235;
  RESTORE PLUGGABLE DATABASE pdb1_clone;
  RECOVER PLUGGABLE DATABASE pdb1_clone;
}
```

After an incomplete recovery, the database must be opened with `RESETLOGS`:

```sql
ALTER PLUGGABLE DATABASE pdb1_clone OPEN RESETLOGS;
ALTER PLUGGABLE DATABASE pdb1_clone SAVE STATE;
ALTER SESSION SET CONTAINER = pdb1_clone;
SELECT * FROM sys.empleados;
```

Expected: the row `(1, 'Jovanni')` returns.

After `OPEN RESETLOGS`, a new backup should be taken because a new incarnation
was opened. Dec 10 example: new clone backup, BS Key 6.

```text
BACKUP PLUGGABLE DATABASE pdb1_clone;
LIST BACKUP OF PLUGGABLE DATABASE pdb1_clone;
VALIDATE BACKUPSET <n>;
```

## What NOT to Do

- Do not run `RESTORE DATABASE` in this lab (that affects the entire CDB).
- Do not restore over `pdb1`.
- Do not run `RESTORE` + `RECOVER` without `SET UNTIL` for a logical deletion.
- Do not open with normal `OPEN` after an incomplete recovery: use `OPEN RESETLOGS`.
- Do not delete the backup with `DELETE BACKUP`.
- Do not use `docker compose down -v`.
- Do not commit passwords or the `.env` file to the repository.
