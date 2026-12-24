---
status: Complete
---

# Keep the weekly broken-links title in sync

[Issue #61](https://github.com/denhamparry/template/issues/61) was open on
2026-12-24 at 12:31 UTC. Comment 8032967571 records worker assignment only.

A title edit can silently bypass the exact match introduced in #60 for #57.
First reproduce this with a renamed title in a temporary extracted step.
Then share one step environment variable across search, filtering and creation
in `.github/workflows/links.yml`. Only that workflow and this plan should change.
A search for `issue list` and `select(.title` found no other workflow consumers.

## Issue traceability

Codex can verify all requirements before merge with local fixtures and tools.
No service or generated files are needed for the hooks.

| Requirement | Evidence | Result |
| --- | --- | --- |
| One title shared by all three uses | Literal count and renamed fixture | Passed |
| Comment on exact match, otherwise create once with documentation label | Extracted Bash step with stub gh | Passed |
| Exact number, near miss and empty list | Actual filter with jq | Passed |
| Workflow syntax | actionlint and ShellCheck | Passed |

The renamed fixture reproduced duplicate creation on main. Both titles now
pass, and lookup failure exits with code 17 before any write. A read-only
query using GitHub CLI 2.106.0 with the same filter returned issue 61 when
given its title. The existing Ubuntu job assumes Bash and GitHub CLI.
Hosted execution remains inferred and needs no dispatch for this issue.
Job permissions are unchanged.
