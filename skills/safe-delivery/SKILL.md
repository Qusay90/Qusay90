---
name: safe-delivery
description: Plan and verify small software changes across web, mobile and backend. Use for scoped implementation, regression checks and release readiness reviews.
---

# Safe delivery

1. Read repository instructions. Capture branch, HEAD, upstream divergence and working tree status. Preserve existing edits and untracked files. Never assume a default branch. Verify architecture hints against actual callers and tests.
2. State one user-visible outcome, affected interfaces, exclusions, acceptance tests and rollback plan. For review-only requests, stop at findings and a plan. Otherwise work within the authorized scope.
3. Use isolated local fixtures, synthetic users and mock payment providers. Avoid production, real transactions, outbound notifications and secrets. If isolation is uncertain, skip the unsafe step, report the blocker and continue independent checks.
4. Trace the smallest change through the affected client, API and storage layers. Check older clients and authorization boundaries. Avoid unrelated cleanup. For schema changes check migration order and recovery against disposable data.
5. Run focused tests first, then relevant regressions and builds. Cover success, denial, retry and empty or failed responses where applicable. For UI changes check narrow and wide screens. Distinguish executed, failed, blocked and skipped checks. Never infer a mobile pass from web results.
6. Review the final diff for unrelated files and sensitive data. Report commands, evidence, residual risks and rollback steps. Keep commit, push and deployment within separately authorized boundaries. Never stage unrelated files.

Example: For a repeated checkout click, use a fake provider and verify one order and one simulated charge. If the mobile emulator is unavailable, report mobile as unverified.
