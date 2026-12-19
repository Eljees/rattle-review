# Contributing

The best first contribution is a new weakening pattern. Each rule is
small on purpose.

1. Add the pattern to `rattle_review/review.py` with a category name
   and a detail message that says what was weakened, not just that
   something matched.
2. Add a fixture diff under `tests/fixtures/` or an inline diff in
   the test, and assert the category fires.
3. Add a clean counterpart: the strengthening version of the same
   edit must not be flagged, or must be flagged only as "changed"
   for human review.
4. Open a PR. One pattern per PR keeps review fast.

Pattern ideas: `assert True` replacements, loosened regexes in
validators, `==` changed to `in` in assertions, timeout increases
that hide hangs, `strict` flags turned off in type checkers,
removed `#[total]` or termination annotations, widened exception
handlers that swallow failures.

Reports of a real weakening diff that slipped through are just as
valuable. Include the diff, redacted as needed.

One rule: no overselling. This is a heuristic tripwire. README and
messages must never claim it proves a contract was or was not
weakened.
