# README Option Comparison & Analysis

## ASSESSMENT PARAMETERS
- **Assessment Type**: ALL_WRITTEN
- **Required Skills**: Terraform, Azure, Disaster Recovery (DR)
- **Relevance Scores**: Terraform (9), Azure (8), DR (10)
- **Scope Budget**: 2-3 single-part questions with light scope (1-2 sentence answers)
- **Key Job Context**: Cloud SRE contractor for financial services; DR migration and datacenter exit; low-automation team; Rubrik backup triage; Azure-primary hybrid (Nutanix on-prem); ITIL change management focus

---

## OPTION 1: "DR Readiness Assessment: Vault Configuration & Recovery Sequencing"

### Summary
Option 1 frames the assessment around Meridian Capital's Dallas data center exit and uses a Recovery Services Vault configuration scenario as the anchor. It includes three questions: (1) Terraform/Azure configuration review for IaC governance, (2) DR validation steps, and (3) hybrid Azure/Nutanix monitoring. The scenario directly aligns with the datacenter exit narrative and targets regulated environment constraints.

### Evaluation

| Criterion | Score | Reasoning |
|-----------|-------|-----------|
| **Matrix Alignment (1-10)** | 9 | Covers all three skills. Q1 tests Terraform/Azure IaC with a regulated governance angle (soft_delete setting); Q2 tests DR recovery readiness (high relevance 10); Q3 tests Azure service selection for hybrid monitoring. Skillset distribution: Terraform (Q1), Azure (Q1, Q3), DR (Q2, Q3). The highest-relevance DR skill is not the dominant focus—only Q2 directly centers on DR, while Q3 conflates Azure + DR. However, questions are well-scoped and frameable in 1-2 sentences each. |
| **Feasibility (1-10)** | 9 | All three questions are concise, single-part, and answerable in 1-2 focused sentences. Q1 requires identifying one configuration change + rationale (easy scope). Q2 asks for "first validation step" (quick sanity check). Q3 asks for service name + reasoning (straightforward). Boilerplate is minimal (no code to run). Fully within ALL_WRITTEN budget. |
| **Fundamentals Penalty** | 0 | No task exceeds 15 minutes. Each question is a quick conceptual check. No penalty applied. |
| **Total Score** | 18/20 | Strong alignment with context and skillset; excellent feasibility. Minor deduction for Q3 slightly diluting DR focus (combines Azure + DR rather than pure DR). |

---

## OPTION 2: "Infrastructure Triage: Backup Automation & DR Validation"

### Summary
Option 2 positions Apex Asset Management as a hybrid Azure/Nutanix operator and frames assessment around real operational toil. It covers three questions: (1) Terraform state backend risk assessment, (2) Rubrik backup job failure detection (DR + automation), and (3) Azure networking troubleshooting during failover. All questions are grounded in the low-automation SRE context and operational triage challenges.

### Evaluation

| Criterion | Score | Reasoning |
|-----------|-------|-----------|
| **Matrix Alignment (1-10)** | 9 | Covers all three skills. Q1 tests Terraform state management (shared team risk); Q2 directly addresses DR via Rubrik backup failure detection (high relevance 10, aligns with job notes about Rubrik triage); Q3 tests Azure networking in DR context. However, Q3 is somewhat indirect—it tests Azure networking (legitimate) but in a specific failure scenario rather than broader DR principles. Distribution: Terraform (Q1), Azure (Q3), DR (Q2, Q3). Q1's Terraform focus is strong and operational. DR gets Q2 (pure) + Q3 (hybrid), which is good coverage. The Rubrik-specific reference directly matches job context. |
| **Feasibility (1-10)** | 9 | All three questions are single-part and answerable in 1-2 sentences. Q1 asks for "operational risk + simplest mitigation" (conceptual, no code). Q2 asks for "process or tooling change" (broad enough for a few sentences). Q3 asks to "check first" + "look for" (specific, quick). Boilerplate is minimal. Fully within ALL_WRITTEN budget. |
| **Fundamentals Penalty** | 0 | No task exceeds 15 minutes. All are quick conceptual checks. |
| **Total Score** | 18/20 | Excellent operational grounding and alignment with Rubrik/triage context. Strong coverage of all three skills. Minor deduction for Q3 treating Azure as a failure-scenario question rather than broader Azure skill validation. |

---

## OPTION 3: "SRE Automation & Recovery: Incremental Wins in a Hybrid Cloud Environment"

### Summary
Option 3 frames the assessment through Veritas Investment Group's post-migration operationalization focus and targets "incremental wins" for a low-automation team. It includes three questions: (1) Terraform/Azure storage account configuration issues (policy-as-code), (2) DR recovery sequencing (multi-tier application ordering), and (3) Azure-native automation for manual alert triage. The scenario emphasizes mentoring and practical automation opportunities.

### Evaluation

| Criterion | Score | Reasoning |
|-----------|-------|-----------|
| **Matrix Alignment (1-10)** | 8 | Covers all three skills. Q1 tests Terraform/Azure with a two-part requirement ("identify two critical issues + state changes"). This is a multi-part question disguised as single-part, which violates the "single-part questions" guidance for ALL_WRITTEN scope. Q2 tests DR recovery sequencing (pure DR, high relevance). Q3 tests Azure automation capability selection. Distribution: Terraform (Q1), Azure (Q1, Q3), DR (Q2, Q3). Strong focus on practical automation aligns with job context, but Q1's "two issues + two changes" structure is technically two sub-questions. |
| **Feasibility (1-10)** | 6 | Q1 is problematic: "identify two critical issues + state what you would change for each" is a 2x2 matrix, not a single-part question. This likely requires 3-4 sentences minimum to answer adequately, possibly more. Q2 and Q3 are straightforward 1-2 sentence questions. Overall, Q1 substantially exceeds the "single-part" scope guideline and risks pushing candidates toward longer answers. The boilerplate is minimal, but the question structure violates assessment-type constraints. **Feasibility penalty applied.** |
| **Fundamentals Penalty** | -3 | Q1's multi-part structure ("identify two issues + changes for each") turns a conceptual question into a checklist task that could take 10-15 minutes to answer comprehensively in a regulated environment context. While not exceeding 15 minutes, it borders on complexity inappropriate for fundamentals-level assessment. Minor penalty for pushing scope. |
| **Total Score** | 11/20 | Good operational and automation alignment with job context, but Q1 violates single-part question constraint for ALL_WRITTEN assessments. The two-part structure and regulation-heavy context inflate answer length beyond 1-2 sentences, making it misaligned with scope budget. Strongest thematic focus on "incremental wins" but weakest on feasibility compliance. |

---

## COMPARATIVE ANALYSIS

### Coverage of Required Skills
- **Option 1**: Balanced coverage; Q1 (Terraform + Azure), Q2 (DR), Q3 (Azure + DR)
- **Option 2**: Strong and direct; Q1 (Terraform), Q2 (DR), Q3 (Azure); Rubrik specificity is a plus
- **Option 3**: Good coverage but Q1 is multi-part, making the distribution feel forced

### Alignment with Job Context
- **Option 1**: Datacenter exit narrative is general but solid
- **Option 2**: Rubrik backup failure and operational triage align most closely with job notes
- **Option 3**: "Incremental wins" and "low-automation team mentoring" theme is strong but Q1 overcomplexifies

### Compliance with ALL_WRITTEN Scope Budget
- **Option 1**: Full compliance; 3 single-part questions, 1-2 sentence answers
- **Option 2**: Full compliance; 3 single-part questions, 1-2 sentence answers
- **Option 3**: Partial non-compliance; Q1 is effectively a 2-part question ("identify two issues" + "changes for each")

### Question Answerability & Time
- **Option 1**: All questions are quick conceptual checks (< 5 minutes total)
- **Option 2**: All questions are quick, Q2 on Rubrik is especially well-scoped (< 5 minutes total)
- **Option 3**: Q1 could take 10-15 minutes depending on regulatory depth required; Q2 and Q3 are quick

---

## SELECTION RATIONALE

**Winner: OPTION 2** (Score: 18/20)

### Why Option 2
1. **Strictest compliance with ALL_WRITTEN scope**: All three questions are genuinely single-part, answerable in 1-2 focused sentences each
2. **Best job context alignment**: Rubrik backup job failure detection directly matches the job notes mentioning "Rubrik backup alert triage"
3. **Superior feasibility**: No question risks exceeding time budget; all are quick conceptual sanity checks
4. **Operational grounding**: Q1's Terraform state backend is a real operational risk in shared teams; Q2's Rubrik failure is a real triage challenge; Q3's networking is a real failover debugging scenario
5. **Skill coverage**: Terraform (Q1—strong), Azure (Q3—specific), DR (Q2, Q3—high relevance, with Q2 being pure DR)

### Why Not Option 1 (Close, 18/20)
- Slightly less direct job context alignment (no Rubrik mention)
- Q3 conflates Azure + DR rather than cleanly separating skill testing
- Otherwise excellent; the margin between Options 1 and 2 is minimal

### Why Not Option 3 (Score: 11/20)
- Q1 violates single-part question constraint ("identify two issues + state changes for each" is a 2x2 task)
- Risk of exceeding time budget due to regulatory compliance depth in Q1
- While thematic strength is high, feasibility compliance is the primary evaluation factor for ALL_WRITTEN

---

## FINAL SELECTION

**Selected: Option 2 — "Infrastructure Triage: Backup Automation & DR Validation"**

This option best balances strict compliance with the ALL_WRITTEN scope budget, direct alignment with the stated job context (especially Rubrik triage), and achieves full coverage of all three required skills with well-scoped, single-part questions that respect candidate time constraints.
