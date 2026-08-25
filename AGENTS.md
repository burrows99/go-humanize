<!-- swe-verify:begin (generated — edits inside this block are overwritten) -->
## Verification (swe-verify)

Changing code here means proving it ran. One command does both:

```bash
swe-verify verify --plan <plan-id> --json
```

If no plan covers what you are changing, write one first — it is committed
alongside the change, and a reviewer reads it before they look at whether the
run went green:

```bash
swe-verify plan --intent "<what this change proves>" --scope "<glob>" --json
```

Read the JSON verdict. Every finding carries a `remedy` saying what to do next.
The gate blocks when:

- a changed line was **never executed** (`SV010`) — add a step that reaches it,
  or waive it with a dated reason;
- a probe was accepted but **never verified** (`SV011`) — that is a path-mapping
  problem, run `swe-verify doctor`;
- the evidence is **stale** (`SV003`) — the code changed after the run, so run it again;
- an **assertion failed** (`SV020`).

Exit codes: `0` allow · `2` block · `3` usage/config · `4` harness failure (our bug,
not yours) · `5` bypassed and recorded.

The same gate runs in CI whether or not you run it locally. Running it here is
how you find out before review, not a way around it. Never narrow a plan's
scope or delete its assertions to turn a red gate green.
<!-- swe-verify:end -->
