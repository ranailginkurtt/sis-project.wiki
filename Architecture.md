# Architecture

    +------------------- sis-network (private bridge) -------------------+
    |                                                                     |
    |   sis-project-app (C++ CLI)  ---- SQL (libpqxx) ---->  sis-postgres  |
    |   built from our Dockerfile                          official image  |
    |                                                            |        |
    +------------------------------------------------------------|--------+
                                                                 |
                                                     sis-pgdata (named volume)

## Components
- **sis-postgres**: official PostgreSQL image. Data is stored in the named volume `sis-pgdata`, so it survives when the container is removed.
- **sis-project-app**: our C++ CLI (Ubuntu 24.04 + libpqxx). It runs, does one command and exits (`--rm`).
- **sis-network**: private bridge network. The app reaches the database by name (`DB_HOST=sis-postgres`). No port is opened to the outside.

## Orchestration
Bash scripts instead of Docker Compose: start.sh, stop.sh, status.sh, reset.sh, test.sh, push.sh.
All scripts use `set -euo pipefail`, `trap`, read settings from `.env`, and pass shellcheck.
