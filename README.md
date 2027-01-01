<p align="center">
  <img src="assets/banner.gif" width="100%" alt="Manjunath Hanmantgad — AI Solutions Architect. Animated network of documents, retrieval, agents, evaluation and production layers.">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Experience-12_years-0f172a?style=flat-square&labelColor=1e293b" alt="12 years">
  <img src="https://img.shields.io/badge/Microsoft_Certified-Azure_AI_Engineer_(AI--102)-0078D4?style=flat-square&logo=microsoftazure&logoColor=white&labelColor=1e293b" alt="Azure AI Engineer AI-102">
  <img src="https://img.shields.io/badge/Focus-Agents_·_RAG_·_Document_AI_·_LLMOps-a78bfa?style=flat-square&labelColor=1e293b" alt="Focus areas">
</p>

I'm an AI solutions architect with **12 years in software engineering, enterprise systems and machine learning**. My work sits where AI meets real business processes: documents that have to reconcile, approvals that have to be auditable, and knowledge that has to respect who is allowed to see it.

The repositories below are open, runnable reference implementations of the patterns I care about. Each one starts locally with no API key, ships with tests and evaluation, and documents a path to production on Azure.

<p align="center">
  <img src="assets/build-stack.gif" width="100%" alt="How I build: five layers — data and documents, retrieval, agents, evaluation, production — with a light scan rising through them.">
</p>

## Featured work

<table>
  <tr>
    <td colspan="2">
      <a href="https://github.com/manjunath-hanmantgad/shipment-document-check"><img src="assets/projects/shipment.jpg" width="100%" alt="Shipment Document Check"></a>
      <h3><a href="https://github.com/manjunath-hanmantgad/shipment-document-check">Shipment Document Check</a></h3>
      An AI agent reviews an export trade-document pack through six typed WebMCP tools, while the application enforces who owns each document. Exporter documents get staged fixes that a person approves, bank- and carrier-issued documents stay locked, and ambiguous cases go back to a human. Document text is treated as untrusted, so prompt injection cannot change permissions.
      <br><br>
      <code>WebMCP</code> <code>React</code> <code>TypeScript</code> <code>Zod</code> <code>Playwright</code> &nbsp;·&nbsp; 55 unit tests · 12 end-to-end journeys · <a href="https://shipment-document-check-mhanmantfreebi-1870.vercel.app/">live demo</a> · <a href="https://www.youtube.com/watch?v=cwXs5d_mGE0">video</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/manjunath-hanmantgad/ProcurementAi"><img src="assets/projects/procureai.jpg" width="100%" alt="ProcureAI"></a>
      <h3><a href="https://github.com/manjunath-hanmantgad/ProcurementAi">ProcureAI</a></h3>
      Five specialist agents (policy, vendor, budget, risk, approval) validate purchase requests. Decisions cite the exact policy clause, PII is masked before analysis, and every action is audited. Capabilities are exposed as MCP tools with A2A agent cards.
      <br><br><code>Multi-agent</code> <code>MCP</code> <code>A2A</code> <code>FastAPI</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/manjunath-hanmantgad/multi-agent-orchestration"><img src="assets/projects/orchestration.jpg" width="100%" alt="Multi-Agent Orchestration Platform"></a>
      <h3><a href="https://github.com/manjunath-hanmantgad/multi-agent-orchestration">Multi-Agent Orchestration</a></h3>
      LangGraph workflows that pause for a human decision, checkpoint their state, survive restarts and resume only when a reviewer decides. Pluggable workflow modules and an immutable audit trail.
      <br><br><code>LangGraph</code> <code>Human-in-the-loop</code> <code>Anthropic</code> <code>OpenAI</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/manjunath-hanmantgad/enterprise-rag"><img src="assets/projects/enterprise-rag.jpg" width="100%" alt="Enterprise RAG"></a>
      <h3><a href="https://github.com/manjunath-hanmantgad/enterprise-rag">Enterprise RAG</a></h3>
      Knowledge search where role-based access is enforced before retrieval, so restricted documents never enter the candidate set. Every answer cites document, chunk and score; evaluation tracks pass rate, citation coverage and leakage.
      <br><br><code>RAG</code> <code>Azure AI Search</code> <code>Entra ID</code> <code>Evaluation</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/manjunath-hanmantgad/document-intelligence-workbench"><img src="assets/projects/document-intelligence.jpg" width="100%" alt="Document Intelligence Workbench"></a>
      <h3><a href="https://github.com/manjunath-hanmantgad/document-intelligence-workbench">Document Intelligence Workbench</a></h3>
      Invoice and contract extraction with per-field confidence, business rules that must reconcile, and a review queue that surfaces only the records a person needs to check.
      <br><br><code>Document AI</code> <code>Validation rules</code> <code>Review queue</code> <code>Audit log</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/manjunath-hanmantgad/llm-observation-tool"><img src="assets/projects/llm-observatory.jpg" width="100%" alt="LLM Observatory"></a>
      <h3><a href="https://github.com/manjunath-hanmantgad/llm-observation-tool">LLM Observatory</a></h3>
      A gateway that records latency, tokens, cost and quality for every LLM call, scores faithfulness and hallucination risk with LLM-as-judge, and opens incidents when thresholds are breached.
      <br><br><code>LLMOps</code> <code>Prometheus</code> <code>Multi-tenant RBAC</code> <code>Alerting</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/manjunath-hanmantgad/Fine_tuning_eval_pipeline"><img src="assets/projects/fine-tuning.jpg" width="100%" alt="Fine-Tuning and Evaluation Pipeline"></a>
      <h3><a href="https://github.com/manjunath-hanmantgad/Fine_tuning_eval_pipeline">Fine-Tuning & Evaluation Pipeline</a></h3>
      Dataset validation, token diagnostics, exports to OpenAI, Anthropic and Alpaca formats, and before/after evaluation reports, so the data step is measurable before any training run.
      <br><br><code>Datasets</code> <code>Evaluation</code> <code>Claude</code> <code>50 tests</code>
    </td>
  </tr>
</table>

## How I work

- **Measure before claiming.** Every system has an evaluation set, and quality is a number that is tracked over time.
- **Control access at the source.** Permissions are enforced before retrieval or tool use, not filtered out of an answer afterwards.
- **People approve consequential decisions.** Agents prepare the work; a human confirms what matters.
- **Leave a trail.** Every agent action, rule result and human decision is logged and can be replayed.
- **Local first, production ready.** Runs on a laptop with mock providers, then deploys with infrastructure as code, CI and monitoring.

## Toolbox

<p>
  <img src="https://skillicons.dev/icons?i=python,fastapi,azure,docker,kubernetes,postgres,githubactions,react,ts,pytorch,tensorflow&theme=dark" alt="Python, FastAPI, Azure, Docker, Kubernetes, PostgreSQL, GitHub Actions, React, TypeScript, PyTorch, TensorFlow">
</p>

**AI and data:** LangGraph · LangChain · Model Context Protocol · A2A · Azure OpenAI · Azure AI Search · Anthropic Claude · OpenAI · FAISS · Prometheus · SQLAlchemy · Pydantic

**Background:** enterprise software and SAP systems, machine learning on Azure, NLP and analytics. Earlier work: [Azure ML pipelines](https://github.com/manjunath-hanmantgad/Azure-MachineLearning-Pipeline) · [Natural language processing](https://github.com/manjunath-hanmantgad/Natural-language-Processing) · [Power BI](https://github.com/manjunath-hanmantgad/Power-BI)

---

<sub>The animations on this page were modelled and rendered in Blender. The systems shown here are personal reference builds that use fictional data.</sub>

<!-- OSS-UPSTREAM:START -->
## Upstream Open-Source Contributions

1 pull request merged, 2 in review, 4 code reviews given, across 3 upstream repositories.

### Merged

| Merged | Repository | Pull Request |
| :--- | :--- | :--- |
| 2026-12-28 | `Arize-ai/phoenix` | [fix(otel): emit file-endpoint credential warning in register and span processors (#19144)](https://github.com/Arize-ai/phoenix/pull/19144) |

### In review

| Opened | Repository | Pull Request |
| :--- | :--- | :--- |
| 2026-12-29 | `Arize-ai/phoenix` | [fix(otel): preserve OTLP env headers on gRPC when auth or client headers are set (#19261)](https://github.com/Arize-ai/phoenix/pull/19261) |
| 2026-12-28 | `Arize-ai/phoenix` | [fix(evals): avoid forced tool_choice for Anthropic targets via litellm provider (#19234)](https://github.com/Arize-ai/phoenix/pull/19234) |

### Code reviews given

- 2027-01-01: [docling-project/docling#6494](https://github.com/docling-project/docling/pull/6494#pullrequestreview-6581730618) COMMENT review on docling #6494 (cp1252 mojibake guard): rejects valid Icelandic and single-token Western cp1252 files; misses exception chaining
- 2026-12-30: [PrefectHQ/prefect#24747](https://github.com/PrefectHQ/prefect/pull/24747#pullrequestreview-6563553614) COMMENT review on Prefect #24747 (--start-at timezone probe): misses braced or space-padded numeric offsets; fixture calls Unix-only time.tzset()
- 2026-12-28: [Arize-ai/phoenix#19230](https://github.com/Arize-ai/phoenix/pull/19230#pullrequestreview-6533951507) COMMENT review on phoenix #19230 (evals rate limiter): token wait now counts against the executor timeout; default floor changes for 0.1 to 0.8 RPS
- 2026-12-28: [Arize-ai/phoenix#19231](https://github.com/Arize-ai/phoenix/pull/19231#pullrequestreview-6527324131) Review of phoenix-otel #19231: redundant lowercasing and a remaining gRPC drop of OTEL_EXPORTER_OTLP_HEADERS
<!-- OSS-UPSTREAM:END -->
