# swe-verify (generated)

Advisory fast feedback; CI runs the same binary and is what blocks a merge.

After changing code, run:

    swe-verify verify --plan <plan-id> --json

Read the JSON verdict and act on each finding's `remedy`. Do not narrow a
plan's scope or remove assertions to turn a red gate green.
