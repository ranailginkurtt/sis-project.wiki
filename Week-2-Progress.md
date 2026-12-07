# Week 2 Progress (02.12 – 08.12)

## Done
- Dockerfile for the C++ app (ubuntu:24.04, libpqxx) and .dockerignore (#16)
- start.sh: idempotent, creates network and volume, starts PostgreSQL, waits with pg_isready (#17)
- stop.sh: removes container and network, keeps the volume (#19)
- status.sh: shows container, network, volume and DB status (#20)
- reset.sh: removes everything including the volume (#21)
- push.sh: multi-arch build (amd64 + arm64) and push to Docker Hub (#22)
- First image pushed: ranailginkurtt/sis-project-app:v0.1
- Docker Hub link added to README (#23)

## Problems
- Long command pastes broke in the terminal; solved by splitting into smaller blocks.
- Building the amd64 image on Apple Silicon is slow (emulation); first push took about 5 minutes.

## Next week
- Connect to PostgreSQL with libpqxx
- Implement add, list, update, delete with transactions
- Input validation, logging, unit and integration tests
- GitHub Actions CI, INSTALL.md, MANUAL.md, v1.0
