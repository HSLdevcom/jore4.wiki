# Database Rollback

This page describes how to roll back an existing database's data and schema to a previous version

Draft:
- set env branch to previous commit with desired schema migrations
- mention how repeatable migrations work
- mention how to manually run down migrations in running hasura containers
- should probably resolve the issues manually instead of the down migrations
- could just run the proper down migrations manually, from e.g. DBeaver
- should mention where to find info on connecting to database (VPN, bastion host up, where the db secrets are found from)
- where to find db backups in azure (mention retention date)