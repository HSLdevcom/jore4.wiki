# Database Rollback

This page describes how to back up and how to restore the JORE4 database's data and schema to a previous version.

Note that this how-to is only concerning the Azure Database for PostgreSQL (flexible server) instance. Other databases, like jore4-mapmatchingdb are not considered in this article (Anyway, jore4-mapmatchingdb is a stateless container and is filled up with data on start-up from the blob storage, thus no need to back up).

## How to back up

### Azure, automatically

Azure automatically creates a full snapshot of the database once a day. These snapshots by default are retained for a week (for production it's set to 30 days). Also the transaction logs are stored, so it's possible to restore a version of the database in any point of time (PITR). Read more about backups and restoring at [azure](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-backup-restore)

### Azure, manually

In theory it's possible to manually create a snapshot of the current database in Azure with Backup Center. I tested it however and it only seemed to work with single-server PostgreSQL only. Anyway, the PITR restore should work for almost all of the cases.

### pg_dump, manually

You could manually create a dump of the logical databases within the Azure PostgreSQL instance using the [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) tool. Remember that:
- You should be connected to VPN (or from office IPs)
- You should use the bastion host to create a tunnel to the database
- Currently we have networkdb, timetablesdb, authdb and jore3importerdb logical databases. You probably want to back up at least networkdb and timetablesdb, but in some cases it's good to preserve the staging table fore jore3 importer or the auth session information.

## How to fix/restore database

The instructions below uses the `prod` environment as an example. The same instructions work also with other environments.

*First rule of doing anything major with the database (including restoring an older version) is to create a backup*. In this case, you should:
- jot down the exact UTC date and time before you start messing with the database, to be able to use the point in time restore (PITR)
  - if you are paranoid, you could also create backups of the logical databases with `pg_dump` (see above)
- take note of the commit hash in `jore4-flux` repository for the `prod` branch to know that exactly which `jore4-hasura` version is deployed at the time. Hasura has the migrations that define that current database schema.
  - if you are paranoid and don't trust that the same Hasura version is deployed and running in Kubernetes as the one marked in `jore4-flux`, you should check what docker image is running from `jore4-hasura` (e.g. by checking `hsl-jore4-prod-cluster` / Workloads / `jore4-hasura`)

And important thing to note: as long as an `X` version of `jore4-hasura` container is running, every time it restarts it will run all the migrations and reach the `X` database state. If you manually make `Y` changes to the database, the `jore4-hasura` container might rerun the migrations and force the schema back to the `X` state.

### Use-case 1: fix a broken SQL function, minor fix to broken SQL data

This is the most common and the easiest to fix. Some migration that you've run with Hasura has broken an SQL function or some data. If the error is minor, you could get away with making manual changes directly in the database. Remember that when `jore4-hasura` is restarted, it'll want to rerun the migrations, possibly breaking the said SQL function or data again. So you might wanna create a hotfix version of `jore4-hasura` and deploy that instead.

### Use-case 2: 

Draft:
- set env branch to previous commit with desired schema migrations
- mention how repeatable migrations work
- mention how to manually run down migrations in running hasura containers
- should probably resolve the issues manually instead of the down migrations
- could just run the proper down migrations manually, from e.g. DBeaver
- should mention where to find info on connecting to database (VPN, bastion host up, where the db secrets are found from)
- where to find db backups in azure (mention retention date)
- how to restore: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/how-to-restore-server-portal
- restore creates new instance, let's say with name X. Have to set hsl-jore4-public-db-hostname to point at new instance. Should restart all pods that use database (e.g. from UI), currently at least: jore4-hasura, jore4-jore3-importer, jore4-auth
- can restore any version of a database using PITR (should write down correct time before restoration happens and/or create pg_dump from all logical databases (networkdb, timetablesdb, jore3importerdb, authdb, etc)