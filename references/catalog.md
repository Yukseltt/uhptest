# Unhappy-path catalog

A checklist per layer. Not every item applies to every target. Pick the ones the
code can actually reach.

## 1. Contract violations

- Required argument missing; extra unexpected argument
- `None` / `null` / `undefined` for each parameter, one at a time
- Wrong type: string instead of number, number instead of string, list instead of
  scalar, dict with missing keys, object with extra keys
- Wrong shape: nested where flat is expected, 2D where 1D is expected
- Subtypes that sneak through: `bool` as `int` in Python, `NaN` as `number` in JS,
  empty string as falsy
- Mutated input: does the function change the caller's list or dict?

## 2. Boundaries

- Empty: `""`, `[]`, `{}`, empty file, empty table, zero rows
- Zero, one, two (the first point where plural logic starts)
- Negative values where only positive make sense
- Minimum and maximum of the type, and one past each (off-by-one)
- Exactly at a limit, one below, one above (page size, max length, rate limit)
- Very large input: long strings, millions of items, deep nesting (recursion limit)

## 3. Value-specific traps

**Numbers**
- `NaN`, `+inf`, `-inf`, `-0.0`
- Float precision: `0.1 + 0.2`, comparison with `==`
- Integer overflow and underflow in fixed-width languages
- Division by zero, modulo of negatives
- Rounding mode (banker's rounding), currency as float

**Strings and text**
- Whitespace only, leading/trailing spaces, tabs, `\r\n` vs `\n`
- Unicode: accents, combining characters, emoji, right-to-left text, zero-width chars
- Locale casing: Turkish `I/ı/İ/i`, German `ß`, case-insensitive comparison
- Encoding: invalid UTF-8 bytes, BOM, mixed encodings
- Special characters: quotes, backslashes, `%`, `{}`, `<script>`, SQL metacharacters
- Numbers as strings: `"007"`, `"1e3"`, `"1,000"`, `"١٢٣"`

**Dates and time**
- Leap day, Feb 29 in a non-leap year, end of month
- Daylight saving switch (missing and repeated hour)
- Timezone-naive vs timezone-aware, UTC offsets, `Europe/Istanbul` history
- Epoch 0, dates before 1970, year 2038, far future
- Clock going backwards; two events with the same timestamp

**Collections**
- Duplicates, unsorted input, already sorted, reverse sorted
- Single element, all elements equal
- Mixed types inside one collection
- Modified while being iterated

**Files and paths**
- Missing file, empty file, directory instead of file
- Spaces, Unicode and very long names in paths
- Relative vs absolute paths, Windows backslashes, symlinks
- File changed or deleted during processing

**URLs**
- Protocol-relative links (`//host/path`), common in scraped HTML
- Non-web schemes: `mailto:`, `tel:`, `javascript:`, `data:`, `file:`
- Scheme-less input (`example.com/a`), uppercase scheme or host
- IPv6 hosts (`https://[::1]:8080/`), brackets must survive normalisation
- Internationalised hosts (`bücher.de` vs `xn--bcher-kva.de`), trailing dot (`example.com.`)
- Credentials in the URL (`user:pass@host`)
- Invalid or out-of-range ports (`:abc`, `:99999`)
- Fragments that carry meaning: hash routes of single-page apps (`#/job/1`)
- Query parameter order, duplicated keys, blank values, `+` vs `%20`
- Path details: trailing slash, `//` inside the path, `/../`, percent-encoding (`%7E` vs `~`)

## 4. State and order

- Called twice in a row (idempotency)
- Called before initialisation or after close/dispose
- Methods called in an unexpected order
- Concurrent calls from multiple threads or requests (race conditions, lost updates)
- Reentrancy: a callback calls the function again
- Stale cache after the underlying data changed
- Partially constructed object after a constructor error

## 5. Environment and dependencies

- Network: timeout, connection refused, DNS failure, slow response, partial response
- HTTP: 4xx, 5xx, 429 with `Retry-After`, redirect loop, wrong `Content-Type`
- Malformed payload: invalid JSON, missing field, extra field, wrong type, huge body
- Database: connection lost mid-transaction, unique constraint violation, deadlock
- File system: permission denied, disk full, read-only mount
- Missing or empty environment variable, wrong config value
- External API changed its response format
- Third-party library raising an exception you did not expect

## 6. Failure handling

- An error halfway through a multi-step operation: is the state consistent?
- Rollback: are partial writes undone?
- Cleanup: are files, locks, sockets and connections released in `finally` / `with`?
- Retries: is there a limit, backoff, and idempotency so a retry does not duplicate work?
- Error messages: useful, include context, do not leak secrets, tokens, personal data
  or stack traces to end users
- Swallowed exceptions: `except: pass` that hides a failure
- Error type: the documented type, not a generic one

## 7. Security and abuse

- Injection: SQL, shell, template, prompt, LDAP, header (CRLF)
- Path traversal: `../`, absolute paths, URL-encoded `%2e%2e`
- Oversized input: huge uploads, zip bombs, deeply nested JSON
- Regular expressions with catastrophic backtracking (ReDoS)
- Unauthenticated or wrong-role caller; another user's resource ID (IDOR)
- Replay of the same request; tampered signature or token

## 8. Invariants and properties

- Callers: a sentinel return value (`""`, `None`, `0`, `-1`) used as a key merges
  unrelated inputs; check every caller that stores or compares the result

- Round-trip: `decode(encode(x)) == x`, `parse(format(x)) == x`
- Idempotency: `f(f(x)) == f(x)`
- Commutativity / associativity where the domain promises it
- Conservation: totals, counts or balances stay the same after a transfer
- Ordering: output stays sorted, stable sort keeps equal elements in order
- Monotonicity: more input never yields less output where that is promised
- Model-based: compare against a simple, obviously correct reference implementation
