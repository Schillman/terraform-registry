# Phase 4: Quality Gates - Context

**Gathered:** 2026-03-05
**Status:** Ready for planning

<domain>
## Phase Boundary

Add dedicated TFLint and Trivy IaC scanning to CI. TFLint replaces super-linter's bundled
version with a fully-configured standalone step. Trivy scans for CRITICAL/HIGH IaC
misconfigurations, blocks on un-suppressed findings, uploads SARIF to the GitHub Security
tab, and posts a PR comment. Both tools run only on changed modules. New module scaffolding,
pre-commit hooks, and provider-specific rulesets for future modules are out of scope.

</domain>

<decisions>
## Implementation Decisions

### TFLint workflow structure
- Separate `tflint.yaml` workflow file (not added to lint.yaml)
- Triggers: `pull_request: branches: main` and `push: branches: main`
- Disable `VALIDATE_TERRAFORM_TFLINT: true` in super-linter (lint.yaml) to avoid double-running

### TFLint plugin configuration (.tflint.hcl)
- Plugins: `tflint-ruleset-terraform` + `tflint-ruleset-azurerm`
- `tflint-ruleset-terraform`: covers Terraform best practices (naming, deprecated syntax, required_providers)
- `tflint-ruleset-azurerm`: added now so it's ready when Azure modules land in v2
- No AWS ruleset — no AWS modules planned

### TFLint scan scope
- Scan changed modules only (not all modules on every run)
- Detection: diff against PR base branch (`github.event.pull_request.base.sha`) on PRs; HEAD~1 fallback on push to main
- Skip gracefully (exit 0) if no `.tf` files changed — does not block docs-only or chore: PRs

### Trivy workflow structure
- Separate `trivy.yaml` workflow file
- Triggers: `pull_request: branches: main` only (not push to main — scanning is a pre-merge gate)
- Scan changed modules only — same detection logic as TFLint (consistent behavior)
- Skip gracefully (exit 0) if no changed modules

### Trivy severity and blocking behavior
- Severity filter: `CRITICAL,HIGH` (locked per QUAL-03)
- Blocks PR on un-suppressed CRITICAL/HIGH findings only
- Findings documented in `.trivyignore` do NOT block the PR
- SARIF output uploaded to GitHub Security tab (QUAL-05)

### Trivy PR comment
- Tool: `aquasecurity/trivy-action` built-in comment support (not custom gh CLI script)
- Clean scan: minimal pass confirmation — "✅ Trivy: No CRITICAL/HIGH IaC findings."
- Findings present: structured table showing AVD ID, severity, affected resource, description

### .trivyignore policy
- Location: repo root (single file, globally applied)
- Suppressions are permanent — no expiry dates
- Each suppression entry includes a comment explaining why it's a justified homelab config
- Pre-suppressed at phase creation:
  - `network_mode: host` — intentional homelab pattern; host networking is a supported module capability
  - `privileged: true` — intentional homelab pattern; privileged mode is a supported module capability

### Claude's Discretion
- Exact AVD IDs to suppress in `.trivyignore` (scan the module first and record actual IDs)
- How changed-module detection is implemented in shell (grep, git diff output parsing)
- `tflint-ruleset-azurerm` version pinning strategy in `.tflint.hcl`
- Whether `trivy.yaml` uses `aquasecurity/trivy-action` directly or calls the Trivy CLI

</decisions>

<specifics>
## Specific Ideas

- TFLint and Trivy should behave consistently: same changed-module detection logic, same graceful skip behavior, separate workflow files following the pattern set by `tfbreak.yaml`
- The `.trivyignore` suppressions document WHY — not just what — so future maintainers understand the homelab intent

</specifics>

<code_context>
## Existing Code Insights

### Reusable Assets
- `.github/workflows/lint.yaml`: Reference pattern for workflow triggers, checkout, setup-terraform. Contains `VALIDATE_TERRAFORM_TFLINT: true` in super-linter env — this must be disabled.
- `.github/workflows/tfbreak.yaml`: Pattern for a separate, focused workflow with path-filtered triggers — follow this structure for tflint.yaml and trivy.yaml.
- `actions/checkout@v4` and `hashicorp/setup-terraform@v3` are standard across all existing workflows.

### Established Patterns
- Separate workflow files per concern: lint.yaml, release.yaml, pr-title.yaml, tags.yaml, tfbreak.yaml, auto-merge.yaml — tflint.yaml and trivy.yaml continue this pattern
- All workflows use `pull_request: branches: main` + optionally `push: branches: main`
- No existing `.tflint.hcl` or `.trivyignore` — both are net-new

### Integration Points
- `lint.yaml`: Remove `VALIDATE_TERRAFORM_TFLINT: true` from super-linter env block
- `.github/workflows/tflint.yaml`: New file, added as required status check in branch protection
- `.github/workflows/trivy.yaml`: New file, added as required status check in branch protection; SARIF output requires `security-events: write` permission
- `modules/docker/container/`: The existing module with `network_mode: host` and `privileged: true` variables — source of initial `.trivyignore` entries

</code_context>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope.

</deferred>

---

*Phase: 04-quality-gates*
*Context gathered: 2026-03-05*
