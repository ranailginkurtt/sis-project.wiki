# Demo Script (presentation day)

## Before the demo
- Docker Desktop is running, terminal font is large
- Clean start: `./scripts/reset.sh` then `./scripts/start.sh` (image is cached)

## Steps
1. `./scripts/start.sh` — network, volume, PostgreSQL, pg_isready wait, app build
2. `./scripts/status.sh` — everything Up / exists / ready
3. `./scripts/start.sh` again — idempotent, no errors
4. CRUD cycle:

        ./sis add --id 1001 --name Ali --surname Yilmaz --dept CSE --email ali@school.edu
        ./sis list
        ./sis update --id 1001 --email ali.yilmaz@school.edu
        ./sis list

5. Errors: same id again (duplicate), `--email bad-email` (validation)
6. Volume: `./scripts/stop.sh`, `./scripts/start.sh`, `./sis list` — Ali is still there
7. `./sis delete --id 1001`, `cat logs/sis.log`, `./scripts/test.sh`
8. GitHub: green CI, PRs, project board, Wiki, Docker Hub link
