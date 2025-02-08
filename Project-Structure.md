# Project Structure

The `magic_signon` project is organized as follows:

```
magic_signon/
├── .github/workflows/
├── .vscode/
├── Docker/
├── alembic/
│   ├── versions/
│   └── env.py
├── app/
│   ├── actions/
│   │   └── endpoint_actions.py  # endpoint functions called in endpoint routers
│   ├── configs/
│   │   ├── database_configs.py  # environment configs
│   │   └── run_configs.py  # environment run configs
│   ├── database/
│   │   ├── base_crud.py # 
│   │   ├── config.py
│   │   └── db_models.py #  Defines db table metadata used by Alembic during migrations.
│   ├── libraries/
│   │   └── 3rd_party_library.py
│   ├── models/
│   │   ├── base_models.py
│   │   ├── db_models.py  # SQLAlchemy table models
│   ├── routers/v1/
│   │   └── API_endpoint_router.py  # route specific API endpoints
│   ├── schemas/
│   │   └── endpoint_schemas.py  # Pydantic validation schemas
│   ├── templates/system_templates/
│   │   └── email_template.html
│   ├── utilities/
│   │   └── utils.py. # global utils
│   ├── worker/
│   │   ├── task_specific_worker.py
│   │   └── utils.py. # worker utils
│   ├── api_routes.py  # combines all routes into a single `APIRouter` object
│   ├── dependencies.py  # global dependencies
│   ├── main.py
│   ├── middleware.py
│   ├── pagination.py
│   └── producer.py  # job producer for testing SQS job queue
├── postgresDB-data/ 
├── tests/
│   ├── integration_tests/
│   ├── postman/  # endpoint postman collection
│   ├── unit_tests/
│   ├── conftest.py  # pytest factory functions
│   ├── postman.sh
│   └──  testutil.py
├── alembic.ini
├── build-localstack.sh  # start AWS service localstack container
├── debug.sh  # run app in debug mode
├── docker-compose-queue.yml  # localstack SQS container configs
├── docker-compose.debug.yml  # app containers w/ debug configs
├── docker-compose.yml  # app containers configs
├── hard-restart.sh
├── migrate.sh  # alembic helper script
├── requirements.txt
├── run-postman.sh # run postman endpoint tests
├── run-pytests.sh
└── run.sh. # start all app containers
```

## Directory Breakdown

- **`.github/workflows/`**: GitHub Actions workflows for CI/CD pipelines.

- **`.vscode/`**: Debug configs and related tasks for VSCode.

- **`Docker/`**: Docker-related dockerfiles and entrypoint config scripts.

- **`alembic/`**: Database migration scripts managed by Alembic.
  - **`versions/`**: Stores individual migration scripts.
  - **`env.py`**: Alembic environment configuration.

- **`app/`**: Main application code.
  - **`actions/`**: API route definitions.

  - **`configs/`**: Configuration files for database and runtime settings.
  - **`database/`**: Modules for database CRUD, session configs, and model definitions.
  - **`libraries/`**: Utility classes for accessing 3rd party services.
  - **`models/`**: SQLAlchemy data models representing database tables.
  - **`routers/`**: API route definitions oranized by version and functionality.
    - **`v1/`**: Version 1 API endpoints.
      - **`API_endpoint_router.py`**: Individual API endpoints.
  - **`schemas/`**: Pydantic schema definitions for request and response validation.
  - **`templates/`**: Stores HTML templates for system-generated content.
  - **`Utilities/`**: Utility modules with helper functions and decorators.
  - **`workers/`**: Worker modules for background tasks and related utilities.
  - **`main.py`**: Entry point of the application.
  - **`middleware.py`**: Logging middleware
- **`postgresDB-data/`**: File created during local development to allow for DB persistence beyond the life of the DB container.
- **`tests/`**: Test cases for the application.

- **`alembic.ini`**: Configuration file for Alembic.

- **`docker-compose.yml` (queue, debug, and base compose)**: Docker Compose configuration for setting up the application environment.

- **`pyproject.toml`**: Linting configuration.

- **`requirements.txt`**: List of Python dependencies.

Project aligns with best practices for FastAPI projects, demonstrated in the [fastapi-best-practices](https://github.com/zhanymkanov/fastapi-best-practices) repo.