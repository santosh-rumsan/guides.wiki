Option 1: Install `pg_cron` inside postgres docker

```
apt-get update && apt-get install -y curl
apt-get -y install postgresql-16-cron
```

Option 2: Build the custom pg docker with `pg_cron`
```
FROM postgres:15.8
RUN apt-get update && apt-get install -y curl


RUN apt-get -y install postgresql-16-cron
RUN echo "shared_preload_libraries='pg_cron'" >> /usr/share/postgresql/postgresql.conf.sample
RUN echo "cron.database_name='your_db_name'" >> /usr/share/postgresql/postgresql.conf.sample
```

***
Reference:\
* https://stackoverflow.com/questions/61582682/installing-and-using-pg-cron-extension-on-postgres-running-inside-of-docker-cont
* https://github.com/citusdata/pg_cron


## Some useful steps:
The error message `"ERROR: unrecognized configuration parameter 'cron.database_name'"` indicates that PostgreSQL doesn't recognize the `cron.database_name` parameter, which is used by `pg_cron` to specify the database where scheduled jobs should run.

This typically occurs if `pg_cron` is not correctly installed or if the `shared_preload_libraries` parameter does not include `pg_cron`. Here’s how to address this issue:

### 1. **Ensure `pg_cron` is Installed**

First, confirm that `pg_cron` is correctly installed. If it’s not, follow the installation steps I mentioned earlier. After installation, check for the `pg_cron` extension by running:

```sql
SELECT * FROM pg_available_extensions WHERE name = 'pg_cron';
```

This should return a result if `pg_cron` is available.

### 2. **Update `postgresql.conf`**

Make sure `pg_cron` is included in the `shared_preload_libraries` parameter of your PostgreSQL configuration file (`postgresql.conf`). This parameter is required to preload the `pg_cron` extension when the server starts.

1. Open the `postgresql.conf` file, typically located in `/etc/postgresql/14/main/` or `/var/lib/pgsql/14/data/`.

2. Find the `shared_preload_libraries` line, and add `pg_cron` to it:

   ```conf
   shared_preload_libraries = 'pg_cron'
   ```

   If other libraries are already listed, just append `pg_cron` to the existing list, separated by a comma.

3. Save the file and restart the PostgreSQL service to apply the changes:

   ```bash
   sudo systemctl restart postgresql
   ```

### 3. **Configure `cron.database_name`**

After ensuring `pg_cron` is correctly preloaded, configure the `cron.database_name` parameter to specify which database should be used by `pg_cron`:

1. Connect to your PostgreSQL instance and execute:

   ```sql
   ALTER SYSTEM SET cron.database_name = 'your_database_name';
   ```

   Replace `'your_database_name'` with the name of the database where you want to schedule jobs.

2. Reload the configuration to apply this change:

   ```bash
   sudo systemctl reload postgresql
   ```

### 4. **Create the `pg_cron` Extension in the Database**

After configuring `cron.database_name`, create the `pg_cron` extension in the specified database:

```sql
CREATE EXTENSION pg_cron;
```

### 5. **Verify the Setup**

To ensure everything is working, you can list the running jobs and verify the installation:

```sql
SELECT * FROM cron.job;
```

This should show you the `pg_cron` jobs, if any have been scheduled.

### Summary

The error you're seeing usually results from one of these issues:
- `pg_cron` is not included in `shared_preload_libraries`.
- `pg_cron` is not installed properly.
- The `cron.database_name` configuration is not set correctly.

By following the above steps, you should be able to resolve the error and configure `pg_cron` to schedule jobs in PostgreSQL.