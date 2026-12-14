# Oracle Class — Deployment, Patching, and Upgrading (Dec 12, 2026)

Lab: Oracle Database 23ai Free 23.6 on Docker.
ORACLE_HOME: `/opt/oracle/product/23ai/dbhomeFree`
Connection as SYS (password in local `.env`, never in this file).

## 1. OPatch in Free Edition

```bash
docker exec oracledb-free bash -lc '$ORACLE_HOME/OPatch/opatch lsinventory'
# Error: no such file or directory

docker exec oracledb-free bash -lc 'echo "ORACLE_HOME=$ORACLE_HOME"; ls /opt/oracle'
docker exec oracledb-free ls /opt/oracle/product/23ai/dbhomeFree/OPatch/
# OPatch does not exist in the Free image
```

Conclusion:
- In production (Enterprise/Standard), patches are applied with **OPatch**
  on the Oracle Home, and then **datapatch** is run for the SQL portion.
- In Free/container, you do not patch: you upgrade by replacing the **image**
  with a newer one, preserving the data volume.
  This is the *out-of-place* patching principle: new home, intact data.

## 2. Inventory from within the Database

```sql
SELECT banner_full FROM v$version;

SELECT patch_id, patch_uid, version, status, action_time
FROM dba_registry_sqlpatch
ORDER BY action_time;

SELECT comp_id, version, status FROM dba_registry;
```

Lab results (all 23.0.0.0.0):
- VALID: CATALOG, CATPROC, XDB, CONTEXT, SDO, OLS, DV
- RAC: OPTION OFF (Free does not include RAC)
- REMOVED: JAVAVM, XML, CATJAVA (slimmed-down Free image, no Java inside the database)

## 3. Release Updates (RU)

- Since 18c there are no *patch sets* like in 11g: there are **quarterly RUs**
  (January, April, July, October).
- The version reflects the RU: in 19c, 19.3 was the first RU, then 19.4, 19.5...
  The third number is the applied RU (e.g., production 19.21.0.0.0).
- Free reports 23.0.0.0.0 because it does not receive RUs via OPatch.
- Production order: OPatch apply → start database → datapatch →
  check `dba_registry_sqlpatch`.
- In a cluster with Grid Infrastructure: **opatchauto** patches GI and database
  node-by-node in a rolling fashion, without taking down the entire service.

## 4. Pre-upgrade Check: Invalid Objects

```sql
SELECT owner, object_name, object_type, status
FROM dba_objects
WHERE status = 'INVALID';

SELECT COUNT(*) AS invalid_objects FROM dba_objects WHERE status = 'INVALID';
-- Result: 0 — healthy database ready for patching or upgrading
```

## 5. AutoUpgrade and Upgrade Paths

AutoUpgrade is the modern tool: a single `.jar` that performs pre-checks,
automated fixes, the upgrade, and post-upgrade steps.
Complements DBUA (graphical path).

Workflow:
1. **Preupgrade**: compatibility, invalid objects, space, obsolete parameters.
2. **GRP (Guaranteed Restore Point)**: safety net before touching anything;
   if the upgrade fails, roll back with Flashback.
3. **Upgrade** of the dictionary with a new home, *out-of-place*.
4. **Post-upgrade**: recompile invalid objects with `utlrp.sql`, statistics, registry.

Paths compared in the 1Z0-083 exam:
- In-place DBUA / AutoUpgrade.
- Data Pump export/import: small databases or platform change.
- PDB Plug-in: move a PDB to a higher CDB version
  (practiced in Week 1 with unplug/plug).

## 6. Compatible Parameter

```sql
SHOW PARAMETER compatible;
SELECT name, value FROM v$parameter WHERE name = 'compatible';
-- compatible = 23.6.0
-- noncdb_compatible = FALSE (real multitenant)
```

`compatible` marks the minimum file format compatibility level.
After an upgrade, raise it only when you have no intention of rolling back:
raising it is irreversible.

## Class Summary

1. Free does not include OPatch: upgrade via image, out-of-place principle.
2. Healthy registry: 23.0.0.0.0 VALID, RAC OFF, Java removed due to Free edition.
3. Quarterly RUs; the version indicates the applied RU.
4. Patching order: OPatch → datapatch → dba_registry_sqlpatch; opatchauto in GI.
5. AutoUpgrade with GRP as a safety net; DBUA, Data Pump, and PDB plug-in paths.
6. Real checks: 0 invalid objects, compatible 23.6.0.
