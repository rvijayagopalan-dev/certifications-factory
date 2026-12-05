# Academy hands-on lab guides

These are original academy exercises. They are not the distinct Google certification labs that become available after passing the proctored exam.

## Lab 1 — Low-code workflow and multimodal grounding
**Week:** 1 · **Domain:** 1

**Objective:** Design a service-resolution workflow with explicit state and controlled actions.

Tasks:
1. Define states: intake, classify, retrieve evidence, eligibility check, approval required, execute, resolve, escalate.
2. Define events, transition conditions, timeouts, retries and terminal states.
3. Write system instructions and a structured response contract.
4. Design access-preserving retrieval for proprietary documents.
5. Describe extraction and indexing for audio, video and image content.
6. Test missing evidence, conflicting documents, permission denial and timeout.

Acceptance: state diagram; prompt contract; test matrix; clear distinction between model decisions and deterministic policy.

## Lab 2 — Secure coding-agent sandbox
**Week:** 2 · **Domain:** 2

**Objective:** Configure a coding-agent workflow with restricted capabilities.

Tasks:
1. Define a read-only repository tool and a bounded test-runner tool.
2. Expose only required tools through an MCP server.
3. Run in an isolated development environment (GKE sandbox or Cloud Workstations, as appropriate).
4. Deny production network routes and production credentials.
5. Ask the agent to propose a patch for a deliberately seeded non-production issue.
6. Run tests, static analysis and human review; record the diff and evidence.

Acceptance: tool inventory, permissions matrix, sandbox policy, patch and test report. Never use production credentials or real customer data.

## Lab 3 — ADK agent with RAG and memory
**Week:** 3 · **Domain:** 3

**Objective:** Build a grounded enterprise knowledge agent.

Tasks:
1. Create a Python ADK project and a minimal agent using a supported Gemini model.
2. Add a typed search/retrieval tool over a small synthetic corpus.
3. Preserve document ID, title, version and access labels in retrieved evidence.
4. Compare chunking and retrieval configurations; create a small golden query set.
5. Add session state; separately specify what durable memory is justified, its retention and isolation.
6. Evaluate answer groundedness and retrieval relevance; test unknown-answer behavior.

Acceptance: runnable source, architecture diagram, eval dataset and report. Pin dependency versions and verify current ADK APIs from official docs.

## Lab 4 — Multi-agent orchestration
**Week:** 3 · **Domain:** 3

**Objective:** Compose specialist agents under an explicit coordinator.

Tasks:
1. Define coordinator, knowledge and policy specialists with narrow responsibilities.
2. Use sequential execution for dependent tasks and parallel fan-out for independent analysis.
3. Specify typed task contracts and evidence requirements.
4. Add deadlines, bounded retries, delegation-depth limits and idempotency for writes.
5. Describe MCP for tool/context access and A2A for agent-to-agent task exchange.
6. Inject a timeout and duplicate response; demonstrate graceful recovery.

Acceptance: sequence diagram, task contracts, failure-mode matrix and test logs.

## Lab 5 — Evaluation and production deployment
**Week:** 4 · **Domain:** 4

**Objective:** Build an evaluation release gate and deploy a non-production agent.

Tasks:
1. Create golden cases: common intents, edge cases, policy denials, malformed tool input and tool failures.
2. Define separate metrics for answer quality, retrieval quality, tool correctness, policy compliance, latency and cost.
3. Add deterministic assertions and calibrated model-based grading; sample for human review.
4. Fail the release if a safety metric regresses beyond the defined threshold.
5. Deploy to Cloud Run or GKE based on explicit workload requirements.
6. Instrument traces and logs; inspect model, retrieval and tool spans.

Acceptance: evaluation report, deployment instructions, release-gate behavior and operational dashboard specification.

## Lab 6 — Zero-trust agent governance
**Week:** 5 · **Domain:** 5

**Objective:** Demonstrate layered protection for a sensitive agent action.

Tasks:
1. Identify user, workload and delegated identities.
2. Define least-privilege IAM and applicable Agent Identity/PAB design.
3. Specify OAuth 2.0 token acquisition, scope, audience, expiry and revocation.
4. Define gateway policy, approved tool registry and Model Armor integration points.
5. Create a human approval step bound to an immutable action payload.
6. Test prompt injection in retrieved text, unauthorized destination, denied permission and gateway outage.

Acceptance: threat model, identity sequence, control matrix, audit-event schema and incident response steps.

## Cost and cleanup guardrails

- Use a dedicated sandbox project and non-sensitive synthetic data.
- Enable budgets and alerts before provisioning.
- Use least-privilege IAM and short-lived credentials.
- Avoid always-on clusters for short labs; prefer managed or ephemeral resources when appropriate.
- Record region, SKU, expected runtime and teardown steps.
- Delete test resources, images, buckets and logs only after retaining required evidence.
- Google Cloud usage may incur charges; consult the live pricing calculator and service quotas.
