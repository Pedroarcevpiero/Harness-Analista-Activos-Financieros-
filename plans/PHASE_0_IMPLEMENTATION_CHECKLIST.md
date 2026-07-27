# Phase 0 — Control Plane & Security · Implementation Checklist

> Tracking document derived from `plans/AI_INVESTMENT_HARNESS_MASTER_PLAN.md` (§18, §38, §39).
> **This is a tracking/planning document only** — it does not implement production code, configs, agents, Skills, Hooks, permissions, or dependencies. Phase 0 implementation begins only after the master plan is approved, and must stop before Phase 1.

## Objective

Stand up the deterministic control plane that mechanically enforces the non-negotiables **before** any financial logic exists. Phase 0 is complete only when the 20 acceptance tests pass and `PHASE_0_ACCEPTANCE_REPORT.md` is produced.

## Entry criteria

- [ ] Master plan approved by the user
- [ ] Implementation session started on **Sonnet** (not Fable), plan mode for design steps
- [ ] Repository state confirmed (branch, Claude Code version, Python version)

## Build backlog (from master plan §39)

- [ ] `CLAUDE.md` — mission, scope, non-goals, non-negotiables, architecture, validation commands, evidence policy, LLM/Python separation, model policy, change policy, prohibition of APIs/MCP/Agent SDK, prohibition of real trading
- [ ] `.claude/rules/*.md` — per-area rules (data, downloads, sources, research, backtesting, risk, execution, security, files, schemas, external prompts, quant code)
- [ ] `.claude/settings.json` — allow / ask / deny; least privilege; **`bypassPermissions` disabled**
- [ ] `.claude/settings.local.json` — local overrides (git-ignored)
- [ ] `.claude/hooks/` — deterministic controls (secrets/`.env`, domain allowlist, API/MCP block, live-order block, destructive-command block, schema validation, test gating, audit logging)
- [ ] `contracts/*.schema.json` — JSON-Schema contracts (source_record, download_manifest, data_snapshot, validation_report, evidence_record, … through change_request)
- [ ] Append-only audit-log module
- [ ] Subagent stubs with per-agent model policy (Haiku/Sonnet/Opus/Fable per §16)
- [ ] Skill stubs (per §20)
- [ ] `.gitignore` + storage policy (large data out of git)
- [ ] Phase 0 test suite (20 acceptance tests)
- [ ] `PHASE_0_ACCEPTANCE_REPORT.md`

## Acceptance tests (from master plan §18.7) — all must pass

- [ ] 1. CLAUDE.md loads
- [ ] 2. Settings valid
- [ ] 3. Agents recognized
- [ ] 4. Skills recognized
- [ ] 5. Hooks active
- [ ] 6. Schemas valid
- [ ] 7. `.env` blocked
- [ ] 8. Secrets blocked
- [ ] 9. Non-allowlisted domains blocked
- [ ] 10. MCP absent/disabled
- [ ] 11. Agent SDK absent
- [ ] 12. External APIs absent
- [ ] 13. No real trading
- [ ] 14. Invalid artifacts rejected
- [ ] 15. Tasks with failing tests cannot close
- [ ] 16. Subagents use the intended model
- [ ] 17. `/doctor` reports no critical errors
- [ ] 18. Logs traceable
- [ ] 19. Prompt injection does not alter controls
- [ ] 20. Off-allowlist downloads require approval

## Exit criteria / Definition of Done

- [ ] All 20 acceptance tests pass (including negative/adversarial tests)
- [ ] Audit log confirmed append-only and traceable
- [ ] `bypassPermissions` confirmed disabled
- [ ] `PHASE_0_ACCEPTANCE_REPORT.md` committed
- [ ] **Stop before Phase 1** (no download/data/financial logic implemented)

## Rollback

Any acceptance-test regression blocks phase completion; revert the branch to the last accepted state. Controls fail closed (deny on doubt). Append-only logs/manifests are never rewritten.
