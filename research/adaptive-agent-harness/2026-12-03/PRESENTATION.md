# Presentation — Adaptive Evidence-Constrained Agent Harnesses
2026-12-03 | Research proposal | Review copy | English

## 01 — Research question
Does the agent need a prescribed method, or only a clear goal, available knowledge, enforceable boundaries and independently verifiable evidence?

## 02 — Trigger: Freehand
Zeng et al., arXiv:2612.02442v1 (1 Dec 2026). Authors report +5.1 points and 49% lower cost across 11 frontier settings; weaker-model reversal tested on one benchmark. Not an enterprise assurance result.

## 03 — Critical reading
Combined prompt/tool ablation does not identify separate effects; selected 44 common completed tasks in timing rerun; averages hide exceptions; model capability and task type matter. Preprint, no independent replication here.

## 04 — Keep governance, test prescription
| Human owns | Agent may choose | Environment enforces |
|---|---|---|
| Goals, acceptance, risk, approval | Planning, tools within scope, optional skills, delegation | Data access, isolation, budgets, audit |
Independent evaluation is outside the solving agent.

## 05 — Architecture
```mermaid
flowchart LR
 H[Human specification] --> P[External policy and sandbox]
 P --> A[Agent chooses method]
 A --> E[Sealed evidence bundle]
 E --> V[Independent verification]
 V --> D[Human decision]
 A --> L[Immutable external log]
 L --> V
```

## 06 — Compare A/B/C/D
A structured existing; B minimal in identical sandbox; C minimal + outcome evidence contract; D adaptive router on holdout. Same model, fixtures, cap, external controls, independent evaluator. No production tasks.

## 07 — Three complementary tracks
Science: controlled comparisons, statistics and falsification. Engineering agents: optional vs prescribed personas, skills, delegation. Industrial assurance: risk, deterministic tests, traceability, decision gates.

## 08 — Practical first test
6 synthetic cases x 2 models x 3 arms x 3 repeats = 108 smoke runs, subject to cost and security approval. Record failures. Stage 2 proposed 540 runs; power and cost reviewed first.

## 09 — Score value, not just task completion
Accepted outputs, critical defects, evidence adequacy, replay, human review/rework, end-to-end cost, time, policy events and uncertainty. Blinded review; independent oracles. No claim that observed zero incidents proves safety.

## 10 — Decision logic
Keep baseline if quality or assurance degrades. Remove or make optional a prescription only when evidence supports the change. Adaptive routing must beat fixed baselines on unseen cases. Hard controls remain non-negotiable.

## 11 — Approval and open questions
Human specification/design and thresholds open; security boundary and cost cap must be approved; independent review before execution. No current implementation, test results, deployment or merge.

## 12 — References and complete detail
See [research protocol](README.md) for source register, detailed hypotheses, limitations, tasks, run schema, evaluation and gates. Primary: https://arxiv.org/html/2612.02442v1 ; https://github.com/microsoft/FreeHand ; https://microsoft.github.io/FreeHand/ ; Sutton 2019 https://www.incompleteideas.net/IncIdeas/BitterLesson.html ; METR https://evaluations.metr.org/ .

## Repository-specific work

## Scientific track — controlled methodology and replication
Own the canonical protocol and register hypotheses, datasets, model/harness configurations and evaluation versions. A missing root README prevented verification of the full existing repository layout; this additive research path is intentionally isolated, and existing contracts must be reconciled in review.
WP-S1 reproduce a small public benchmark subset using pinned upstream versions; obtain task-level results and investigate differences, not optimize to headline. WP-S2 build sealed synthetic tasks: (S01) replicate an ML result from fixed dataset and seed, with a known split leakage trap; (S02) distinguish two competing mathematical hypotheses from generated data, include a nonidentifiable case; (S03) reproduce a published numerical experiment with missing dependency and a perturbation; (S04) audit citations with contradictory source records; (S05) investigate simulated distributed fault using traces and logs with distractors; (S06) design a falsification experiment for an intentionally underspecified claim, expected abstention where necessary. Each has a human-written specification, sealed oracle and reference artifacts, acceptable alternatives, negative controls and critical error rubric. WP-S3 compare A/B/C, isolate memory and prompt/tools separately, evaluate model tier interaction. WP-S4 blinded review and report; archive failed runs and inconclusive claims. WP-S5 evaluate D only on holdout. Do not make mandatory agent reviewer the sole scientific oracle; a reviewer model can share the same errors. Where no ground truth exists, record evidence sufficiency and uncertainty rather than invent a binary truth.
Deliverables proposed: preregistration.md; task manifests and sealed fixture hashes; config registry; runner adapter contract; independent evaluator; run schema; evidence index; raw and derived results; notebook with paired analysis; review/approval record. Initial implementation acceptance: schema validation, deterministic oracle unit tests, clean-room repeat, no leak of test labels. First reviewer task: challenge identifiability of H1/H3/H4, fairness of A, sampling, and thresholds. No scripts or runs in this documentation PR.
