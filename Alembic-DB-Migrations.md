# Alembic DB Migrations

## Table of Content
- [Alembic Docs](https://alembic.sqlalchemy.org/en/latest/tutorial.html)
- [Alembic: Initial Setup (project wiki)](https://github.com/jcrowley3/magic_signon/wiki/Alembic-Initial-Setup)

## Overview

Alembic is a database migration tool for SQLAlchemy, a database ORM toolkit for Python. It allows you to manage changes to database schemas, making it simpler to manage upgrades and rollbacks. In our FastAPI project, Alembic works in conjunction with the SQLAlchemy models to handle schema changes programmatically. Most of the FastAPI applications have `run.sh`, `debug.sh`, and `migrate.sh` scripts that handle most Alembic migration functionality. For in-depth explanations, keep reading.

### Using `run.sh` and `debug.sh`

These two scripts are used to build the Docker containers locally. As part of that startup process, it checks if there are Alembic migrations present. If there is, it runs the migrations. If not, the commands to create an initial migration are run.

#### Execution

- Build the app and database containers:
  > ```python
  > ./run.sh
  >```
- Build the app and database containers and launch the app in debug mode:
  > ```python
  > ./debug.sh
  > ```

### Using `migrate.sh`

This script abstracts out some of the basic Alembic database migration commands. It supports creating, upgrading, and downgrading migrations.

#### Execution

- Create a New Migration:
  > ```python
  > ./migration.sh --make "optional migration name"
  > ```
- Upgrade to Latest Migration
  > ```python
  > ./migrate.sh --up
  > ```
- Downgrade Migrations
    > ```python
    > ./migrate.sh --down       # Default: 1 step
    > ./migrate.sh --down 3     # Example: 3 steps
    > ```

## Key Points

- Avoid combining `--make` with `--up` or `--down`.
- Prior to migrations, especially downgrades, back up the database.
- After using `--make`, inspect generated migration files to confirm accurate changes.

## Avoiding Migration Conflicts

When multiple developers are working on the same project repo, managing Alembic migrations effectively becomes critical to avoid conflicts. Here are some strategies to mitigate this issue.

### Strategies

#### Branch-Based Workflow

- Workflow: Work in feature branches that are cut from the staging branch.
- Migrations: Generate new migrations in your feature branch.

#### Coordinate Migrations

- Latest Code: Before pushing migrations, pull the latest codebase.
- Rebase: Rebase your feature branch to include any new migrations from the upstream branch.

#### Manual Conflict Resolution

1. Identification: Identify conflicting migration files.
2. Resolution: Manually edit the migration script to reconcile differences. Update the `down_revision` to point to the correct parent migration.
3. Rebuild local containers to ensure that changes have propagated:

#### Test Migrations

- Rollback and Apply: After resolving conflicts, test migrations locally by rolling back and applying them. Ensure it works as expected.

#### Communication

- Team Updates: Keep the team informed about new migrations.
- Code Reviews: Use code reviews to ensure only conflict-free migrations are merged.

By following these strategies, you can minimize the likelihood of encountering migration conflicts.
