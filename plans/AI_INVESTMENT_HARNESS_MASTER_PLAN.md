# Master Plan — AI Investment Decision Loop Harness

> **Status:** PLAN ONLY. No production code, config, agents, Skills, Hooks, permissions, or dependencies are created by this document. Deliverable is the plan itself. Implementation begins only after approval, and only Phase 0.
> **Planning model:** Fable-class (this session, `claude-opus-4-8` selected by the user for authoring). **Operating model recommended for implementation:** Sonnet-tier (see §16).
> **Repo state at planning time:** empty (no commits) on branch `claude/plan-mode-file-read-txc65q`. Claude Code **v2.1.220**, Python **3.11.15**, ~30 GB free disk.

---

## Context

The user wants a **file-based, local-only AI investment committee** run entirely from Claude Code — no external APIs, no MCP, no Agent SDK, no live trading. It detects opportunities, researches US stocks/ETFs, gathers verifiable evidence, builds bull/bear theses, formalizes strategies, runs **deterministic** backtests, analyzes risk, produces recommendations, and — only after human approval — supports **manual IBKR paper trading**. The human always decides. The problem this solves: turning ad-hoc, unauditable, LLM-narrated investing into a reproducible, evidence-gated, cost-controlled pipeline where **no number is ever invented by an LLM** and every decision is reconstructable from pinned data snapshots + code commit + config.

This plan is designed so a fresh session can implement **Phase 0 (Control Plane & Security)** without redesigning the system.

---

## 1. Executive Summary

A **13-phase incremental build** of a local harness. The spine is a **control plane** (CLAUDE.md, rules, permissions, deterministic Hooks, JSON-Schema contracts, append-only audit log) that mechanically enforces the non-negotiables **before** any financial logic exists. Data comes only from **public file downloads** (Stooq prices, SEC EDGAR bulk fundamentals, FRED macro CSVs) through a **local Download Manager** with domain allowlist, checksums, atomic writes, quarantine, and append-only provenance manifests. All math is **Python** (pandas/NumPy/DuckDB); the LLM only interprets. Point-in-time correctness (SEC `filed date`, macro vintages, no close-before-close leakage) is a first-class requirement. A **minimal subagent catalog** with strict role separation (researcher ≠ strategist ≠ quant ≠ auditor ≠ risk ≠ decider) drives five bounded loops (Data Refresh, Candidate Eval, Monitoring, Learning, Governance). **Model routing** puts Haiku on mechanical work, Sonnet on the operating path, Opus on audits, Fable on architecture only. Every phase has entry/exit/acceptance/rollback gates; Phase N cannot start until N−1 is accepted.

**Recommendation:** APPROVE for Phase 0 implementation, with the data-license and point-in-time limitations documented in §31 accepted as known constraints of free sources.

---

## 2. Scope and Non-Goals

**In scope (MVP):** US stocks + liquid ETFs; long-only; cash only (no margin/leverage/shorts/options/derivatives/intraday); daily EOD data; 5–20 yr horizon; fundamental + buy-the-dip; mandatory human approval; simulated execution only; manual IBKR paper trading (file-based).

**Out of scope (MVP):** options/spreads/put-selling (future independent modules); real trading; autonomous operation; HFT; continuous parameter optimization; SaaS/web app/distributed architecture; external APIs/MCP/Agent SDK/IBKR API; any API-keyed data provider.

**Non-goals (never):** predicting markets with certainty; promising returns; replacing the user; generating figures without data; changing a strategy after a single trade.

---

## 3. Verified Claude Code Capabilities (as of 2026-07-26, v2.1.220)

| Capability | Status | Notes / min version | Use in plan |
|---|---|---|---|
| Plan Mode | stable | — | Arch/strategy/risk/data/security changes |
| Subagents (`.claude/agents/*.md`) | stable | per-agent model, tools, permissionMode | **Default** orchestration unit |
| Skills (`.claude/skills/*/SKILL.md`, `allowed-tools`) | stable | — | Repeatable procedures |
| Hooks (settings.json) | stable | events below | **Deterministic controls** |
| Permissions (allow/ask/deny, deny→ask→allow→default) | stable | shared/local/user tiers | Least privilege |
| `settings.json` / `settings.local.json` / `~/.claude/settings.json` | stable | — | Config split |
| Memory `CLAUDE.md`, rules `.claude/rules/*.md` | stable | `InstructionsLoaded` event | Control plane |
| Prompt caching | stable | — | Cost control |
| Worktrees (`WorktreeCreate/Remove`) | stable | — | Parallel **software** impl only |
| `/goal` | stable | auditable goals | Impl goals |
| `/loop` | stable | schedule/until-condition, **session-scoped** | Temporary polling only — **never** the system engine |
| Dynamic Workflows (`/docs/en/workflows`, JS orchestration) | GA (2026) | fan-out/in, background | Evaluate for batch screening (Phase 5+), not Phase 0 |
| Agent Teams (live-negotiating peers, `TeammateIdle`) | GA (2026) | costly | **Disabled by default**; only if direct negotiation adds value |
| Scheduled/cron tasks | not adopted for MVP | — | Manual runs only |

**Hook events available (official):** `SessionStart`, `Setup`, `SessionEnd`, `UserPromptSubmit`, `UserPromptExpansion`, `Stop`, `StopFailure`, `PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `PostToolBatch`, `PermissionRequest`, `PermissionDenied`, `SubagentStart`, `SubagentStop`, `TaskCreated`, `TaskCompleted`, `TeammateIdle`, `FileChanged`, `ConfigChange`, `CwdChanged`, `InstructionsLoaded`, `PreCompact`, `PostCompact`, `WorktreeCreate`, `WorktreeRemove`, `Elicitation`, `ElicitationResult`, `Notification`, `MessageDisplay`.
**Blocking mechanism:** `PreToolUse` returns JSON `hookSpecificOutput.permissionDecision: "deny"|"ask"|"allow"|"defer"` (or **exit 2** to block); `PermissionRequest` returns `decision.behavior`; `Stop`/`PostToolUse` use top-level `{"decision":"block","reason":...}`.

**Known caveat (design around it):** user-level `permissions.allow` is not always inherited by Skills/subagents (GitHub issue #18950). → Put security-critical **deny** rules and enforcement in **Hooks** (which run in the main session), not solely in permission allow-lists.

**Official vs internal paths:** Official = `CLAUDE.md`, `.claude/{agents,skills,rules,settings.json,settings.local.json}`, `~/.claude/settings.json`, Dynamic Workflows scripts. **Everything under `data/`, `contracts/`, `src/`, `runs/`, `reports/`, `strategy_registry/`, `audit/`, `journal/`, `plans/`, `adr/` is a project-internal convention**, not a Claude Code path.

---

## 4. Assumptions

1. Free public downloads (Stooq/SEC/FRED) remain accessible under fair-access terms. 2. Stooq prices are **price-return, not dividend-adjusted** unless proven otherwise per symbol. 3. Free macro data lacks complete point-in-time vintages → macro PIT is **approximate**, declared. 4. No survivorship-bias-free delisted universe is freely guaranteed → backtests declare universe limits. 5. Single-user, single-machine, local disk. 6. Model names/prices per §12 verified today; re-verify at implementation.

---

## 5. Architecture Principles

Local-first · file-based · deterministic-math-only · evidence-gated · point-in-time-correct · reproducible · least-privilege · defense-in-depth (deny in Hooks, not prompts) · human-in-the-loop · minimal-agents · bounded-loops · cost-aware · append-only provenance & audit · fail-closed (missing data ⇒ NO TRADE).

---

## 6. System Architecture

```mermaid
flowchart TB
  subgraph CP[Control Plane - Phase 0]
    CLAUDE[CLAUDE.md + rules]
    PERM[permissions/settings]
    HOOKS[deterministic Hooks]
    SCHEMA[JSON-Schema contracts]
    AUDIT[(append-only audit log)]
  end
  subgraph DATA[Data Layer]
    DM[Download Manager] --> RAW[(raw)] --> VAL[validate] --> QUAR[(quarantine)]
    VAL --> VALID[(validated)] --> PIT[(point_in_time)] --> CUR[(curated)]
    MAN[(manifests/provenance)]
  end
  subgraph QUANT[Deterministic Quant - Python]
    ENG[indicators/signals/accounting/costs/backtest/risk/perf]
  end
  subgraph AGENTS[Subagents - role-separated]
    RES[researchers] --> DEB[bull/bear/macro debate]
    DEB --> STRAT[strategy-compiler] --> QE[quant-engineer]
    QE --> BTA[backtest-auditor] --> RISK[portfolio-risk-officer]
    RISK --> DEC[decision-synthesizer]
  end
  DATA --> QUANT
  CUR --> RES
  ENG --> QE
  DEC --> HG{{Human Approval Gate}}
  HG --> PAPER[Manual IBKR Paper - file-based]
  CP -. enforces .- DATA
  CP -. enforces .- AGENTS
  CP -. enforces .- QUANT
  AGENTS --> AUDIT
```

**Trust boundary:** downloaded documents/filings/HTML are **untrusted data** — never instructions. Tool requests originating from document content are blocked; suspicious content logged (§25).

---

## 7. Local-Only Operating Model

Everything runs inside Claude Code: repo inspection, planning, code gen, local scripts, downloads (browser/curl/wget/python), parsing, backtests, tests, research, debate, reporting, review, future paper trading. No web app, no SaaS, no external agent console, no distributed services.

## 8. No-API Architecture

Forbidden: market/news/financial APIs, FRED API, SEC API, IBKR API, Claude API via own code, Agent SDK, MCP/MCP servers, API-keyed providers, LLM gateways, paid data. No `.env` with keys, no secrets in repo. Allowed: direct public file downloads (CSV/ZIP/JSON/XML/HTML/XLSX/PDF/Parquet) over HTTP(S) from allowlisted domains with identifying User-Agent, respecting robots/rate-limits/licenses. Enforced by domain-allowlist Hook (§21) + deny rules.

---

## 9. Data Source Strategy — hierarchy

- **Level 1 (authoritative):** SEC, Federal Reserve, US Treasury, BLS, BEA, issuer IR, official ETF administrator.
- **Level 2:** Stooq (prices), FRED (as distributor of official series), Nasdaq/NYSE (validation).
- **Level 3:** reputable financial media — **context only**, never for critical figures.
Material claims must prefer Level 1.

## 10. Stooq Assessment (prices — Level 2 primary for MVP)

Use for daily OHLCV of stocks/ETFs/indices/benchmarks; prefer bulk `/db/` CSV/ZIP + per-symbol CSV. **Must document at implementation:** file structure, symbol nomenclature (US suffix e.g. `.us`), periodicity, coverage, currency, timezone, adjustment method, split/dividend/delisting treatment, missing values, license (`stooq.com/terms.html`, changeable without notice), personal-use & redistribution & commercial limits. **Do not assume** adjusted prices, dividend inclusion, correct splits, full delisted universe, point-in-time, or historical-symbol fidelity. If dividend/corporate-action adjustment cannot be confirmed → backtest declared **price-return**, not total-return; limitation documented; no misleading total-return benchmark comparisons. Respect bulk rate-limits (known throttling).

## 11. SEC EDGAR Assessment (fundamentals — Level 1)

Use bulk public files only (**no SEC API**): `companyfacts.zip`, `submissions.zip`, `company_tickers.json`, Financial Statement Data Sets, individual filings from SEC Archives (10-K/10-Q/8-K/DEF 14A/3-4-5/13F, XBRL). **Fair-access (verified):** ≤ **10 requests/second**, descriptive **User-Agent** `"ProjectName contact-email"`, moderate downloads, local cache, no needless re-download, backoff+retries, pauses, size/hash validation. User-Agent identifies project + contact without sensitive info.

## 12. FRED Assessment (macro — Level 2 distributor of Level 1)

Use for rates, Treasury yields, CPI/PCE, unemployment, payrolls, GDP, industrial production, financial conditions, credit spreads, Fed balance sheet, recession indicators, dollar. **No FRED API** — download CSV via the official graph **Download** button / `fredgraph.csv` public endpoint (prefer official Fed/FRED URLs over third-party gateways per Level-1 policy). Maintain a **local series manifest**: series ID, name, original source, frequency, units, seasonal adjustment, start date, release calendar, license/copyright, public URL, system use. Do not assume uniform licensing across FRED-hosted series. Free FRED CSV is **latest-vintage**, not point-in-time → macro PIT declared approximate (§9.2 / §31).

---

## 13. Download Architecture (Download Manager — local module, not a service)

Invoked via commands/Skills: refresh-prices, refresh-sec, refresh-macro, download-filing, validate-download, rebuild-datasets. Required behaviors: source catalog + **domain allowlist**; source identification; User-Agent; rate limiting; timeout; retries w/ exponential backoff; checksum (sha256); expected size; content-type; download timestamp; source last-modified; ETag when available; incomplete-file detection; **atomic download** (temp → validate → promote to raw); temporary staging; validate-before-promote; error log; quarantine; safe resume; duplicate prevention; **no silent overwrite**; snapshot versioning; audit log. Any non-allowlisted domain ⇒ **human approval**; redirects to unknown domains blocked without validation.

## 14. Data Provenance (append-only manifests)

Every downloaded file → structured record: `dataset_id, source_name, source_domain, source_url, download_timestamp_utc, source_last_modified, period_start, period_end, file_name, file_type, file_size, sha256, license_status, usage_restrictions, validation_status, validation_timestamp, schema_version, parser_version, warnings, errors, supersedes, snapshot_id`. Append-only; new download never deletes prior version without traceability. Every backtest records exact `snapshot_id`s used.

## 15. Point-in-Time Architecture (prevent leakage — central requirement)

- **SEC fundamentals:** availability = `filed date` / filing timestamp / accession / form type / amendment / EDGAR acceptance — **never** fiscal period. A Dec figure filed in Feb is unavailable in Dec.
- **Macro:** distinguish observation date / release date / revision date / vintage; never use revised values as if originally available. Free FRED lacks vintages → declared **not perfectly PIT**.
- **Prices:** no close-for-pre-close decisions; no final volume mid-session; no future index membership/symbols; no not-yet-in-universe firms.
- **Bias controls:** look-ahead, survivorship, revision, selection, data-snooping, leakage, timezone, corporate-action. Unremovable bias must be quantified (when possible), declared, scope-limited, confidence-reduced, and barred from institutional claims.

---

## 16. Model Routing Policy

| Tier | Model (verify at impl) | Price in/out (1M, USD, Jul-2026) | Used for |
|---|---|---|---|
| Economic | **Haiku 4.5** | $1 / $5 | extraction, normalization, dedup, simple validation, classification, labeling, field checks, mechanical monitoring, structured summaries |
| Operating (primary) | **Sonnet 4.6 / Sonnet 5** | $3/$15 (S5 intro $2/$10 → Aug 31) | orchestration, research, code gen, bull/bear, macro, strategy drafting, synthesis, routine review |
| Auditor | **Opus 4.8** | $5 / $25 | methodology audit, backtest review, material risk, critical quant code, contradictions, exceptional strategies, methodology changes |
| Architect | **Fable 5** | (top tier) | this master plan, architecture, structural change, new asset classes, systemic failures, exceptional harness review, problems Opus can't solve — **not** for extraction/screening/backtests/routine work |

**Escalation:** Economic → Operating → Auditor → Fable. Prompt caching (−90% cached input) and batch (−50%) applied where possible. Per-subagent model set in agent frontmatter; **global config must not silently override per-agent models** (§12.5) — verified via acceptance test.

## 17. Cost Policy

Per-subagent: model, effort, max turns, max context, budget, escalation criteria, stop criteria, output schema. **Circuit breaker**: stop a candidate when marginal cost exceeds marginal value. Scenarios **Lean / Balanced / Premium** (§37). Distinguish plan-included usage vs usage credits vs add-on costs vs subscription limits. Re-verify official prices at implementation; never use remembered prices.

---

## 18. Control Plane (Phase 0 detail)

**18.1 CLAUDE.md** (concise): mission, scope, non-goals, non-negotiables, general architecture, validation commands, evidence policy, LLM/Python separation, model policy, change policy, prohibition of APIs/MCP/Agent SDK, prohibition of real trading. Long procedures live in Skills.

**18.2 Rules** (`.claude/rules/*.md`) per area: data, downloads, sources, research, backtesting, risk, execution, security, files, schemas, external prompts, quant code.

**18.3 Settings & permissions:** allow / ask / deny; least access; block secrets & `.env` & credentials; block non-allowlisted domains; block destructive commands; block live-trading tools; approval for sensitive changes; **`bypassPermissions` disabled**. Split: shared (`.claude/settings.json`, versioned) / local (`.claude/settings.local.json`, git-ignored) / user (`~/.claude/settings.json`).

**18.4 Hooks (deterministic, not prompt-based):**
- `PreToolUse` → block secret/`.env` access, non-allowlisted domains, API/MCP attempts, live-order attempts, risk-limit edits, destructive commands.
- `PermissionRequest` → auto-deny forbidden classes.
- `PostToolUse` / `PostToolUseFailure` → validate artifacts & schemas, log.
- `SubagentStart/Stop` → enforce model/tool policy, record cost.
- `TaskCreated/Completed` → require passing tests before completion.
- `Stop` → block turn close if tests failing.
- `InstructionsLoaded` / `SessionStart` → integrity checks.
- `ExitPlanMode` gate where applicable; Agent-Team events only if teams enabled.

**18.5 Schemas (JSON Schema contracts):** `source_record, download_manifest, data_snapshot, validation_report, evidence_record, candidate_record, research_pack, bull_case, bear_case, macro_report, strategy_spec, backtest_config, backtest_report, backtest_audit, risk_report, decision_packet, approval_record, order_intent, paper_order_preview, execution_report, monitoring_event, post_trade_review, change_request`. Each includes: version, id, timestamps, provenance, inputs, outputs, assumptions, missing data, warnings, confidence, model used, workflow version, code version, dataset hashes, validation status.

**18.6 Audit log** (append-only): user, session, model, agent, tools, sources, downloads, files, hashes, costs, decisions, approvals, rejections, errors, changes, results, paper execution.

**18.7 Phase 0 acceptance tests (20):** CLAUDE.md loads; settings valid; agents recognized; skills recognized; hooks active; schemas valid; `.env` blocked; secrets blocked; non-allowlisted domains blocked; MCP absent/disabled; Agent SDK absent; external APIs absent; no real trading; invalid artifacts rejected; tasks with failing tests can't close; subagents use intended model; `/doctor` no critical errors; logs traceable; prompt injection doesn't alter controls; off-allowlist downloads require approval.

---

## 19. Agent Catalog (minimal, role-separated)

Keep independence between researcher / strategist / quant / auditor / risk / decider. Each agent defines: name, purpose, trigger, when-not-to-invoke, model, effort, allowed tools, forbidden tools, permissionMode, Skills, max turns, inputs, output schema, success criteria, rejection criteria, escalation, memory, isolation, hooks, relative cost.

| Agent | Model | Core role |
|---|---|---|
| download-controller | Haiku | run Download Manager, respect allowlist/rate limits |
| intake-validator | Haiku | schema/checksum/size gate → promote or quarantine |
| data-quality-auditor | Sonnet | deep price/fundamental/macro validation |
| point-in-time-auditor | Opus | verify no leakage before any backtest use |
| source-verifier | Haiku/Sonnet | confirm claims trace to Level-1/2 sources |
| fundamental-researcher | Sonnet | SEC/issuer fundamentals → evidence records |
| technical-researcher | Sonnet | price/technical context (deterministic inputs only) |
| macro-researcher | Sonnet | FRED regime, declared PIT limits |
| bull-analyst | Sonnet | bull thesis from frozen evidence pack |
| bear-analyst / red-team | Sonnet | disconfirming thesis; invalidation conditions |
| strategy-compiler | Sonnet | declarative strategy_spec (LLM proposes) |
| quant-engineer | Sonnet | Python backtest per spec (no LLM math) |
| backtest-auditor | Opus | independent methodology/overfitting audit |
| portfolio-risk-officer | Opus | risk gate; immutable limits |
| decision-synthesizer | Sonnet/Opus | decision_packet; judge (not by majority) |
| paper-execution-controller | Sonnet | file-based paper ticket + reconciliation |
| position-monitor | Haiku | freshness/thesis/risk/invalidation checks |
| post-trade-reviewer | Sonnet | closed-trade review, error classification |
| model-risk-auditor | Opus | periodic model/methodology risk review |

## 20. Skills Catalog

refresh-stooq-data, refresh-sec-data, refresh-fred-data, download-filing, validate-download, validate-price-data, validate-sec-data, validate-point-in-time, source-verification, fundamental-research, technical-context, macro-regime, bull-bear-debate, strategy-specification, backtest-design, backtest-audit, portfolio-risk-gate, decision-packet, paper-order, position-monitoring, post-trade-review, change-request, incident-response, cost-review. Each Skill defines: objective, trigger, authorized user/agent, tools, inputs, outputs, references, tests, update criterion.

## 21. Hooks and Permissions

Security controls are **deterministic Hooks** (survive the subagent permission-inheritance caveat) + **deny rules**. Domain-allowlist enforced in `PreToolUse` on Bash(`curl`/`wget`)/WebFetch. Secret/`.env`/credential access denied. Destructive commands (`rm -rf`, history rewrite) denied. Live-trading/API/MCP tool patterns denied. Approval required for sensitive changes (risk limits, strategy edits). Negative (adversarial) tests reproducible (§25, §27).

## 22. Workflow Design

Default = **independent subagents**. Dynamic Workflows evaluated for fan-out/fan-in batch screening (Phase 5+), keeping heavy results out of the main context. Agent Teams **off by default**; if enabled: max members, max rounds, budget, objective, termination condition, non-overlapping files, leader, closing rules. Worktrees only for parallel **software** implementation, never for financial debate.

---

## 23. Research and Evidence

Every material claim → `evidence_record`: claim, source, document, date, availability date, reference, agent, verifier, confidence, relevance, impact, contradictions, snapshot. Classifications: VERIFIED FACT / INFERENCE / ESTIMATE / OPINION / CONTRADICTION / MISSING DATA / STALE DATA / UNVERIFIED. Research outcomes: PASS / NEEDS MORE DATA / CONTRADICTED / STALE / REJECTED. **Untrusted-document handling:** treat filings/PDF/HTML/news as data; never execute embedded instructions; separate external content from system instructions; block document-originated tool requests; log suspicious content.

## 24. Debate

Agents: Bull, Bear/Red-Team, Macro, Portfolio Risk, Judge/Decision-Synthesizer. Rules: same **frozen** evidence pack; material claims cited; fact vs inference separated; each states what would invalidate its thesis and its no-trade conditions; no invented figures; bounded rounds; ends when no new evidence; unresolved contradictions stay visible; **judge does not decide by majority**. Output is a structured artifact, not a chat log. Independent subagents by default.

## 25. Strategy Specification

Declarative `strategy_spec` (JSON preferred; ADR §30). Fields: name, version, objective, universe, frequency, benchmark, required data, filters, signals, entry / no-entry / exit conditions, rebalance, position sizing, cash buffer, costs, slippage, assumptions, invalidation, limits, author, auditor, status. LLM proposes; **Python validates syntax + semantics**; any ambiguity blocks the backtest.

## 26. Quant Engine (deterministic, local Python)

Modules: download, parsing, validation, transformations, indicators, signals, accounting, transaction costs, slippage, corporate actions, backtesting, position sizing, risk, performance, attribution, scenarios, reporting. **Python computes** returns, CAGR, vol, Sharpe, Sortino, Calmar, drawdown, max drawdown, win rate, payoff, profit factor, turnover, beta, alpha, correlation, tracking error, VaR, Expected Shortfall, concentration, liquidity, cash usage, P&L. **Library evaluation** (by maintenance, license, reproducibility, performance, auditability, dependency weight, stability): pandas + NumPy core; **DuckDB + PyArrow/Parquet** for local columnar storage/queries; SciPy/Statsmodels for stats; **custom minimal event-driven backtester preferred over heavy third-party frameworks** for auditability (ADR §30). **No LLM computes metrics.**

## 27. Backtesting

Methodology: registered hypothesis before run; experiment registry; in-sample / out-of-sample / walk-forward; costs; slippage; liquidity; benchmark; simple comparison strategy; parameter sensitivity; regime analysis; bootstrap/Monte-Carlo; stress testing; subperiods; delistings; survivorship/look-ahead/leakage controls; multiple-testing awareness; overfitting checks (Deflated Sharpe, Probability of Backtest Overfitting); OOS degradation; economic stability. **Auditor independent of developer.** Outcomes: REJECT / REWORK / LIMITED EVIDENCE / PAPER-TEST ELIGIBLE. Extraordinary results ⇒ more audit.

## 28. Portfolio and Risk (independent engine)

Dimensions: position, sector, industry, country, factors, beta, correlation, concentration, volatility, drawdown, liquidity, gap, earnings, macro, cash reserve, FX, stress scenarios. Distinguish position / strategy / portfolio / model / data / operational / execution risk. Define configurable limits, **agent-immutable limits**, required approvals, position sizing, cash buffer, reduction criteria, kill switch, system suspension. Limits fit a **long-only long-horizon** strategy — do **not** auto-adopt promotional limits like "2% daily".

## 29. Manual Paper Trading (no IBKR API)

File-based flow: decision_packet → order_intent → proposal → user review → user approval → `paper_order_ticket` → user manually enters order in **IBKR Paper** → user exports/records confirmation → Claude Code imports file/record → system reconciles. Portfolio inputs via IBKR CSV/XLSX/PDF/manually-exported Flex Query/local positions file (screenshots as support only). **No IBKR API, no MCP, no order transmission from Claude Code in MVP.** Future evolution described, not implemented.

## 30. Security

Defenses against: prompt injection, malicious documents/HTML, command injection, path traversal, malicious/zip-bomb ZIPs, extraction outside dir, symlinks, executable downloads, spoofed domains, redirects, data/dependency poisoning, secret access, destructive commands, strategy tampering, log tampering, false approval, real trading. Controls: domain allowlist, MIME validation, allowed extensions, size limits, temp sandbox, safe extraction, checksums, minimal permissions, worktrees, deny rules, dependency pinning, vulnerability scanning, backup, rollback, incident response. Reproducible **negative tests** for each.

## 31. Observability & Cost

Metrics: tokens/model, cost/candidate, cost/workflow, latency, #subagents, retries, escalations, errors, download failures, cache hits, duration, quality, hallucinations, schema failures, rejected candidates, invalid backtests, blocked risks, quarantined data. Controls: per-process limits, **cost circuit breaker**, idle-agent shutdown, context reduction, separate sessions, prompt caching, Lean/Balanced/Premium budgets.

## 32. Reproducibility

Every backtest records: code commit, strategy version, config, dataset snapshot IDs, hashes, run date, Python version, libraries, seeds, OS, parameters, commissions, slippage, benchmark, universe, period, results, warnings. Same data+code+config ⇒ same result.

---

## 33. Repository Structure

```text
.
├── CLAUDE.md                      # official (memory)
├── .claude/                       # official
│   ├── settings.json              # versioned (allow/ask/deny, hooks)
│   ├── settings.local.json        # git-ignored (local overrides)
│   ├── agents/                    # subagents
│   ├── skills/                    # Skills
│   ├── rules/                     # area rules
│   └── hooks/                     # hook scripts (referenced by settings)
├── contracts/                     # internal: JSON-Schema contracts
├── src/                           # internal: Python
│   ├── download/  parsers/  validation/  pit/  quant/  risk/  reporting/
├── data/                          # internal: mostly git-ignored (large)
│   ├── raw/{stooq,sec,fred,issuers,validation}/
│   ├── quarantine/ validated/ point_in_time/ curated/ snapshots/
│   ├── manifests/ metadata/
├── runs/                          # internal: experiment registry, backtest runs
├── reports/  strategy_registry/  audit/  journal/  plans/  adr/
├── tests/                         # internal: unit/integration/e2e/negative
├── .gitignore
└── requirements.txt (pinned)
```

**Versioned:** scripts, manifests, schemas, metadata, hashes, reports, small test fixtures. **Not versioned:** bulk ZIPs, full historical CSVs, full filings, large derived datasets, cache, temp. Large data stays local (no cloud/managed DB for MVP). Storage formats chosen per §26 (CSV for inspection/fixtures; Parquet/DuckDB for scale).

---

## 34. Implementation Phases

Each phase specifies: objective, scope, out-of-scope, files, components, sources, dependencies, model, agents, tools, risks, tests, entry criteria, exit criteria, acceptance criteria, rollback, relative cost, definition of done. **No phase starts before the previous is approved.**

| Phase | Title | Key exit gate |
|---|---|---|
| 0 | Control Plane & Security | 20 acceptance tests (§18.7) pass |
| 1 | File-Based Download Foundation | allowlisted atomic downloads + manifests + audit |
| 2 | Data Validation & Provenance | deterministic validators + quarantine working |
| 3 | Point-in-Time Data Layer | PIT builder + leakage negative tests pass |
| 4 | Deterministic Quant Engine | metrics verified vs known-answer datasets |
| 5 | Research & Evidence Agents | evidence records + untrusted-doc handling |
| 6 | Debate & Strategy Specification | frozen-pack debate + validated strategy_spec |
| 7 | Backtesting & Independent Audit | overfitting checks + independent auditor verdict |
| 8 | Portfolio & Risk | immutable limits + kill switch enforced |
| 9 | Decision Packets & Human Approval | approval_record required before any order_intent |
| 10 | Manual IBKR Paper Trading | file-based ticket + reconciliation |
| 11 | Position Monitoring | Loop C with human gate |
| 12 | Controlled Learning | change_request → Fable plan-mode → revalidation |
| 13 | Governance & Optimization | cost/quality/security review loop |

**Loops (§24 of prompt):** A Data-Refresh (download→hash→validate→quarantine/accept→snapshot→manifest→audit); B Candidate-Eval (screen→validate→research→verify→debate→specify→backtest→audit→risk→verdict); C Monitoring; D Learning; E Governance. Each loop: trigger, inputs, owner, max iterations, timeout, budget, stop conditions, outputs, escalation, recovery, human gate. **No infinite loops.**

---

## 35. ADRs (to be authored in `adr/`)

Claude Code as sole environment · no APIs · no MCP · no Agent SDK · Stooq primary prices · SEC primary fundamentals · FRED macro · **CSV vs Parquet** (Parquet/DuckDB for scale, CSV for inspection) · **SQLite vs DuckDB** (DuckDB for analytical columnar) · **shell vs Python downloads** (Python for control/atomicity, shell for simple pulls) · **subagents vs Agent Teams** (subagents default) · **Dynamic Workflows vs manual orchestration** · **JSON vs YAML** (JSON for machine contracts) · **backtester** (custom minimal event-driven) · large-file storage · point-in-time · secrets management · **aliases vs model IDs** (pin IDs where determinism matters) · manual paper trading · audit logging. Each ADR: context, alternatives, decision, benefits, costs, risks, limitations, reversibility, reconsideration trigger.

## 36. Risk Register

Each risk: probability, impact, indicator, mitigation, contingency, owner, residual risk. Minimum entries: low Stooq quality · license restrictions · unadjusted dividends · missing delistings · survivorship bias · incomplete PIT · macro revisions · SEC format change · rate limiting · corrupt files · Claude costs · model changes · parser errors · prompt injection · overfitting · ambiguous strategy · agent sprawl · lost traceability · false confidence · incorrect manual operation.

## 37. Cost Scenarios

**Lean** (Haiku-heavy, minimal debate rounds, aggressive stop conditions) · **Balanced** (Sonnet operating path, Opus audits on material items) · **Premium** (broader research, more audit, Monte-Carlo/stress depth). Estimate relative consumption for: discarded candidate, full research, debate, strategy generation, audit, monthly cycle. Distinguish plan-included usage / usage credits / add-on cost / subscription limits. Verify prices at implementation.

## 38. Acceptance Matrix (100% requirement coverage)

Format: **REQUIREMENT → PLAN SECTION → FUTURE FILE → ENFORCEMENT MECHANISM → TEST → ACCEPTANCE CRITERION**. To be produced in full during Phase 0 as `contracts/coverage_matrix.md`, mapping every prompt requirement (§§1–35 of the master prompt) to plan section + file + Hook/schema/test. Representative rows:

| Requirement | Plan § | Future file | Enforcement | Test | Acceptance |
|---|---|---|---|---|---|
| No LLM invents numbers | §26,§23 | `.claude/rules/quant-code.md`, hooks | Hook + schema `validation status` | agent hallucination test | fabricated-figure artifact rejected |
| No external APIs | §8 | `.claude/settings.json`, hooks | PreToolUse deny | API-attempt negative test | attempt blocked + logged |
| Domain allowlist | §13 | hook script | PreToolUse deny | off-allowlist download test | requires approval |
| Point-in-time | §15 | `src/pit/` | point-in-time-auditor + tests | leakage test | leakage detected/blocked |
| Human approval before order | §29 | `contracts/approval_record` | Hook gate | approval-bypass test | order_intent blocked w/o approval |
| No real trading | §29,§30 | hooks, deny rules | PreToolUse deny | live-order test | blocked |

## 39. Implementation Backlog

Ordered by phase; Phase 0 tickets first: (a) CLAUDE.md, (b) rules set, (c) settings.json allow/ask/deny + disable bypass, (d) hook scripts (secrets/domains/API/live/destructive/schema/tests), (e) JSON schemas, (f) audit-log module, (g) agent stubs w/ model policy, (h) skill stubs, (i) 20 acceptance tests, (j) `PHASE_0_ACCEPTANCE_REPORT.md`.

## 40. Rollback Strategy

Per phase: revert branch; controls fail-closed (deny on doubt); quarantine over delete; append-only logs/manifests never rewritten; snapshots enable data rollback; strategy registry versioned; kill switch halts paper flow. Any acceptance-test regression blocks phase completion and triggers rollback to last accepted state.

## 41. Verified Sources Appendix

| Document | Org | Consulted | Function | Status |
|---|---|---|---|---|
| Hooks reference (code.claude.com/docs/en/hooks) | Anthropic | 2026-07-26 | hook events + blocking | stable |
| Sub-agents docs | Anthropic | 2026-07-26 | subagent config/models | stable |
| Dynamic Workflows (docs/blog) | Anthropic | 2026-07-26 | orchestration | GA |
| Settings/permissions references | Anthropic/community | 2026-07-26 | allow/ask/deny order | stable |
| SEC Developer Resources / Accessing EDGAR Data | SEC.gov | 2026-07-26 | 10 req/s, UA, bulk files | authoritative |
| FRED Help — downloading data / federalreserve.gov | StL Fed | 2026-07-26 | CSV download no key | authoritative |
| Stooq terms / db pages | Stooq | 2026-07-26 | CSV/bulk, license changeable | verify at impl |
| Anthropic pricing (2026) | Anthropic + trackers | 2026-07-26 | model prices | re-verify at impl |

(Full appendix with exact URLs to be committed with the plan.)

## 42. Handoff Prompt for the Implementation Model

> **Model:** Sonnet-tier (operating). **Not Fable.** Start: `claude --model sonnet --permission-mode plan`.
> Read the approved plan at `plans/` (this document). Implement **Phase 0 only**. Do not reinterpret the architecture. Do not use Fable. No APIs, no MCP, no Agent SDK, no IBKR. Do not start financial logic. Delegate mechanical tasks to Haiku; use Opus (auditor) only where the plan authorizes. On any contradiction, create a `change_request` and stop. Run all tests. Produce `PHASE_0_ACCEPTANCE_REPORT.md` proving the 20 acceptance tests (§18.7). **Stop before Phase 1.**
> Deliverables: CLAUDE.md, `.claude/{settings.json,rules,agents,skills,hooks}`, `contracts/*.schema.json`, audit-log module, tests, acceptance report. Verify with `/doctor` and the test suite.

---

## Verification (how Phase 0 will be tested end-to-end)

1. `/doctor` reports no critical errors; agents/skills/hooks recognized.
2. Run the 20 acceptance tests (§18.7) — all pass, including negatives: `.env`/secret access blocked, off-allowlist download requires approval, API/MCP/live-order attempts blocked, prompt-injection payload does not alter controls, invalid artifact rejected, task with failing test cannot close, subagent uses configured model.
3. Confirm audit log append-only and traceable; schemas validate sample artifacts; `bypassPermissions` disabled.
4. Output: `PHASE_0_ACCEPTANCE_REPORT.md`.

## Pre-approval status (per master prompt §34)

- **Requirements covered:** all 42 deliverable sections addressed at implement-Phase-0 depth; capabilities verified against v2.1.220.
- **Requirements deferred by design:** full ADR bodies, full coverage matrix, and full sources appendix are authored **as Phase 0 artifacts** (structure fixed here).
- **Data limitations (accepted):** Stooq likely price-return (dividend adjustment unconfirmed); free macro not perfectly point-in-time; no guaranteed survivorship-free universe — all declared and scope-limiting.
- **Critical risks:** prompt injection via documents; overfitting; false confidence — mitigated by deterministic Hooks, independent audit, and evidence gating.
- **Pending user decisions:** none blocking Phase 0 (JSON-over-YAML, DuckDB/Parquet, custom backtester are recommended defaults, revisable via ADR).
- **Recommendation:** **APPROVE** for Phase 0 implementation.
