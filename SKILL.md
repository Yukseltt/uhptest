---
name: uhptest
description: Write and run unhappy-path tests that try to break code instead of confirming it works. Use when the user asks for unhappy-path, negative, edge-case, boundary, failure-mode or robustness tests, says "test this properly" or "try to break it", or invokes /uhptest. Works from the general contract down to detailed edge cases, in any language and test framework.
---

# uhptest: unhappy-path testing

Default AI-written tests confirm the obvious: `add(2, 2) == 4`. This skill does the
opposite. Its job is to find inputs, states and environments where the code
misbehaves, and to prove it with a test.

A test that passes on the first run tells you little. A test that fails and exposes a
real bug is the best possible outcome of this skill.

## Workflow

### 1. Pin the target and its contract

- Identify the target: a function, class, module, endpoint, CLI command or the current
  diff. If the user gave none, ask, or use the files changed in the working tree.
- Read the code, its callers, type hints, docstrings, README and existing tests. Find
  out what the code **promises**: accepted inputs, return values, raised errors, side
  effects.
- Find out how callers **use** the return value: as a dict or set key, with an
  `or` fallback, in an equality check, as input to another function. Bugs often live
  at that seam, not inside the function. A sentinel such as `""` or `None` that is
  harmless alone can merge unrelated records once a caller uses it as a key.
- Write the contract down in 3-6 lines before testing. Where the contract is silent
  (for example, "what should `add(None, 1)` do?"), list it as an **open question**.
  Do not invent the answer and then test for it.

### 2. Build the unhappy-path matrix, general to detailed

Go through the layers in order. Each layer is more specific than the previous one.
Use `references/catalog.md` for the full checklist of each layer.

1. **Contract violations**: missing, extra, `None`/null, wrong type, wrong shape.
2. **Boundaries**: empty, zero, one, negative, min/max, off-by-one, very large.
3. **Value-specific traps**: NaN, infinity, float precision, overflow, Unicode,
   locale casing (Turkish `İ/ı`), whitespace, timezones, leap days.
4. **State and order**: called twice, called out of order, reentrancy, concurrent
   calls, stale cache, partially initialised objects.
5. **Environment and dependencies**: file missing, permission denied, disk full,
   network timeout, malformed response, slow dependency, missing env variable.
6. **Failure handling**: an error halfway through. Is state rolled back? Are
   resources (files, locks, connections) released? Is the error message useful
   and free of secrets?
7. **Security and abuse**: injection, path traversal, oversized input, resource
   exhaustion, unauthorised caller.
8. **Invariants**: properties that must hold for every input (round-trip,
   idempotency, ordering, conservation). Use property-based testing when the project
   already has a library for it (Hypothesis, fast-check, proptest, jqwik).

Skip cases the language or framework already makes impossible (for example, wrong
argument types in a compiled, statically typed call). Note them as "covered by the
type system" rather than writing a pointless test.

### 3. Prioritise

Score each candidate by **likelihood x impact** and keep the strongest ones. Prefer
a smaller set of sharp tests over a long list of trivial ones. A good target is
10-25 tests for a single function, more for a module. Always include the cases that
the code's own logic hints at (every `if`, `try`, loop bound and early return is a
place where an edge lives).

Show the matrix to the user as a short table before writing tests when the target is
large (a whole module or service). For a single function, go straight to writing.

### 4. Write the tests

- Use the project's existing test framework, layout, naming and fixtures. Do not add
  a new dependency without asking.
- Decide where the tests live. By default, add them next to the existing tests. If the
  repository is shared with other people, or the user asks for it, write them outside
  the repository (a scratch directory), import the code through `PYTHONPATH` or the
  language's equivalent, and run them from that directory so no cache files
  (`.pytest_cache`, `__pycache__`, coverage files) are left in the repository. Check
  `git status` afterwards.
- Keep exactly one happy-path test as a baseline, so a failure elsewhere is not
  caused by broken setup.
- Name each test after the scenario and the expected behaviour:
  `test_add_rejects_none_with_type_error`, not `test_add_3`.
- Assert the **specific** outcome: the exact error type, the message fragment, the
  returned value, the state after the call. `pytest.raises(Exception)` or "does not
  crash" is not an assertion.
- Group variants with parametrisation instead of copy-paste.
- Tests must be deterministic: fixed seeds, frozen clocks, no `sleep`, no real
  network. Mock the dependency, never the behaviour under test.
- When the expected behaviour is an open question, write the test anyway, mark it
  (`xfail`, `skip` with reason, or a `TODO(contract)` comment) and list it in the
  report.

### 5. Run and classify

Run the new tests. Classify every result:

| Result | Meaning | Action |
|---|---|---|
| Pass | The code handles this case | Keep the test |
| Fail, clear bug | The code breaks its own contract | Report it as a finding |
| Fail, unclear contract | Nobody decided what should happen | Ask the user |
| Error in the test | The test itself is wrong | Fix the test |

**Never** weaken an assertion, delete a failing test or change production code to
make a test pass unless the user asks for a fix. The failing test is the deliverable.

### 6. Report

End with a short report:

- Target and the contract you assumed.
- Counts: tests written, passed, failed, open questions.
- Findings, most severe first: the failing input, what happened, what was expected,
  and the test name that reproduces it.
- Open contract questions the user needs to decide.
- Layers you skipped and why.

Offer to fix the findings as a separate step.

Finish with a machine-readable verdict line, read by other skills such as a
pre-publish orchestrator:

```
UHPTEST: BLOCK|WARN|CLEAN written=<n> passed=<n> failed=<n> open_questions=<n>
```

- **BLOCK**: the existing test suite is broken, or a failing test exposes a confirmed
  high-impact bug (data loss, wrong results on common input, crash on normal use,
  security issue).
- **WARN**: other failing tests or open contract questions.
- **CLEAN**: every new test passes and no open questions remain.

## Example

Target: `def add(a, b): return a + b`

Happy-path baseline: `add(2, 2) == 4`.

Unhappy paths worth testing (Python):

- `add(None, 1)` raises `TypeError` (contract violation)
- `add("2", 2)` raises `TypeError`, while `add("2", "2")` silently returns `"22"`
  (open question: should strings be rejected?)
- `add(True, 1) == 2` because `bool` is an `int` (open question)
- `add(0.1, 0.2) == 0.3` fails because of float precision; the test should use
  `math.isclose` or the contract should say "integers only"
- `add(float("nan"), 1)` returns `nan`; `add(float("inf"), float("-inf"))` returns `nan`
- `add(10**100, 1)` works in Python but overflows in languages with fixed-width ints
- `add([1], [2])` returns `[1, 2]` (duck typing leak, open question)
- Property: `add(a, b) == add(b, a)` for all integers (Hypothesis)

The useful output here is not "all green". It is the list of open questions that
show the function's contract was never written down.
