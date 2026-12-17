# CI Failure to Sanitized GitHub Issue Triage Playbook (Boltex)

" into the Discussion editor.
    4. Drag and drop the 3 PNGs from assets/ into the matching image placeholders:
       - assets/01_architecture_pipeline.png
       - assets/02_before_after_sanitization.png
       - assets/03_sanitized_github_issue_and_qa.png
-->

# Discussion Title (Copy & Paste)

`December 2026 Playbook: CI Failure to Sanitized GitHub Issue Triage (On-Device Boltex Transform + Agent Gateway Guardrails)`

--- DISCUSSION BODY START ---

> **Boltex Builders Challenge (December 2026) Entry**
> **Category:** Best Team or Role Agent Playbook
> **Target Team / Role:** Software Engineers, SREs, DevOps, and Release Maintainers
> **Author:** `@mutizumi-netizen` (https://github.com/mutizumi-netizen)
> **Companion Tier-2 App:** `apps/ci-log-triage/` (`=ci-log-triage`, zero scripts, zero network, Apache-2.0)

## 1. The Problem Teams Hit Every Day

Which issue would you open when a failing CI log hides one real assertion error inside 800 lines of timestamps, retries, and leaked tokens?

When a CI workflow fails on `main` or a release branch, two costly things happen in rapid succession:

1. **Log fatigue:** A failing GitHub Actions, GitLab CI, or pytest/Vitest job emits 300 to 2,000 lines of timestamps, `INFO` chatter, and retried identical errors. Engineers spend 6 to 10 minutes scrolling just to extract the 3 lines that actually broke.
2. **Accidental secret and PII leakage:** Under deadline pressure, someone copies a raw build failure block straight into a cloud LLM or a GitHub Issue. Hidden inside that trace are `Bearer` headers, short-lived API keys, query-string credentials (`api_key=...`), developer emails, or private RFC 1918 / `.internal` hostnames.

This playbook replaces ad-hoc copy-pasting with a **repeatable, local-first 4-stage pipeline** powered by Boltex. Raw CI logs are filtered, deduplicated, and redacted **strictly on-device** before a single byte reaches an external agent or GitHub Issue tracker.

![Architecture and Trust Boundary: CI Failure to Sanitized GitHub Issue Triage Pipeline](./assets/01_architecture_pipeline.png)
*(Replace with uploaded `01_architecture_pipeline.png` in GitHub Discussions)*

---

## 2. Team Role Matrix and Trust Boundary

Every team member has a single clear responsibility, separated by a hard boundary between **Trust Zone A (On-Device Boltex Sandbox)** and **Trust Zone B (Governed Egress & Publish)**:

| Stage | Role | Boltex Primitive | Trust Zone | Data Allowed to Cross |
| :--- | :--- | :--- | :--- | :--- |
| **1. Scrub & Dedupe** | On-Call Engineer | `=ci-log-triage` (`runtime: transform`, Tier 2) | **Local Only** (0 network, 0 scripts) | Nothing leaves the device |
| **2. Format Issue** | On-Call Engineer | Built-in GitHub Actions URL Recognizer + optional `;ciissue` Snippet (Tier 1) | **Local Only** | Nothing leaves the device |
| **3. Root-Cause Summary** *(Optional)* | Triage Agent | Boltex `runtime: live` SSE chat via Agent Gateway (`pii_floor: strict`, `vault_item_hint`) | **Governed Egress** | Redacted failure trace only (max 40 lines) |
| **4. Review & File** | Release Maintainer | Human-in-the-Loop Checklist before clicking Submit | **External Tracker** | Verified, zero-secret GitHub Issue |

---

## 3. Five-Minute Team Setup (Copy-Paste Ready)

### Step A: Install the Companion Tier-2 App (`=ci-log-triage`)

Save the manifest below as `utilities/ci-log-triage.yaml` inside `apps/ci-log-triage/` (or drop it directly into your Boltex **User Apps** folder via **Settings -> Boltex Apps**, or pack it with `./bolt-apps pack apps/ci-log-triage`).

- **Declared Tier:** `2` (acts strictly inside Boltex)
- **Declared Permissions:** `reads_launcher_input`, `copies_to_clipboard` (no `runs_commands`, no `network`, no `files`, no `agent_tools`)

```yaml
schema_version: 1
runtime: transform
id: ci-log-triage
chip: ci-log-triage
title: CI Log Triage
icon: ShieldCheck
description: Keep CI failure lines, scrub tokens and emails on-device, and remove repeats
emits: Generic
placeholder_examples:
  - "paste a CI log after =ci-log-triage"

presentation:
  widget: detail

transform:
  pipe:
    - lines
    - trim
    - filter: { matches: "\\b(ERROR|FAIL|FAILED|FATAL|PANIC|CRITICAL|AssertionError|TypeError|Exception)\\b|::error" }
    - replace: { from: "^\\d{4}-\\d{2}-\\d{2}[T ]\\d{2}:\\d{2}:\\d{2}\\S*\\s+", to: "", flags: "gm" }
    - replace: { from: "^\\d{2}:\\d{2}:\\d{2}\\S*\\s+", to: "", flags: "gm" }
    - replace: { from: "\\bBearer\\s+[A-Za-z0-9._-]+", to: "Bearer [REDACTED_TOKEN]", flags: "gi" }
    - replace: { from: "\\b(?:gh[pousr]_[A-Za-z0-9]{16,}|github_pat_[A-Za-z0-9_]{16,}|AKIA[0-9A-Z]{16}|ASIA[0-9A-Z]{16}|xox[baprs]-[A-Za-z0-9-]{10,}|sk-[A-Za-z0-9_-]{16,})\\b", to: "[REDACTED_SECRET]", flags: "g" }
    - replace: { from: "\\b(?:token|api_key|apikey|secret|password|passwd)=[^\\s,;\"']+", to: "[REDACTED_CREDENTIAL]", flags: "gi" }
    - replace: { from: "\\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}\\b", to: "[REDACTED_EMAIL]", flags: "g" }
    - replace: { from: "https?://(?:10\\.|127\\.|172\\.(?:1[6-9]|2\\d|3[01])\\.|192\\.168\\.|169\\.254\\.|localhost|[A-Za-z0-9-]+\\.(?:internal|local|corp|lan|intranet))[^\\s\"'<>]*", to: "[REDACTED_INTERNAL_URL]", flags: "gi" }
    - lines
    - dedupe
    - head: 40

recognize:
  patterns:
    - regex: "github[.]com/([A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+)/actions/runs/(\\d+)"
  reps:
    - label: Issue ref
      template: "CI Run: https://github.com/{1}/actions/runs/{2}"
    - label: Markdown link
      template: "[Failed CI Run](https://github.com/{1}/actions/runs/{2})"
```

### Step B: Optional Tier-1 Snippet (`;ciissue`) for Structured GitHub Issues

Teams that want a consistent issue layout across every repository can add this standalone Tier-1 snippet in **Boltex Apps -> Snippets** (permissions: `reads_clipboard`, `copies_to_clipboard`). After `=ci-log-triage` copies the scrubbed failure trace to the clipboard, typing `;ciissue` drops the sanitized clipboard content straight into a ready-to-file Markdown issue:

```json
{
  "key": "ciissue",
  "label": "Sanitized CI Failure Issue",
  "content": "## CI Failure Triage ({select:Severity=P1-Blocker,P2-Regression,P3-Flaky})\n\n- **Repository:** {input:Repo=acme-org/web-app}\n- **Workflow:** {input:Workflow=ci.yml}\n- **CI Run Link:** {input:RunLink=https://github.com/acme-org/web-app/actions/runs/9876543210}\n\n### Sanitized Failure Trace (`=ci-log-triage`)\n\n```text\n{clipboard}\n```\n\n### Human Sign-Off Checklist\n- [ ] Raw log scrubbed locally via `=ci-log-triage` (0 outbound calls)\n- [ ] Confirmed zero residual tokens, emails, or internal hostnames\n- [ ] Assigned owner and reproduction scope\n"
}
```

### Step C: Optional Governed Triage Agent (`runtime: live` + `pii_floor: strict`)

For teams that want an AI agent to propose a 3-sentence root-cause hypothesis and likely owning module from the **already-scrubbed** output, configure a zero-script declarative `runtime: live` chat endpoint routed through Boltex's Agent Gateway:

- Store the model provider key in **Boltex Vault** and reference it only via `vault_item_hint` (never static `Authorization`, `Cookie`, or `Host` headers).
- Set `pii_floor: strict` as a second defense-in-depth masking layer.
- Pin `allowed_hosts` to the exact HTTPS inference host.
- Use this system prompt for the triage agent role:

```text
You are a CI Failure Triage Assistant operating on pre-sanitized build error lines.
Rules:
1. Never ask the user to paste raw secrets, tokens, cookies, or unredacted environment dumps.
2. Output exactly four short sections:
   - Probable Root Cause (2 sentences max)
   - First File or Subsystem to Check
   - Suggested Severity (P1-Blocker, P2-Regression, or P3-Flaky)
   - Missing Context Needed to Reproduce (bullet list, max 3 items)
3. If any unredacted credential or personal email still appears in input, halt immediately and instruct the engineer to scrub it before continuing.
```

---

## 4. Live Walkthrough (Synthetic End-to-End Example)

### 60-Second Keystroke Runbook

1. Copy the failing job output from GitHub Actions (including noisy `INFO` / `DEBUG` steps and retry loops).
2. Open Boltex Launcher, type `=ci-log-triage`, paste the raw log, and press `Enter` to copy the sanitized trace.
3. Copy the failed GitHub Actions run URL (`https://github.com/acme-org/web-app/actions/runs/9876543210`); the built-in recognizer offers **Issue ref** and **Markdown link** immediately.
4. Type `;ciissue` (or paste into your team issue template) to assemble the structured Markdown issue.
5. *(Optional)* Send the 3-line scrubbed trace to your Agent Gateway triage chat for a fast root-cause summary.
6. Run the 3-checkbox **Human Sign-Off Gate**, then submit the GitHub Issue.

![Before vs After Sanitization using =ci-log-triage](./assets/02_before_after_sanitization.png)
*(Replace with uploaded `02_before_after_sanitization.png` in GitHub Discussions)*

### Exact Before / After Proof (100% Synthetic Data)

**Before (raw pasted CI log):**

```text
2026-12-17T09:10:01Z INFO checkout complete
2026-12-17T09:10:02Z ERROR request failed with Bearer tok-demo-9876543210 for alice@example.com
2026-12-17T09:10:03Z WARN retrying step 2
2026-12-17T09:10:04Z ERROR request failed with Bearer tok-demo-9876543210 for alice@example.com
2026-12-17T09:10:05Z FATAL auth key sk-demo-0123456789abcdefghij rejected with api_key=demo_99887766
  09:11:01 INFO running unit suite
  ::error file=src/queue.ts,line=42::AssertionError expected 200 got 503
```

**After (`=ci-log-triage` on-device transform output):**

```text
ERROR request failed with Bearer [REDACTED_TOKEN] for [REDACTED_EMAIL]
FATAL auth key [REDACTED_SECRET] rejected with [REDACTED_CREDENTIAL]
::error file=src/queue.ts,line=42::AssertionError expected 200 got 503
```

---

## 5. Security, Privacy, and Failure-Mode Guardrails

| Threat Vector | How This Playbook Mitigates It | Layer |
| :--- | :--- | :--- |
| **Bearer / GitHub / AWS / Slack / API keys in logs** | Scrubbed deterministically via on-device `replace` rules before clipboard copy | Stage 1 (`=ci-log-triage`) |
| **Developer emails or private `.internal` / RFC 1918 URLs** | Replaced with `[REDACTED_EMAIL]` and `[REDACTED_INTERNAL_URL]` locally | Stage 1 (`=ci-log-triage`) |
| **Malicious or buggy script execution** | Companion app is pure Tier-2 `runtime: transform` with zero `scripts/`, zero `bridge`, zero `http_local`, zero network | Boltex Manifest Boundary |
| **Novel org-specific token prefix** | Second-layer Agent Gateway `pii_floor: strict` + mandatory Human Sign-Off checklist + 30-second custom `replace` step addition | Stage 3 + Stage 4 |
| **Accidental leakage inside community app repo** | Checked offline with `bolt-apps lint` built-in scanner (`sensitive_secret`, `sensitive_email`, `sensitive_internal_url`) | Toolkit Verification |

### Extending for Organization-Specific Patterns (30 Seconds)

If your company uses a custom internal token prefix (for example `acme_tok_...`), add one single `replace` step to `transform.pipe` in `utilities/ci-log-triage.yaml`:

```yaml
    - replace: { from: "\\bacme_tok_[A-Za-z0-9_-]{12,}\\b", to: "[REDACTED_ACME_TOKEN]", flags: "g" }
```

Then re-run `node toolkit/bin/bolt-apps.mjs lint apps/ci-log-triage --json` and `verify` to confirm zero warnings.

---

## 6. Offline Verification Receipt and Reproducibility

The companion app `apps/ci-log-triage/` was verified offline against the official `SparcleHQ/bolt-apps` toolkit with **0 errors, 0 warnings, and exit code 0**:

```text
node toolkit/bin/bolt-apps.mjs lint apps/ci-log-triage --json
-> ok: true, findings: [] (exit 0)

node toolkit/bin/bolt-apps.mjs verify apps/ci-log-triage --json
-> ok: true, kind: "app", findings: [], tier: 2, permissions: ["copies_to_clipboard", "reads_launcher_input"] (exit 0)

node --test toolkit/test/sensitive.test.mjs toolkit/test/verify.test.mjs toolkit/test/toolkit.test.mjs toolkit/test/schema-agree.test.mjs toolkit/test/schema-honesty.test.mjs toolkit/test/bolt-rules.test.mjs toolkit/test/yaml-subset.test.mjs toolkit/test/tier3-gallery.test.mjs toolkit/test/docs-drift.test.mjs toolkit/test/docs-gate.test.mjs toolkit/test/windows-launcher.test.mjs toolkit/test/windows-support.test.mjs toolkit/test/dup-guard.test.mjs
-> 223 passed, 0 failed, 1 POSIX-only skipped on Windows (exit 0)
```

![Final Sanitized GitHub Issue and Boltex Toolkit Verification Receipt](./assets/03_sanitized_github_issue_and_qa.png)
*(Replace with uploaded `03_sanitized_github_issue_and_qa.png` in GitHub Discussions)*

### Verification Scope (Transparent Disclosure)

- **Verified offline (exit 0):** `bolt-apps lint apps/ci-log-triage --json`, `bolt-apps verify apps/ci-log-triage --json`, the 13-file core gallery/schema/security/Windows toolkit suite (`223 passed, 0 failed`), and a Node reference replay of all 4 synthetic transform and recognizer fixtures in `bolt-app.json`.
- **Not yet run locally:** Live Boltex desktop launcher UI execution (the attached figures illustrate the Node reference replay output and offline toolkit receipts).

### What Teams Can Adopt Today

1. Copy `apps/ci-log-triage/` into your Boltex User Apps folder (or install once merged to the gallery) to start scrubbing CI logs locally in under 2 minutes.
2. Add the optional `;ciissue` snippet for consistent cross-repo issue triage.
3. Pair with Boltex Agent Gateway (`pii_floor: strict` + Vault grant) only when you want automated root-cause summaries on top of already-redacted error traces.

Which two CI failure signatures most often get confused in your queue? Suggestions for additional CI log formats (Bazel, Terraform, Cargo, Go test) are very welcome in the replies below.
