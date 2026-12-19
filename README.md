# rattle-review

AI agents quietly weaken the contract to make the code pass. The
Requires line gets vaguer, the assert disappears, the failing test
gets a skip marker, the coverage bar drops from 90 to 60. Every one
of those edits looks small in a diff. Together they are how
"all tests pass" stops meaning anything.

rattle-review reads the diff and flags the weakening:

- Removed or changed `Requires:` / `Ensures:` lines in markdown
  contracts, specs and proof files
- Removed `@requires` / `@ensures` decorators
- Deleted test files and removed assertion lines
- Added skip/xfail markers (`pytest.mark.skip`, `@unittest.skip`,
  `it.skip`, `@Ignore`, ...)
- Lowered coverage / `fail-under` thresholds in config
- Removed `PROOF` / `EVIDENCE` sections or files

Named for [Anthropic's Rattle](https://github.com/anthropics/rattle),
where the contract is the thing you trust. Not affiliated with
Anthropic. If the contract is what you trust, an edit that weakens
it deserves a human look.

## Usage

```sh
pip install rattle-review   # or run from a checkout

rattle-review --base main            # diff main...HEAD
rattle-review --diff-file pr.diff    # a saved unified diff
rattle-review --base main --json     # machine-readable
```

Exit codes: `0` clean, `1` weakening found, `2` usage or I/O error.

Sometimes weakening is legitimate: a contract moved, a test was
wrong, a threshold was unrealistic. Say so in writing:

```sh
rattle-review --base main --allow reason.txt
```

The reason file must be non-empty. Findings are still printed, with
your reason attached, and the exit code becomes 0. The point is not
to block the change. The point is that nobody weakens a contract
silently.

## GitHub Action

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0
- uses: gsing120/rattle-review@v1
  with:
    base: ${{ github.event.pull_request.base.sha }}
```

## Example

```text
[contract-changed] contracts/money.md: Requires/Ensures contract line removed or changed; confirm it was not weakened to make code pass.
    - Requires: amount is positive and covered by the balance
[assert-removed] tests/test_pay.py: Assertion removed; the test now checks less.
    - assert transfer(100, 30) == 70
[threshold-lowered] pyproject.toml: fail-under lowered from 90 to 60.
rattle-review: 3 weakening finding(s). Restore the contract/test, or pass --allow REASON_FILE with a written justification.
```

## Honest limits

This is a heuristic diff scan, not a proof and not a semantic
analysis. It reads changed lines, not meaning: a contract rewritten
to be stronger still gets flagged as changed, and a weakening
phrased in a way the patterns do not recognise will slip through.
Treat it as a tripwire that forces a human to look, which is
exactly the moment agents skip.

## The rattle-* family

- [rattle-kit](https://github.com/gsing120/rattle-kit): contract-first Rattle project scaffold and templates
- [rattle-ensures](https://github.com/gsing120/rattle-ensures): requires/ensures contracts for Python today
- [rattle-gate](https://github.com/gsing120/rattle-gate): CI gate for security-sensitive PRs
- [skill-scan](https://github.com/gsing120/skill-scan): safety scanner for agent skills

MIT licence.
