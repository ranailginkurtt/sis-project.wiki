# Week 1 Progress (25.11 – 02.12)

## Done
- Created GitHub and Docker Hub accounts with school email (`ranailginkurtt`)
- Set up development environment on macOS (Apple Silicon): Docker Desktop, Git, GitHub CLI, shellcheck
- Created repository with `main` and `develop` branches, branch protection enabled (PR required)
- Created 3 milestones (one per week) and 10 issues
- Created the GitHub Projects board and linked all issues
- Added PR template with self-review checklist (#11)
- Added project structure: `src/`, `include/`, `tests/`, `scripts/`, `CMakeLists.txt` (#12)
- Added `.env.example` and `start.sh` / `stop.sh` skeletons with `set -euo pipefail` and `trap` (#13)

## Problems
- Docker daemon was not running at first; solved by opening Docker Desktop.

## Next week
- Write the Dockerfile for the C++ app
- Implement start.sh: network, volume, PostgreSQL container, pg_isready, app container
- Add status.sh and push the first image to Docker Hub
