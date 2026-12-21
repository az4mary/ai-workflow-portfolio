# AI Workflow Portfolio — az4mary

Turning messy, multi-step work into reviewable systems with explicit inputs, persistent records, acceptance checks, and clear approval gates before the next stage.

Every repository linked below is labeled with its actual maturity level so you know before clicking whether you are opening a live static site, reusable workflow package, governance pilot, local prototype, or text specification.

## Problems Solved & Three Lead Examples

### 1. Repeating AI Instructions & Losing Ownership Across Sessions
**The problem:** Teams re-explain the same process to every new agent and cannot tell which agent owns a deliverable or whether it actually passed review.

- **Featured:** **[Agent_Skills](https://github.com/az4mary/Agent_Skills)** — *Reusable Skill Packages*  
  Documented workflow skills covering reusable task packaging and fixture-based checks (*Task to Skill*), deliverable ownership and verification tracking (*Assistant Registry*), and visible review flows alongside active chat (*Side-Tab Review*).

### 2. Moving From Scattered Research to Review Before Scripting
**The problem:** Research-heavy creators accumulate citations, headlines, and footage notes, but lack a shared gate to separate supported facts from unresolved gaps before moving to scripting or video QC.

- **Featured:** **[YouTube](https://github.com/az4mary/YouTube)** — *Production Research & QC Specifications*  
  Working documentary review checklists tracking covered periods alongside explicit evidence gaps, a machine-readable video QC rubric schema, and a Remotion production reference guide.

### 3. Keeping Service Pages and Search Metadata in Sync
**The problem:** Updating a single service offer forces manual edits across multiple pages, navigation links, and SEO fields—or leaves search crawlers seeing unrendered pages and broken routes.

- **Featured:** **[zyne.store](https://github.com/az4mary/zyne.store)** — *Live Static Site & Validation Workflow*  
  Source repository for [https://zyne.store/](https://zyne.store/), built around a centralized service catalog, reusable page renderers, crawler-readable static prerendering, and CI route/catalog validation.

## Supporting Workflow & Plugin Repositories

- **[context-management](https://github.com/az4mary/context-management)** — *Governance Pilot*  
  An Antigravity context-engineering workspace separating read-only raw sources, durable reference docs, live session state, and archived handoffs under progressive-disclosure skills and token-budget guardrails.
- **[GPT_Plugins](https://github.com/az4mary/GPT_Plugins)** — *Packaged Skills-Only Plugin*  
  Contains **Story Atlas v1.0**, a packaged skills-only plugin with fiction continuity workflows, documentary source-and-claim triage fixtures, and local build/smoke-test records.

## Prototypes, Utilities, Blueprints & Scaffolds

The repositories below are **not** production services. Each is scoped and labeled to reflect what is actually checked in today.

| Repository | Maturity | What Is Actually Inside |
|---|---|---|
| **[tri-agent-bridge](https://github.com/az4mary/tri-agent-bridge)** | Local Source Prototype | Node.js CLI and MCP bridge architecture connecting Antigravity Desktop, Codex Desktop, and Gemini Web App. Source prototype only; no hosted service or verified live test suite. |
| **[Deterministic-Amazon-Automation](https://github.com/az4mary/Deterministic-Amazon-Automation)** | Source Prototype | Python orchestration and JSON state ledger separating verified product facts from LLM copy and creative generation. Contains local environment assumptions; not a turnkey pipeline. |
| **[Deterministic-State-Governed-Scripting-Orchestrator](https://github.com/az4mary/Deterministic-State-Governed-Scripting-Orchestrator)** | Architecture Specification | 21-state deterministic workflow specification for governed code generation (`SYSTEM_ORCHESTRATOR.md`). Documentation only; no runnable execution engine. |
| **[Script-multi-line-safe-replace-](https://github.com/az4mary/Script-multi-line-safe-replace-)** | Single-File Utility Template | Preview-first Python CLI script for multi-line text replacement with unified diff output. Replaces all matches on apply and does not create automatic backups. |
| **[Pure-Price-Geometry-Structure-Break-PPG-SB-](https://github.com/az4mary/Pure-Price-Geometry-Structure-Break-PPG-SB-)** | Text Blueprint | Mechanical Daily OHLC price-action rules specification. Documentation only—no executable trading code, backtest, or financial advice. |
| **[comfyui-manager-light](https://github.com/az4mary/comfyui-manager-light)** | Starter Container Scaffold | CUDA 12.8 Dockerfile scaffold and demo CI workflow for RunPod templates. Work in progress with a placeholder upstream URL and no ComfyUI-Manager install yet. |

## How to Read Maturity Labels

- **Live Static Site / Reusable Skill Packages / Governance Pilot / Packaged Skills-Only Plugin:** Inspectable, structured work with documented workflows, checks, or live static output.
- **Prototype / Utility Template:** Working source code or templates with local assumptions; intended for review, scoping, or pilot adaptation rather than unattended deployment.
- **Specification / Blueprint / Scaffold:** Written architecture, rules, or starter files demonstrating design structure—not runnable software.

