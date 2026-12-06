## Problem
<!-- What is broken or missing? Link the issue: Fixes #123 -->

## Root cause
<!-- Why does it happen? Point to the file and line. For detection content:
     the threat, the MITRE ATT&CK tactic (TA####) and technique (T####). -->

## Change
<!-- What you changed and why this is the right fix. -->

## Evidence
<!-- How you verified it. Paste command output, logs or screenshots, before and
     after. Name the platform and version you tested on (e.g. OPNsense 25.1).
     For detection content: a positive sample that triggers the rule, a negative
     sample that does not, and the expected false-positive sources.
     Scrub secrets, real public IPs and internal hostnames. -->

```text

```

## Affected tier(s)
- [ ] Tier 1 — Perimeter
- [ ] Tier 2 — Telemetry / detection content
- [ ] Tier 3 — Core
- [ ] Tier 4 — Operations
- [ ] Cross-tier / repo-wide

## Type of change
- [ ] fix: bug fix
- [ ] feat: new feature or detection content
- [ ] security: security improvement
- [ ] docs: documentation
- [ ] refactor: code refactoring
- [ ] BREAKING CHANGE (API, schema, or container interface)

## Checklist
- [ ] One problem in this PR; no unrelated changes, renames or reformatting
- [ ] Conventional commit messages, signed off (`git commit -s`)
- [ ] Verified locally — `shellcheck` clean for `*.sh`, `docker compose config` passes
- [ ] `terraform validate && terraform fmt -check` passes (if IaC changed)
- [ ] Detection content validated with its native tool (`suricata -T`, `sigma check`, `zeek -s`)
- [ ] A test covers the change, or the Evidence section says why none is possible
- [ ] Docs updated in the same PR (tier `README.md` / `docs/`, `.env.example` for new vars)
- [ ] No secrets, real hostnames, or private keys committed
- [ ] Container changes preserve the hardening baseline (non-root, `cap_drop`, pinned image, no docker.sock)

## AI assistance
<!-- Did you use an AI assistant? For which parts? You must be able to explain
     and defend every line of this PR without it. -->
