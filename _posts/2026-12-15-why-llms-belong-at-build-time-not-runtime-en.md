---
layout: post
title: "Why LLMs Belong at Build-Time, Not Runtime: From ATSG (arXiv:2612.17405) to Deterministic MDL Compilers"
date: 2026-12-15 19:30:00 +0800
categories: [Technical Logs, AI, Architecture]
tags: [Build-Time-LLM, MDL, Compiler, Responsible-AI, SQL-Guard, Spec-Code-Drift]
author: "Ye-Fang Wong (Mark Wong)"
lang: en
---

> 🌐 **Language / 語言切換**: [繁體中文版 →](/posts/2026-12-15-why-llms-belong-at-build-time-not-runtime/) &nbsp;•&nbsp; **English (Current)**

> **Executive Summary**:  
> In mission-critical banking and enterprise backends, placing a Large Language Model (LLM) directly in the online execution path (Runtime) to generate raw SQL or execute transactions introduces un-auditable hallucinations, latency spikes, and privilege-escalation risks. The recent paper **ATSG** (*LLMs as Automated Trading Strategy Generators*, [arXiv:2612.17405](https://arxiv.org/abs/2612.17405)) validates an architectural philosophy closely aligned with our own: **use LLMs strictly at design-time, and run zero LLMs at execution time**, exploring the solution space offline via a `reflect–debug–retest` loop.  
> However, a critical audit of ATSG reveals two structural pitfalls: (1) its headline out-of-sample win rate (12/19 assets) relies on a **Best-of-5 selection** against simple Momentum/SMA baselines, and (2) generating human-readable specifications and executable code *in parallel* yields only **3.53 / 5** in clarity/consistency—confirming that dual-artifact LLM generation inevitably breeds **Spec–Code Drift**.  
> Drawing from real-world financial system delivery—where AI-drafted specs routinely swing between over-constraining implementation details and leaving critical DB/edge-case gaps—this post details a stricter **Single Source of Truth (SSOT)** architecture: restrict LLMs to Build-Time MDL discovery with schema Dry-Run loops, deterministically render human docs from frozen MDL, and delegate Runtime execution entirely to a deterministic compiler (`nlp2sqldk`) guarded by an AST security boundary (`llm-sql-guard`).

---

## 🏛️ 1. Problem Statement & Epistemological Trap: Two Faces of Drift

Across enterprise AI deployments, two seemingly unrelated failure modes share the exact same root cause:

1. **Runtime Probabilistic Drift**: Letting an LLM emit raw SQL on every live user query against legacy schemas, code tables, and strict RBAC rules. Probabilistic token sampling cannot guarantee 100% reproducibility or zero unauthorized table access.
2. **SA-to-PG Spec–Code Drift**: In enterprise insurance and banking projects, when System Analysts (SAs) use AI to draft specifications for developers (PGs), organizational incentives push specs toward two destructive extremes:
   * **Over-specification (How-meddling)**: Client-side SAs, seeking risk control, let AI prescribe rigid pseudocode and internal implementation mechanics that collide with existing frameworks.
   * **Under-specification (Ambiguity debt)**: Vendor SAs under deadline pressure emit polished high-level outlines while omitting DB mappings, boundary conditions, and exception rules—silently dumping rework debt onto downstream developers.

Both failures stem from asking a probabilistic generator to own a **deterministic contract**.

---

## 📐 2. Theoretical Foundations: A Critical Audit of ATSG (arXiv:2612.17405)

Niv Vaknin and Daniel Yellin ([arXiv:2612.17405](https://arxiv.org/abs/2612.17405)) formalize a clean separation between offline synthesis and online execution:

$$\mathcal{S}_{\text{build}} : (\mathcal{D}_{\text{hist}}, \mathcal{C}) \xrightarrow{\text{LLM + Reflect-Debug-Retest}} (\text{Spec}_{\text{NL}}, \text{Code}_{\text{exec}})$$

$$\mathcal{S}_{\text{runtime}} : x_t \xrightarrow{\text{Code}_{\text{exec}} \text{ (Zero LLM)}} y_t$$

Removing the LLM from S<sub>runtime</sub> is a major step toward auditability and deterministic latency. Yet two empirical caveats deserve scrutiny:

1. **Best-of-5 Multiple-Testing Bias**: ATSG generates `K = 5` candidates per asset and counts a win if *at least one* frozen candidate beats basic Momentum or Simple Moving Average (SMA) baselines out-of-sample (12/19 assets). Selecting the post-hoc winner from 5 candidates does not solve ex-ante strategy selection in live trading.
2. **The 3.53 / 5 Consistency Warning**: Because Spec<sub>NL</sub> and Code<sub>exec</sub> are co-generated without a formal isomorphism, independent LLM judges scored clarity and consistency at only **3.53 / 5**. In regulated financial audits, **parallel prose-and-code generation guarantees silent drift**.

---

## 🏗️ 3. Architectural Blueprint: Unidirectional Derivation from Frozen MDL

To adopt ATSG's strongest mechanism (offline `reflect–debug–retest`) while eliminating Spec–Code Drift, our `ADR-0008` and `ADR-0009` enforce a **Single Source of Truth (SSOT)** boundary:

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 18px; margin: 24px 0;">
  <div style="background: #f8fafc; border: 1.5px solid #cbd5e1; border-radius: 12px; padding: 18px 20px;">
    <div style="font-size: 0.85em; font-weight: 700; color: #1e40af; text-transform: uppercase; letter-spacing: 0.04em; margin-bottom: 12px;">Phase 1 | Build-Time (Offline LLM Exploration)</div>
    <div style="display: flex; flex-direction: column; gap: 8px; font-size: 0.92em;">
      <div style="background: #fff; border: 1px solid #cbd5e1; border-radius: 8px; padding: 10px 12px;"><strong>1. Live DB Schema Metadata</strong> → LLM proposes MDL draft</div>
      <div style="text-align: center; color: #64748b; font-weight: 700;">↓</div>
      <div style="background: #eff6ff; border: 1px solid #93c5fd; border-radius: 8px; padding: 10px 12px;"><strong>2. Intranet Build-Time Brain Dry-Run Loop</strong><br><span style="color: #475569; font-size: 0.9em;">Deterministic schema repair first + local SLM assist (physical errors never leave intranet); ambiguities escalate to human SA</span></div>
      <div style="text-align: center; color: #64748b; font-weight: 700;">↓ Human SA Sign-Off</div>
      <div style="background: #fef3c7; border: 1.5px solid #f59e0b; border-radius: 8px; padding: 10px 12px;"><strong>3. Frozen MDL Contract (Single SSOT)</strong><br><span style="color: #92400e; font-size: 0.9em;">→ Deterministically render Human-Readable Business Spec</span></div>
    </div>
  </div>
  <div style="background: #f0fdf4; border: 1.5px solid #86efac; border-radius: 12px; padding: 18px 20px;">
    <div style="font-size: 0.85em; font-weight: 700; color: #166534; text-transform: uppercase; letter-spacing: 0.04em; margin-bottom: 12px;">Phase 2 | Runtime (Zero-LLM Deterministic Execution)</div>
    <div style="display: flex; flex-direction: column; gap: 8px; font-size: 0.92em;">
      <div style="background: #fff; border: 1px solid #86efac; border-radius: 8px; padding: 10px 12px;"><strong>1. Load Frozen MDL Contract</strong> + Structured Query Intent</div>
      <div style="text-align: center; color: #15803d; font-weight: 700;">↓</div>
      <div style="background: #fff; border: 1px solid #86efac; border-radius: 8px; padding: 10px 12px;"><strong>2. Deterministic Compiler (nlp2sqldk)</strong><br><span style="color: #475569; font-size: 0.9em;">Millisecond parameterized SQL, zero hallucinations</span></div>
      <div style="text-align: center; color: #15803d; font-weight: 700;">↓</div>
      <div style="background: #dcfce7; border: 1.5px solid #22c55e; border-radius: 8px; padding: 10px 12px;"><strong>3. llm-sql-guard AST Gate → Enterprise RDBMS / SQLite</strong><br><span style="color: #166534; font-size: 0.9em;">Read-only whitelist enforcement, 100% auditable</span></div>
    </div>
  </div>
</div>

Formally:

$$\text{Doc}_{\text{human}} = \mathcal{R}_{\text{det}}(\text{MDL}), \quad \text{SQL}_{\text{exec}} = \mathcal{C}_{\text{det}}(\text{MDL}, q_{\text{structured}})$$

Where each symbol represents:
* **MDL**: The frozen semantic contract verified offline via Dry-Run (the single source of truth for tables, columns, joins, and business terms).
* **q<sub>structured</sub> (Structured Query Intent)**: A constrained JSON representation of the user's question (e.g., `{ "metric": "total_premium", "period": "last_month" }`), containing **zero raw SQL**.
* **R<sub>det</sub> (Deterministic Doc Renderer)**: A pure function that renders human-readable specifications (Doc<sub>human</sub>) directly from the MDL—much like Swagger generating API docs from OpenAPI specs.
* **C<sub>det</sub> (Deterministic SQL Compiler)**: A pure function that compiles the frozen MDL and q<sub>structured</sub> into parameterized executable SQL (SQL<sub>exec</sub>).

Because both R<sub>det</sub> and C<sub>det</sub> are **deterministic pure functions** over the exact same frozen MDL, human-reviewed documentation and machine-executed SQL stay 100% synchronized by construction.

---

## 📊 4. Architectural Comparison

| Dimension | Raw Runtime Text-to-SQL | ATSG Dual Output (`arXiv:2612.17405`) | Our Architecture: Build-Time MDL + Compiler |
| :--- | :--- | :--- | :--- |
| **LLM Lifecycle Scope** | Every live query (Runtime) | Offline Design-Time only | Offline Build-Time discovery & patching only |
| **Spec–Code Consistency** | None (high drift) | Co-generated (**3.53 / 5** consistency) | **Unidirectional derivation from single MDL SSOT** |
| **Verification Loop** | Fails in production | Offline `reflect–debug–retest` | Offline Schema Dry-Run + AST Guard + Human Sign-Off |
| **Runtime Latency & Safety** | Multi-second, injection/leak risk | Millisecond deterministic code | **Millisecond deterministic compile + `llm-sql-guard`** |
| **Air-Gapped / Edge Support** | Cloud LLM dependent | Offline execution | **100% Air-Gapped Ready (Intranet / Edge SQLite)** |

---

## 💻 5. Production Pattern: Build-Time MDL Dry-Run Loop

Rather than letting an LLM emit arbitrary standalone scripts, our offline loop mutates **only the declarative MDL contract** until every golden query compiles, passes AST security checks, and clears database `EXPLAIN` Dry-Run:

```python
def build_and_verify_mdl(schema_metadata, sample_questions, max_retries=3):
    mdl_draft = llm_propose_mdl(schema_metadata)

    for attempt in range(max_retries):
        failures = []
        for q in sample_questions:
            # 1. Deterministic compilation from MDL (LLM never writes raw SQL)
            sql = deterministic_compiler.compile(mdl_draft, q.intent_json)
            # 2. AST security gate (read-only whitelist, zero unauthorized columns)
            guard_result = llm_sql_guard.validate_ast(sql, allowed_tables=mdl_draft.tables)
            # 3. Read-only database EXPLAIN / Dry-Run
            dry_run_ok, err = db_client.explain_dry_run(sql)

            if not (guard_result.passed and dry_run_ok):
                failures.append({"question": q.id, "sql": sql, "error": err or guard_result.reason})

        if not failures:
            return freeze_and_render_docs(mdl_draft)  # Freeze SSOT & deterministically render docs

        # Reflect & Debug (strictly inside air-gapped intranet brain; physical DB errors never leak to cloud LLMs):
        # Structural errors fixed deterministically; semantic ambiguities flagged for human SA sign-off
        mdl_draft = intranet_small_brain.patch_mdl(mdl_draft, failures)

    raise RuntimeError("MDL Dry-Run failed to converge; human SA review required.")
```

---

## ⚠️ 6. Failure Modes & Boundary Conditions

1. **Unmodeled Ad-Hoc Exploration**: One-off exploratory queries over brand-new tables still require sandbox analysis before stabilizing metrics into the MDL contract.
2. **Golden-Set Blind Spots**: The `reflect–debug–retest` loop is only as strong as `sample_questions`; unrepresented edge cases (e.g., legacy `NULL` states or obscure code tables) still require structured human specification reviews.
3. **Legacy SQL Dialect Quirks**: Older enterprise RDBMS engines (such as legacy Oracle) can suffer **execution plan regression** on deeply nested subqueries—where the optimizer fails to simplify nested layers and falls back from index scans to full table scans; this requires adding an explicit **SQL Flatten Pass** (a compiler optimization step that collapses nested subqueries into clean, single-layer SQL before execution).

---

## 🧭 7. Key Takeaways

1. **Contain probability at Build-Time; enforce determinism at Runtime**: LLMs excel at offline schema exploration and iterative patching, not live transaction execution.
2. **Eliminate Spec–Code Drift via Unidirectional Derivation**: Never ask an LLM to write two parallel artifacts and hope they match. Freeze one declarative contract (MDL) and render human specs deterministically.
3. **Lock down contracts, not implementation mechanics**: Great system analysis locks down field mappings, invariants, transaction boundaries, and acceptance tests up front—eliminating downstream rework debt without handcuffing engineers.

---

### References
* Niv Vaknin, Daniel Yellin (2026). *LLMs as Automated Trading Strategy Generators*. [arXiv:2612.17405](https://arxiv.org/abs/2612.17405).
* Cornelius CSP Architecture Decision Records: `ADR-0008` (Build-Time MDL & SQL Guard) & `ADR-0009` (Edge Dual-Track Deterministic Compiler).
