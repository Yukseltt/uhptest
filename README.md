# uhptest

**Unhappy-path testing skill for Claude Code and other agents that read `SKILL.md`.**

Ask an AI to "write tests" and you usually get the happy path: `add(2, 2) == 4`, all
green, nothing learned. `uhptest` makes the agent do the opposite: it tries to break
your code, from the general contract down to detailed edge cases, and reports what
failed.

## What it does

1. Reads the target code and writes down its contract (inputs, outputs, errors, side
   effects), listing what the contract never decided as open questions. It also reads
   the callers, because many bugs live where a return value is used as a key or
   compared, not inside the function itself.
2. Builds an unhappy-path matrix across eight layers, from general to detailed:
   contract violations, boundaries, value-specific traps, state and order,
   environment and dependencies, failure handling, security, and invariants.
3. Keeps the cases with the highest likelihood x impact.
4. Writes the tests in your project's existing framework and style, with one happy-path
   baseline and specific assertions (exact error types, not "does not crash").
5. Runs them and classifies every failure as a bug, an unclear contract or a broken
   test.
6. Reports the findings. It never weakens an assertion or edits production code to
   turn a test green unless you ask for a fix.

In a shared repository it can write and run the tests from a scratch directory, so
nothing is left in the repository.

## Install

The repository root is the skill folder. Clone it into your user skills directory so
it works in every project.

macOS / Linux:

```bash
git clone https://github.com/Yukseltt/uhptest.git ~/.claude/skills/uhptest
```

Windows (PowerShell):

```powershell
git clone https://github.com/Yukseltt/uhptest.git "$env:USERPROFILE\.claude\skills\uhptest"
```

To install it for a single project only, clone it into `<project>/.claude/skills/uhptest`
instead.

Update:

```bash
git -C ~/.claude/skills/uhptest pull
```

## Usage

In Claude Code:

```
/uhptest src/billing/invoice.py
/uhptest the parse_date function
/uhptest            # tests the files changed in the working tree
```

It also triggers on its own when you ask for edge-case, negative, boundary or
robustness tests, or say "try to break it".

## Example

For `def add(a, b): return a + b`, a happy-path test checks `add(2, 2) == 4`.
`uhptest` also finds:

| Input | Result | Verdict |
|---|---|---|
| `add(None, 1)` | `TypeError` | Expected |
| `add("2", "2")` | `"22"` | Open question: should strings be rejected? |
| `add(True, 1)` | `2` | Open question: `bool` is an `int` in Python |
| `add(0.1, 0.2) == 0.3` | `False` | Float precision; compare with `math.isclose` |
| `add(float("inf"), float("-inf"))` | `nan` | Open question |
| `add([1], [2])` | `[1, 2]` | Duck-typing leak |

The value is not a green test suite. It is the list of decisions nobody made.

## Field results

Two trial runs on an existing, already tested Python service (a job search backend):

| Target | Tests | Failed | Typical findings |
|---|---|---|---|
| URL normaliser + text folding | 33 | 13 | Hash-routed job pages collapsed into one; `mailto:` turned into the company homepage; every unusable URL mapped to the same `""` key in one caller; zero-width characters broke matching |
| Job exclusion + experience filters | 25 | 10 | Excluding `SAP` also removed `Sapiens`; keyword `AI` removed `Retail` jobs; `java` removed `JavaScript`; phrase matched across title and summary |

The original test suites for both targets were green.

## Files

- `SKILL.md`: the workflow the agent follows
- `references/catalog.md`: the full unhappy-path checklist for each layer

## License

MIT
