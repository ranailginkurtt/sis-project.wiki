# Q&A Preparation

**Why no Docker Compose?** Not allowed; orchestration is done with Bash scripts.

**Image vs container?** Image is the template, container is a running copy of it.

**What does the volume do?** Keeps database data outside the container, so data survives stop/start.

**How does the app find the database?** Same Docker network, by container name `sis-postgres`.

**Idempotent?** Running start.sh twice gives the same result without errors.

**set -euo pipefail?** Stop on errors, on unset variables and on failures inside pipes.

**Transaction?** All or nothing: commit on success, rollback on error or when the id is not found.

**SQL injection?** Parameterized queries ($1, $2...) send values separately from the SQL.

**Why multi-arch image?** Built for amd64 and arm64 so it runs on Intel and Apple Silicon.
