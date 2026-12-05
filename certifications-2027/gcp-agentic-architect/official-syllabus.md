# Official exam syllabus mapping

**Source of truth:** [Google Cloud Professional Agentic Architect exam guide](https://services.google.com/fh/files/misc/professional_agentic_architect_exam_guide_english.pdf). Reviewed 5 December 2026.

## Assessment format

- Proctored multiple-choice examination: 2 hours, 50–60 questions.
- Registration fee: USD 200 plus applicable tax.
- Credential validity: 1 year.
- No formal prerequisites; Google recommends 3+ years building, testing, deploying and managing cloud solutions, including 1+ year building agentic solutions on Google Cloud.
- Hybrid credential: passing the multiple-choice exam is followed by two distinct hands-on labs delivered through Google Skills. The GA FAQ says candidates have two months from lab eligibility to complete both labs.
- Passing the multiple-choice exam alone does not award the credential.

Verify current scheduling, language, fees, retake and lab-window details on the official certification page and FAQ before booking.

## Domains and official weights

| # | Domain | Weight |
|---|---|---:|
| 1 | Building agents using low-code tools | ~13% |
| 2 | Using coding agents for application development | ~17% |
| 3 | Developing custom agents | ~33% |
| 4 | Evaluating and deploying agentic workflows | ~22% |
| 5 | Securing and governing agentic workflows | ~15% |
| | **Total** | **~100%** |

## Detailed topic mapping

### 1. Building agents using low-code tools (~13%)
- Configure state-based workflows (pages, transition routes, event handlers) using Gemini Enterprise Workflow Builder and Customer Experience Agent Studio (CX Agent Studio).
- Create system instructions and in-console prompt templates, including few-shot and chain-of-thought examples.
- Securely connect and query proprietary enterprise sources using Gemini Enterprise and Agent Search.
- Ingest and process unstructured multimodal data such as video, audio and images.

### 2. Using coding agents for application development (~17%)
- Configure coding agents with MCP servers, custom skills and tools (examples include Antigravity and Claude Code on Google Cloud).
- Use secure sandboxes such as GKE, Cloud Workstations and Antigravity.
- Apply coding agents to refactor source code, optimize execution runtimes and patch application-layer vulnerabilities.
- Create skills, plugins, extension hooks, rules and subagents using Antigravity.
- Augment Antigravity with Agents CLI to build, scale, govern and optimize deployed agents.

### 3. Developing custom agents (~33%)
- Select and configure LLM/SLM, self-hosted/SaaS and OSS/proprietary models considering cost, security and architecture.
- Build custom agents using open-source libraries such as Agent Development Kit (ADK).
- Configure sessions and memory, including Agent Platform Memory Bank and managed sessions.
- Configure skills using Agents CLI, including plugins and agent versus human mode.
- Design, configure and manage RAG and vector retrieval: embedding models, similarity scoring and reranking, using services such as Vector Search and Agent Retrieval.
- Configure agent permissions, including Agent Identity.
- Use Agent Registry and Google Cloud MCP servers for prebuilt/custom capabilities, managed databases, APIs and third-party SaaS integrations.
- Orchestrate with MCP and Agent2Agent (A2A).
- Select and coordinate sequential, parallel and graph workflows, handoffs, Agent Identity, Agent Registry, Agent Runtime and agent policies.

### 4. Evaluating and deploying agentic workflows (~22%)
- Create evaluation test sets with golden data, prompts and edge cases.
- Create continuous evaluation pipelines for tool execution against explicit success criteria.
- Select ADK evaluation tooling (evalset), Agent Platform Gen AI evaluation service and custom autoraters.
- Evaluate response and retrieval quality against golden datasets.
- Select Agent Runtime, Cloud Run or GKE based on use case, requirements and cost.
- Troubleshoot drift, tool invocation latency, reasoning loops and system failures.
- Monitor and optimize performance, reliability and cost; identify logic errors, latency bottlenecks and hallucinations.

### 5. Securing and governing agentic workflows (~15%)
- Implement authentication and secure tool execution, including OAuth 2.0 for agent-to-tool API calls.
- Configure Principal Access Boundary (PAB) policies using Agent Identity.
- Configure Agent Gateway to monitor traffic and track agents.
- Design governance and policy enforcement using Agent Registry and Model Armor.
- Design safety frameworks and guardrails using Agent Gateway, Model Armor and human-in-the-loop (HITL).
- Configure secure data access and identity propagation using Agent Gateway and Agent Registry.

## Named tools in the official guide

ADK; Agent Gateway; Agent Identity; Agent Registry; Agent Retrieval and Vector Search; Agent Runtime (formerly Agent Engine); Agent Search (formerly Vertex AI Search); A2A and MCP; Agents CLI in Agent Platform; Antigravity (CLI, SDK, App); BigQuery; Cloud Run; Cloud SQL; Cloud Storage; Firestore; Gemini Enterprise; Gemini LLMs; Gen AI evaluation service; Cloud Logging; Cloud Trace; GKE; Memorystore for Redis; Model Armor; MCP servers; Model Garden; RAG Engine; Sensitive Data Protection; Skill Registry; Workflow Builder (formerly Agent Designer).

## Scope governance

- The five domain names, approximate weights and bullet topics above are official exam-guide scope.
- Research seminars, implementation exercises, diagrams, capstone and academy practice questions are supplemental.
- Google’s post-exam certification labs are distinct from this academy’s labs.
- Product names, APIs, availability and exam details can change. Recheck official sources before implementation and booking.

## Primary sources
- [Official exam guide PDF](https://services.google.com/fh/files/misc/professional_agentic_architect_exam_guide_english.pdf)
- [Certification page](https://cloud.google.com/learn/certification/agentic-architect)
- [Official certification FAQ](https://support.google.com/cloud-certification/answer/18080541)
- [Google Skills learning path](https://www.skills.google/paths/4525)
