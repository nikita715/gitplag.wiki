# How to run the application

1. Create a directory on your machine that will be used by the application.
2. Register in [Moss](http://moss.stanford.edu).
3. When you get the email from Moss you should copy the code at the bottom and save it to the file with name _moss.pl_ in your prepared directory.
4. Create a [PostgreSQL](https://www.postgresql.org) database on your machine.
5. Create file _env.list_ in your directory with the following content:

```
REDINK_DATASOURCE_URL=jdbc:postgresql://host.docker.internal:[postgresql-port]/[database-name]
REDINK_DATASOURCE_USERNAME=[postgresql_username]
REDINK_DATASOURCE_PASSWORD=[postgresql_password]
```

6. Run the folowing commands:

```
export REDINK_SOURCE_DIR=path/to/your/directory
docker pull nikstep/redink
docker run -v $REDINK_SOURCE_DIR:/mnt/redink --env-file $REDINK_SOURCE_DIR/env.list  -p 8082:80  --name redink nikstep/redink
```