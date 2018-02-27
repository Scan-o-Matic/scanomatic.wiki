Here's how to initialize the database for scan-o-matic. It is assumed that you have installed PostgreSQL and can run the following commands as the postgres superuser (usually called `postgres`).

### Set-up
Names for the (postgres) user that will be used by Scan-o-matic and the database.

```sh
username=scanomatic
database=scanomatic
```

### Create postgres user with a password
```sh
$ createuser --encrypted --pwprompt $username
```

### Create database
```sh
$ createdb $database
```

### Grant privileges on database
```sh
$ psql -c "grant all privileges on database $database to $username ;"
```

### PostgreSQL extensions
```sh
$ psql --dbname $database -c "CREATE EXTENSION btree_gist;"
```