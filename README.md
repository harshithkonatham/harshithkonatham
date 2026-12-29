## Hi, I'm Harshith 👋

**Software Engineer: DevOps, Cloud & Secure Payments** · MSc Data Science, Middlesex University · London, UK

[![LinkedIn](https://img.shields.io/badge/LinkedIn-harshith--konatham-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/harshith-konatham/)

I build secure, well-tested services and the pipelines that ship them: Python and
FastAPI, Docker and Kubernetes, GitHub Actions with security gates, Terraform on AWS,
and data pipelines with DuckDB and scikit-learn. I also build AI-powered developer tools
with Claude (Anthropic) and OpenAI models. I'm looking for a graduate
**Software Engineer / DevOps** role in the UK.

- 🔒 **Focus:** secure software delivery for payments and regulated systems (PCI DSS)
- 🌱 **Currently learning:** Java and Spring Boot
- 🤝 **Open to:** graduate Software Engineer, DevOps and Platform roles in the UK

### Featured projects

**[Secure Payments API](https://github.com/harshithkonatham/devops-ai-toolkit/tree/main/projects/payments-api)**: a card-transactions service built to show a secure software lifecycle end to end

- Card numbers are never stored or logged (last 4 digits + HMAC fingerprint); JWT auth with per-user authorisation; idempotent payments
- Transactional outbox → **RabbitMQ** → risk-monitor consumer, with idempotent processing and a dead-letter queue
- CI gates: pytest (≥90% coverage, 110+ tests), Semgrep, Bandit, CodeQL, Gitleaks, pip-audit, Checkov, Grype + SBOM, then deploy to Kubernetes and run end-to-end tests
- **Terraform** for AWS (KMS, ECR, CloudWatch, Secrets Manager, GitHub OIDC), canary releases with **Argo Rollouts**, Prometheus alerts with unit tests, a Grafana dashboard, runbooks and a **PCI DSS v4.0** control mapping

**[Security Triage Bot](https://github.com/harshithkonatham/security-triage-bot)**: Claude sorts security-scanner findings into real issues, false alarms and "needs a human"

- Reads SARIF from any scanner (Semgrep, Bandit, CodeQL, Checkov, Gitleaks), merges duplicates across tools, and shows Claude a numbered excerpt of the flagged code
- Guardrails: paths must stay inside the repo, secrets are redacted before code leaves the machine, prompt injection in code comments sends the finding to a human, and verdicts without valid evidence lines are downgraded
- Scored against a labelled benchmark where the key metric is *dangerous dismissals* (real issues called false alarms); 57 tests, strict mypy, CI with security scans

**[Agentic Data Analyst](https://github.com/harshithkonatham/agentic-data-analyst)**: a team of Claude agents that analyses any CSV like a data team

- **Planner → Analyst → Reviewer** agents built on the Anthropic SDK (tool runner + structured outputs)
- Every number comes from a real tool (pandas, scikit-learn); every finding must cite the tool call behind it, and the Reviewer flags overclaims before they reach the report
- Offline mode runs the same tools without an API key; 20 tests, ~97% coverage, CI with security scans

**[Flight Delay Prediction](https://github.com/harshithkonatham/flight-delay-prediction)**: my MSc dissertation, rebuilt as a data pipeline and prediction API

- Ingests **2.24M US flights** from public BTS data into Parquet with DuckDB, with 14 data-quality checks
- Found and fixed target leakage in the original notebook (100% "accuracy" → an honest ROC-AUC of 0.65 on unseen later dates)
- FastAPI prediction service in a hardened container; 60 tests at 98% coverage; CI with security scans and a container smoke test

**[Edge IoT Anomaly Agent](https://github.com/harshithkonatham/edge-iot-anomaly-agent)**: predictive maintenance for industrial motors (combines my ECE degree with data science)

- Streaming detector (robust z-score + stuck-sensor check) small enough for an edge gateway; sensor history in **DuckDB**
- A Claude agent investigates each incident with SQL tools, fleet comparison and maintenance runbooks, and returns a schema-validated diagnosis
- Simulated fleet with injected faults gives ground truth: 100% recall and precision on the baseline scenarios, scored in CI

**[AI DevOps Agents](https://github.com/harshithkonatham/devops-ai-toolkit/tree/main/tools/ai-agents)**: LLM-powered tools that take repetitive work off DevOps teams

- AI pull-request reviewer that runs in **GitHub Actions** and uses the **Claude API** (Anthropic SDK)
- Incident responder that triages alerts and drafts runbooks; a **CrewAI** team of DevOps agents
- [LLM-Ops model benchmark](https://github.com/harshithkonatham/devops-ai-toolkit/tree/main/tools/llm-ops) that compares models on quality, speed and cost per call

### Tech

| Area | Tools |
|---|---|
| Languages | Python, SQL, Bash, JavaScript · *learning Java* |
| Backend & messaging | FastAPI, REST APIs, RabbitMQ, SQLite / MySQL |
| CI/CD & DevSecOps | GitHub Actions, Docker, Kubernetes (Kustomize, kind), Argo Rollouts, Semgrep, Bandit, CodeQL, Gitleaks, pip-audit, Grype, Checkov, SBOM |
| Cloud & IaC | AWS (EC2, S3, IAM, VPC, CloudWatch, KMS, ECR, Secrets Manager), Terraform, GitHub OIDC |
| Observability | Prometheus, Grafana, structured logging |
| Data & ML | Pandas, NumPy, DuckDB, Parquet, scikit-learn, Matplotlib |
| Testing & quality | pytest (unit, integration, e2e), coverage gates, mypy, Ruff |
| AI & LLMs | Claude API (Anthropic SDK: tool use, structured outputs, multi-agent workflows), OpenAI API, CrewAI, LangChain, LiteLLM, Ollama |
| AI-assisted development | Claude Code, GitHub Copilot (with human review of all output) |

### Education

- **MSc Data Science with Integrated Placement**, Middlesex University, London (Jan 2025 – Jan 2027, expected): Machine Learning Foundations, Applied Data Analytics, Big Data Systems, Cloud Architecture. Dissertation: *Airline Flight Delay Prediction*
- **BTech Electronics & Communication**, Sir C R Reddy College of Engineering, India (2020 – 2024): First Class Honours; elected President of the IETE Student Chapter

### Certifications

AWS Cloud Foundations (Eduskills) · Pega CSA / CSSA (trainee)
