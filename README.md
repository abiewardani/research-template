# AI Researcher Project Template
*(For Solution Architect & Technical Research)*

## 🎯 Purpose of Researcher Template

This template is designed for:
* Technical research
* Feasibility study
* Architecture exploration
* Proof-of-Concept (PoC)
* Benchmarking & comparison
* Decision support (not production delivery)

❌ **Not focused on**:
* Full implementation
* CI/CD
* Production readiness
* Enterprise governance

## 🚀 How to Use This Template

Follow this workflow to move from "Uncertainty" to "Decision".

### Phase 1: Frame the Problem (Don't skip this!)
1.  **`0_context/`**: 
    *   Fill `problem_statement.md` first. If you can't define the problem, you can't research it.
    *   List what you *assume* to be true in `assumptions.md`.
2.  **`1_research_questions/`**:
    *   Define what you need to know to make a decision.
    *   Prioritize "Kill Criteria" (things that would stop the project).

### Phase 2: Form Hypotheses
3.  **`2_hypotheses/`**:
    *   Don't just "look around". Make a bet. "I bet X is faster than Y."
    *   Write it down in `hypothesis_list.md`.

### Phase 3: Execute & Experiment
4.  **`3_methodology/`**:
    *   Decide *how* you will test (e.g., "Build a prototype", "Literature review").
    *   Define success metrics in `evaluation_metrics.md`.
5.  **`4_experiments/`**:
    *   Run your tests. Use `experiment_template.md`.
    *   **Crucial**: Record *raw observations* separate from your *opinions*.
6.  **`8_poc/`**:
    *   Put your dirty, experimental scripts in `poc_code/`.
    *   Don't worry about code quality here. Speed is key.

### Phase 4: Analyze & Decide
7.  **`5_findings/`**:
    *   Synthesize what you learned. What assumptions were wrong?
8.  **`6_comparisons/`**:
    *   Create detailed comparison tables (e.g., "Cost vs. Performance").
9.  **`7_decisions/`**:
    *   **The Final Output**: Fill `decision_log.md`.
    *   Make a recommendation: "Go", "No-Go", or "Pivot".

---

## 🧠 Researcher Mindset (Key Difference)

| Aspect  | Builder          | Researcher           |
| ------- | ---------------- | -------------------- |
| Goal    | Ship features    | Reduce uncertainty   |
| Output  | Working system   | Insights & decision  |
| Code    | Production-ready | Experimental         |
| Docs    | PRD, TRD         | Hypothesis, Findings |
| AI Role | Co-builder       | Co-analyst           |

---

## 🤖 Using AI with this Template

This template includes **Guardrails** to prevent AI "Hallucinations".

1.  **Open `guardrails/cursor_system_prompt.md`**.
2.  **Copy** the content.
3.  **Paste** it into your AI Editor's "System Prompt" or "Rules for AI" settings (e.g., in Cursor Settings > General > Rules for AI).

**Why?**
This forces the AI to say "I don't know" instead of inventing libraries or benchmarks that don't exist.

---

## 📂 Folder Structure Overview

```
project/
├── 0_context/              # Why are we doing this?
├── 1_research_questions/   # What defines success?
├── 2_hypotheses/           # What do we think will happen?
├── 3_methodology/          # How will we test it?
├── 4_experiments/          # Lab notebook (results)
├── 5_findings/             # Synthesized insights
├── 6_comparisons/          # X vs Y tables
├── 7_decisions/            # Final verdict (The Output)
├── 8_poc/                  # Throwaway code & prototypes
├── examples/               # Reference examples (e.g., VRP)
└── guardrails/             # Safety rules for AI
```

## 💡 Example
Check the `examples/vrp_demo/` folder for a real-world example of **Vehicle Route Planning** research using this template.
