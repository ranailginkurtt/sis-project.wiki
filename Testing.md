# Testing

Run all tests: `./scripts/test.sh` (system must be running).
CI runs the same tests on every push with a real PostgreSQL.

## Unit tests (10) — input validation, no database
valid id, id with letters, empty/zero id, too long id, valid email,
invalid email, empty text, text > 50 chars, complete student, student without department

## Integration tests (7) — real PostgreSQL
add then list, duplicate id throws, update changes only given field,
update unknown id, delete, delete unknown id, failed update rolls back

Integration tests use ids 900001+ and delete them, so real data is not touched.
