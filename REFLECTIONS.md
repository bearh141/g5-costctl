# REFLECTIONS

## Multi-account

To run `costctl` against 100 AWS accounts, I would avoid long-lived access keys and use a dedicated read/write role in each account. The CLI should accept an organization account list or profile list, assume each role, run the same command per account and region, then aggregate the result into a CSV/JSON report with account id, account name, region, resource id, tags, and action status.

## `clean --apply` Blast Radius

If `clean --tag Environment=dev --apply` were accidentally run in a shared account, I would want multiple safety controls in place: dry-run by default, a summary of exact resources before deletion, account/region display, a required confirmation phrase, and an allowlist tag such as `purpose=practice` or `ManagedBy=costctl`. IAM should also limit destructive actions to sandbox resources so a broad tag does not become a broad outage.

## W7 Carry-over

I would keep `list`, `cost`, and `tag` for W7 because they are useful in a production-style multi-account workflow and are relatively safe when permissions are scoped correctly. I would keep `terminate` and `clean` behind stronger guardrails only, because the value is high but the blast radius is also high.
