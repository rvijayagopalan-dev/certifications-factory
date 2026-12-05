# PhD-level research track

This track extends the professional exam syllabus. It is enrichment, not official exam scope.

## 1. Agent cognition and decision theory
**Foundations:** partially observable Markov decision processes, planning, uncertainty estimation, calibration, bounded rationality, tool-use policies, reward hacking and stopping criteria.

**Research questions**
- How should an agent estimate whether it has enough evidence to act?
- When does explicit planning improve task success, and when does it add latency or brittleness?
- How should confidence and abstention thresholds vary with action risk?

**Experiments:** compare direct tool selection, plan-then-execute and bounded replanning on a fixed task suite. Measure success, cost, latency and unsafe action rate.

## 2. Memory, knowledge and retrieval
**Foundations:** episodic and semantic memory, retrieval-augmented generation, embedding geometry, hybrid retrieval, reranking, provenance, temporal validity, data minimization and retention.

**Research questions**
- What is the utility/privacy frontier for long-term agent memory?
- How should temporal freshness and source authority influence retrieval?
- How can retrieval confidence be calibrated to support abstention?

**Experiments:** compare chunking, dense/hybrid retrieval and reranking on a versioned corpus. Measure recall@k, precision@k, answer faithfulness, stale-source rate and access-control leakage.

## 3. Multi-agent coordination
**Foundations:** distributed systems, task decomposition, delegation, message contracts, shared state, consensus analogies, idempotency, partial failure and coordination cost.

**Research questions**
- Under which task structures does agent specialization outperform a single agent?
- How does coordination overhead scale with number of agents and handoffs?
- What protocol semantics are needed for retries and duplicate messages?

**Experiments:** single-agent baseline vs sequential vs parallel vs graph orchestration. Measure quality, wall-clock latency, token cost, failure propagation and reproducibility.

## 4. Evaluation and assurance science
**Foundations:** construct validity, benchmark contamination, inter-rater reliability, evaluator bias, calibration, causal attribution, red teaming, distribution shift and online evaluation.

**Research questions**
- Which metrics are valid proxies for real business task completion?
- How should model-based graders be calibrated against expert judgments?
- What evidence is required to claim a release is safer than its predecessor?

**Experiments:** build a stratified golden set, compare deterministic and model-based graders, estimate disagreement and confidence intervals, and test release gates under adversarial cases.

## 5. Agent security and trustworthy autonomy
**Foundations:** prompt injection, confused deputy, capability security, identity delegation, least authority, sandboxing, data exfiltration, policy composition and human oversight.

**Research questions**
- How can a policy envelope constrain probabilistic planning?
- Which controls must be independent of the model to remain effective under prompt injection?
- How should authority be attenuated across multi-agent delegation?

**Experiments:** threat-model a synthetic enterprise workflow; inject malicious retrieved content; verify that authorization, destination allowlists and approval controls prevent the action.

## 6. Economics and operational intelligence
**Foundations:** token economics, latency budgets, model routing, caching, capacity, SLOs, incident response, value realization and cost per successful task.

**Research questions**
- How should model routing optimize expected utility under quality and latency constraints?
- What is the marginal value of additional reasoning or retrieval?
- How can agent systems be costed per successful business outcome rather than per request?

**Experiments:** compare model tiers and caching strategies on a fixed benchmark. Report cost per successful task, p50/p95 latency, quality and risk.

## Research deliverable
A reproducible technical report with hypothesis, related work, method, dataset, experiment configuration, results, limitations, architecture implications and a prioritized future-work agenda. Do not claim novelty without a literature review.
