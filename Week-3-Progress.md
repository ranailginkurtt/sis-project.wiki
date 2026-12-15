# Week 3 Progress (09.12 – 18.12)

## Done
- PostgreSQL connection with libpqxx, students table (#25)
- add and list commands, input validation, ./sis wrapper (#26)
- update and delete with transactions (commit / rollback) (#27)
- Logging of every command to logs/sis.log (#28)
- 17 tests: 10 unit + 7 integration, scripts/test.sh (#29)
- GitHub Actions CI: shellcheck, build + tests, Docker build (#30)
- INSTALL.md, MANUAL.md and README update (#31)

## Problems
- One CI Docker job got stuck on GitHub's side; cancelled it, the re-run was green.
- actions/checkout@v4 showed a Node 20 warning; upgraded to v5.

## Next
- Release to main, tag v1.0, push v1.0 image to Docker Hub
- Blackboard submission, presentation slides and demo rehearsal
