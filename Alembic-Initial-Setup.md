# Alembic: Initial Setup

## Overview
Alembic is a database migration tool for SQLAlchemy. It allows you to manage changes to your database schema, making it simpler to manage upgrades and rollbacks. In a FastAPI project, Alembic works in conjunction with SQLAlchemy models to handle schema changes programmatically.

## Initial Setup

### Initialize Alembic Folder
Run the following command in the terminal
> ```bash
> alembic init alembic
> ```

### Update Alembic and app files:

1. **alembic.ini**
   - Locate the variable `sqlalchemy.url` and set its value to your database URI.

2. **db_models.py**
   - Update or create `app/database/db_models.py`
   - All the SQLAlchemy models as well as the `BaseDB` model need to be imported. Be sure that `BaseDB` is the last model imported.
   > ```python
   > from app/api/v1/example/models import ExampleModelDB
   > from app/api/v1/base_models import BaseDB
   > ```

3. **alembic/env.py**
   - Import the `BaseDB` model from `db_models.py` and set it as the target metadata. The `env.py` file will have a `target_metadata` variable that you can use.
   > ```python
   > from app.database.db_models import BaseDB
   > target_metadata = BaseDB.metadata
   > ```

4. **docker-compose.yml** and **docker-[project name]-swarm.yml**
   - Add an alembic variable to the `environment` section of both Docker compose files.
   > ```yaml
   > environment:
   >   # existing variables
   >   ALEMBIC_INI_FILE: "alembic.ini"
   > ```

5. **Docker/Dockerfile.[app_name]** and **Docker/Dockerfile.[app_name]_swarm**
   
   The following commands either need to be added or updated:
   - Add `alembic` to apt-get command,
     > ```dockerfile
     > RUN apt-get update \
     >     && apt -y install vim ... \ # alembic(add if not already present)
     >     && apt-get clean
     > ```
   
   - `alembic.ini` file and `alembic` folder need to be copied to the container.
     > ```dockerfile
     > # copy alembic related content
     > COPY alembic.ini /app
     > COPY ./alembic/ /app/alembic
     > ```

6. **Docker/entrypoint_localhost.sh** and **Docker/entrypoint_swarm.sh**

   Confirm that the following code is present in both `entrypoint.sh` files. If not present, add the code above the final app startup command at the end of the file.
   > ```shell
   > if [ -f "${ALEMBIC_INI_FILE}" ]; then
   >   echo "Alembic config file '${ALEMBIC_INI_FILE}' exists, getting alembic ready..."
   > 
   >   export CONN="sqlalchemy.url = \
   >       postgresql\:\/\/${POSTGRES_USER}\:${POSTGRES_PASSWORD}\@${POSTGRES_HOSTNAME}\:${POSTGRES_PORT}\/${POSTGRES_DB}"
   > 
   >   # back up original ini file for good measure
   >   cp ${ALEMBIC_INI_FILE} "${ALEMBIC_INI_FILE}.bak"
   >   echo "Setting alembic connection string to use env vars for sqlalchemy.url..."
   > 
   >   # replace the connection string with the new connection string
   >   sed -i "s/sqlalchemy.url.*/$CONN/" ${ALEMBIC_INI_FILE}
   > 
   >   echo "Running alembic migrations..."
   >   alembic upgrade head
   > else
   >   echo "Alembic config file '${ALEMBIC_INI_FILE}' does not exist, skipping Alembic migrations..."
   > fi
   > ```


7. **run.sh** and **debug.sh**
   
   Ensure that both these scripts include the following code that is used to check for existing migrations and create a new one if none are found:
   > ```shell
   > echo "Starting db container..."
   > docker-compose up --build -d project_db
   > 
   > echo "Sleeping for 8 seconds..."
   > sleep 8
   > 
   > if [ -d "$VERSIONS_DIR" ] && [ "$(find "$VERSIONS_DIR" -maxdepth 1 -type f ! -name '.*' | wc -l)" -gt 0 ]; then
   >     echo "Existing Alembic migrations found. Running migrations..."
   > else
   >     echo "No existing Alembic migrations. Creating new migration next..."
   >     alembic revision --autogenerate -m "Initial migration"
   > fi
   > ```

## Running Migrations

The direct alembic terminal commands are shown below. In most of the FastAPI applications the `migrate.sh` script can be used to accomplish the same thing. See the [Alembic DB Migrations](https://github.com/jcrowley3/magic_signon/wiki/Alembic-DB-Migrations) doc for additional information on `migrate.sh`.

- To run migrations:
  > ```bash
  > alembic upgrade head
  > ```
- To create a new migration:
  > ```bash
  > alembic revision --autogenerate -m "description_here"
  > ```

## Rollback
To rollback to a previous version:
> ```bash
> alembic downgrade -1
> ```

## Limitations
- Complex schema changes may require manual intervention.
- Alembic cannot detect every kind of change made to the SQLAlchemy model; some may need manual scripting.

## Best Practices
- Test migrations on a staging environment before applying to production.
- Keep your migration scripts source-controlled.

## Troubleshooting
- Errors can occur due to incorrect `alembic.ini` settings or missing environment variables. Verify your configurations.
- Conflicting migrations: resolve by merging the heads or manually editing the scripts.
