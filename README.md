# Oracle 23 Free — Database ready in one command

Oracle Database 23ai Free (`gvenzl/oracle-free:23` image) set up with Docker Compose, with parameter initialization and data persistence.

## Startup

```bash
docker-compose up -d
```

| Item | Value |
|---|---|
| Database port | 1521 |
| Default database | `FREEPDB1` (configurable with `ORACLE_DATABASE`) |
| Persistence | Docker volume `oracle_datadev` |
| Limits | 1 CPU, 4 GB RAM |
| Healthcheck | `healthcheck.sh` every 10s |

## Configuration

The SYS password and application user are defined via environment variables in `docker-compose.yml`. **Do not publish real passwords in the repository**: use a `.env` file that is not committed to Git.

Parameter initialization is in `init_params.sql`, which executes when creating the database (parallelism and fast recovery, among others).

## Typical Usage

Local development and testing environment for applications using Oracle: start the database, connect through port 1521, and tear it down without touching your main installation.

## Background Experience

Senior Oracle DBA with over 25 years of experience: administration of Oracle 9i to 23c, migrations (including 11g to 19c of 90 GB), Data Guard and RMAN with 99.9% availability, and disaster recovery for more than 35 databases.

## Author

Jovanni Segura Isla — Senior DevOps Engineer | Senior Oracle DBA.
