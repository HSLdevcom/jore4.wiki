# Database Rollback

This page describes how to roll back an existing database's data and schema to a previous version

Draft:
- should create a backup from the current state and memorized where the current flux branch is
- should remind that we have multiple logical databases
- should remind that mapmatchingdb is not in scope of this guide as it's a separate instance, running in docker and not backed up at all as it's stateless and gets its data populated at runtime from the blob storage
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