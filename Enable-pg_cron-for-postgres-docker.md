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