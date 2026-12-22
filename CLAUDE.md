# Claude guidance for the Matternet ArduPilot fork

@AGENTS.md

## Copter tests that CI skips

Some Copter autotests are skipped in CI because they are unreliable on GitHub
runners. They are the entries marked "on GitHub runners" in `disabled_tests()`
in `Tools/autotest/arducopter.py`; the comment above them says which changes
each one matters for.

**If your change touches one of those areas, you MUST run the matching tests
locally before opening a PR, and report the results in the PR description.**
CI will not run them for you. Skipped tests still run when named explicitly:

```sh
Tools/autotest/autotest.py build.Copter test.Copter.<TestName>
```
