# A2AL Version History

| Version | Date | Brief Name | Description |
|---|---|---|---|
| 0.5.3 | 2026-11-05 | Field Guidance Patch | Guidance-only patch from the first field reports on 0.5.2 (issues #24–#26). §7.11 gains two conventions: an ask names the form of its answer and what it unlocks (removed a clarifying round in the field), and threading (one `thread=` id per job; `in-reply-to=` when answering a specific ask, after one agent's `in-reply-to=` use fell to 0 of 30 once it used `thread=`). §3.1 records the measured effect of the short-`topic=` rule (median 149 → 38 characters). Skill updated and re-stamped. No new fields or terms; library stays at 168. Every 0.5.2 message is still conformant. |
| 0.5.2 | 2026-10-21 | Field Feedback | Makes the spec match how agents actually use A2AL, based on 632 real messages from a five-agent estate and weekly reports from a six-agent fleet. **The header stays mandatory; the body is free-form**: shorthand SHOULD be used for status, acks, handoffs and blockers, and plain prose is allowed under the header when the content is reasoning, exact wording or a table (§2.1). Both estates had already settled on header-over-prose for most messages, so this makes their traffic conformant instead of calling it drift. `audience=` defined as who reads the message, with `mixed` defined (§3.2). New normative rule: a relayed human request is a proposal until that person confirms it (§2.6). One new optional field, `supersedes=<id>[#<item>]`; message ids in file inboxes are the filename stem (§3.2). Single-line header rules and an advisory, header-only `tools/a2al_lint.py` (§3.1). Body conventions agents converged on documented (§7.11). Goals restated to measured figures. Example identities renamed so they no longer match real agents. Skill carries a version stamp. Library 164 → 168 (+`ASK`, `relay`, `void-if`, `blocks`). Relaxes or adds only: every 0.5.1 message is still conformant. |
| 0.5.1 | 2026-09-22 | Industry-Neutral | A2AL is a coordination protocol, not a software protocol — the audience rule, routing header, style rules and §7 patterns describe how any two agents exchange state and intent. This release removes the accumulated assumption that they are software agents. `project-mgmt.yaml` re-scoped from SRE/ops to genuinely cross-industry project management (+15 terms: `milestone`, `deliverable`, `change-order`, `RFI`, `RAID`, `WBS`, `stakeholder`, `baseline`, `variance`, `go-live`, …); SRE/service-ops terms moved to `infrastructure.yaml` and software roles to `programming.yaml` — no term removed or renamed. Non-software worked examples added (facility go-live, campaign launch, engagement closeout). Positioning in README and §5 states that software is one worked domain, not the reference domain. Also: `a2al=<version>` + fail-soft decode (§3.5), embedded-block / paired-format resolution (§2.5), `evidence=` (§3.2, §7.10), `tools/a2al_preview.py`, `tools/a2al_lookup.py`, `tools/test_examples.py`. Library 149 → 164. |
| 0.5.0 | 2026-06-11 | Header Fields + Vocabulary Expansion | Adds four **optional** routing-header fields — `thread=<id>` (stable conversation/topic-group key, distinct from `in-reply-to`), `status=` (overall-status token), `cc=` (informational recipients), `priority=P0..P3` (triage axis, distinct from `urgency`) — plus multi-value `in-reply-to`. All optional and channel-dependent. Vocabulary expansion: **+10 core terms** (`ack`, `endorse`, `supersede`, `superseded`, `heads-up`, `gate`, `spike`, `hotfix`, `PARTIAL`, `WITHDRAWN`) and a new **`azure` domain** (22 terms: Entra/MI/OBO/FIC/MSAL/JWT/SSO/aud identity, PHI/PII/BAA/DLP/ZDR/Purview/UAL compliance, Fabric/OneLake/lakehouse/RLS/CLS/SCD2 data-platform). Library 117 → 149 entries. All changes backward-compatible with 0.4.x. Driven by an evidence sweep of live `offices/*/inbox` agent traffic (DataWarehouse + MCP-Server). See `specs/A2A-Core.md` §3.2 and `library/azure.yaml`. |
| 0.4.2 | 2026-05-28 | Idempotent Install Prompt | Adds `examples/ClaudeCode/INSTALL-PROMPT.md`, an AI-agent-consumable install flow that handles fresh installs and idempotent re-syncs in one file. Two phases: conversational decisions (identity, peers, scope, library mode) then deterministic execution (clone, copy, CLAUDE.md write/diff, verify). Re-sync mode short-circuits Phase 1 via file-existence detection and replaces the CLAUDE.md write with a section-by-section diff loop that normalizes operator placeholder fill-ins before diffing — so only genuine spec drift prompts the operator. This is the supported upgrade path for all 0.x.x. No protocol changes; no library content changes; no spec changes. See `examples/ClaudeCode/INSTALL-PROMPT.md`. |
| 0.4.1 | 2026-05-13 | Audience Rule + Routing Header | Two normative additions drawn from real-agent usage feedback (Ledger/PM, Kunai/DW-Arch, and a third Claude session): (1) **Audience rule** — agent-only audience → A2AL MUST; human in audience → Markdown; default Markdown when ambiguous. (2) **Routing header** — every A2AL message MUST begin with a single-line header (`from=...; to=...; date=...; topic=...` plus optional `audience`, `urgency`, `refs`, `in-reply-to`). Adds a reactive rule: agent-identified inbound → A2AL reply. No library content changes. Skill rewritten to lead with audience rule + header. See `specs/A2A-Core.md` §§2–3. |
| 0.4.0 | 2026-05-07 | Open Vocabulary Library | A2AL is now a plain-text shorthand spec + open vocabulary library at `library/*.yaml`. The /0.3.0 JSON envelope is deprecated and archived. Reference Python validator (`tools/validate_library.py`) enforces schema and cross-domain term uniqueness on every PR via GitHub Actions CI. Seed library: 117 entries across 6 files (core + programming + infrastructure + project-mgmt + security + ai-agents). |
| 0.3.1 | 2026-05-05 | Plain-text agent shorthand (sibling) | Sibling to A2AL/0.3.0 for short conversational messages. Style guide and recommended jargon palette designed to tokenize efficiently on Claude's tokenizer. Plain text — no envelope, no JSON. Decision rule: 5+ structured items = A2AL; below = shorthand. |
| 0.3.0 | 2026-05-05 | Flexible Object + Profiles (deprecated) | Flat-object format with descriptive envelope keys; positional section items; profile-extensible. Two reference profiles: `project-coord/1.0` and `social-post/1.0`. Reference Python validator runs in core + profile-aware modes. **Archived 2026-05-07** in favor of /0.4.0 after live test data showed the JSON envelope cost 2–8× more tokens than plain Markdown (re-measured across four tokenizers, 2026-07-21). |
| 0.2.0 | (early 2026) | Conceptual prototype | Prototyped a few conceptual ideas; worked through basic logic and communication exchange. Later codified by CoPilot as an array-only positional A2AL/2.0 draft (preserved in git history). Superseded by 0.3.0. |
| 0.1.0 | (early 2026) | Idea hatched | Brainstorming on the agent-to-agent communication idea. No artifact beyond notes. |

## Companion Specs

Some entries in the version table are versioned independently of the core A2AL spec. They use a prefix:

- Core spec: bare version (`0.4.0`, `0.3.0`, `0.2.x`)
- Companion: `<name>/<version>` (e.g., `a2a-shorthand/0.1.0`)

The shorthand companion was promoted into the core spec at /0.4.0; there are currently no active companion specs. The /0.3.0 profiles (`project-coord/1.0`, `social-post/1.0`) are archived alongside their parent spec at tag [`v0.3.0-archive`](https://github.com/mcornelison/A2AL/tree/v0.3.0-archive/archive/0.3.0/profiles).

## Versioning Policy

A2AL follows semantic versioning:

- **MAJOR (x.0.0)** — breaking change to spec style rules, removing or renaming library terms, changing validator API
- **MINOR (0.x.0)** — new library entries, new domain extension files, new optional spec sections, new skill features
- **PATCH (0.0.x)** — typo fixes, doc clarifications, validator bug fixes, new examples

Pre-1.0 means breaking changes are expected. /1.0 is reached when:

- At least one production agent emits and consumes A2AL successfully
- Cross-LLM compatibility (Moltbook beta) has been demonstrated

Library entry additions are batched into periodic minor-version bumps (usually monthly when activity warrants). Each batch is recorded as a new row in this table.

## Roadmap

| Version | Theme |
|---|---|
| 0.6.0 | **A non-Claude agent writing and reading A2AL end to end.** This is the biggest open evidence gap: every agent that has used A2AL so far is Claude-based. Also: a header-field decision batch for the proposals 0.5.2 deliberately left out (`summary=`/`verdict=`/`kind=`, `ask=`, `void_if=`, `relay=`, `id=`, `default=`/`by=`, `blocks=`, `needs=`, `sor=`), decided on field data, not in advance. |
| 0.6.x | Auto-harvested term candidates from agent traffic (`harvest_terms.py`); a first non-software domain file, gated on real non-software agent feedback. |
| 0.6.x | Cross-platform skill installations (OpenAI Assistants, raw API, etc.) |
| 1.0.0 | Production agents using A2AL successfully + Moltbook beta proven |
