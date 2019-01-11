# Database

TalentMAP uses PostgreSQL 9.6 as it's data store.

## Configuration

There are two specific files that require configuration.

`pg_hba.conf` - this file is where user access is configured

`postgres.sql` - the core configuration for there server.  The IP binding is for listening is defined here.

## Operating Services

### Check DB Status

`service postgres-9.6 status`

### Restart DB

`service postgres-9.6 restart`

### Stop DB

`service postgres-9.6 stop`

