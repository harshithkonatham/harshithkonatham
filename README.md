# Hi, I'm Harshith 👋

**Software Engineer: DevOps, Cloud & Secure Payments** · MSc Data Science, Middlesex University · London, UK

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/harshith-konatham/) [![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:harshithsairamyadav@gmail.com) [![X](https://img.shields.io/badge/X-black.svg?logo=X&logoColor=white)](https://x.com/hxrsxith) [![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?logo=Instagram&logoColor=white)](https://www.instagram.com/harshithkonatham__/)

I build secure, well-tested services and the pipelines that ship them: Python and FastAPI,
Docker and Kubernetes, GitHub Actions with security gates, Terraform on AWS, and data
pipelines with DuckDB and scikit-learn. I also build AI-powered developer tools with Claude.
I'm looking for a graduate **Software Engineer / DevOps** role in the UK.

## 💫 About Me

- 🔭 **Currently working on:** a Secure Payments API with a DevSecOps pipeline (7 security scanners, SBOM, Kubernetes canary releases) and AI tools that triage security findings with Claude
- 👯 **Looking to collaborate on:** open-source DevOps, platform and security tooling (CI/CD pipelines, Kubernetes, Terraform, AI developer tools)
- 🤝 **Looking for help with:** Java and Spring Boot best practices, as I build my first Java payments service
- 🌱 **Currently learning:** Java, Spring Boot and Kafka, the tools behind large-scale payment systems
- 💬 **Ask me about:** CI/CD security gates, PCI DSS, Docker, Kubernetes, Terraform on AWS, and multi-agent LLM systems
- ⚡ **Fun fact:** my dissertation model first scored 100% accuracy. I traced it to a data leak, fixed it, and got an honest 0.65. I trust honest numbers over perfect ones.

## 💻 Tech Stack

**Languages:** ![Python](https://img.shields.io/badge/python-3670A0?style=flat&logo=python&logoColor=ffdd54) ![Bash Script](https://img.shields.io/badge/bash_script-%23121011.svg?style=flat&logo=gnu-bash&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=databricks&logoColor=white) ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=flat&logo=javascript&logoColor=%23F7DF1E) ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=flat&logo=html5&logoColor=white)

**DevOps & Cloud:** ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=flat&logo=githubactions&logoColor=white) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=flat&logo=kubernetes&logoColor=white) ![Argo](https://img.shields.io/badge/Argo%20Rollouts-EF7B4D?style=flat&logo=argo&logoColor=white) ![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=flat&logo=terraform&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=flat&logo=amazon-aws&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=Prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/grafana-%23F46800.svg?style=flat&logo=grafana&logoColor=white)

**Backend & Data:** ![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=flat&logo=fastapi) ![Flask](https://img.shields.io/badge/flask-%23000.svg?style=flat&logo=flask&logoColor=white) ![RabbitMQ](https://img.shields.io/badge/rabbitmq-FF6600?style=flat&logo=rabbitmq&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-black?style=flat&logo=JSON%20web%20tokens) ![Gunicorn](https://img.shields.io/badge/gunicorn-%23298729.svg?style=flat&logo=gunicorn&logoColor=white) ![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=flat&logo=mysql&logoColor=white) ![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=flat&logo=sqlite&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat&logo=duckdb&logoColor=black) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=flat&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=flat&logo=numpy&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=flat&logo=scikit-learn&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=flat&logo=Matplotlib&logoColor=black)

**Testing, AI & Tools:** ![Pytest](https://img.shields.io/badge/pytest-%23ffffff.svg?style=flat&logo=pytest&logoColor=2f9fe3) ![Claude](https://img.shields.io/badge/Claude%20API-191919?style=flat&logo=anthropic&logoColor=white) ![Git](https://img.shields.io/badge/git-%23F05033.svg?style=flat&logo=git&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat&logo=postman&logoColor=white)

Security scanning in CI: Semgrep · Bandit · CodeQL · Gitleaks · pip-audit · Checkov · Grype · SBOM

## 🚀 Featured Projects

**[Secure Payments API](https://github.com/harshithkonatham/devops-ai-toolkit/tree/main/projects/payments-api)**: a card-transactions service built to show a secure software lifecycle end to end

- Card numbers are never stored or logged (last 4 digits + HMAC fingerprint); JWT auth with per-user authorisation; idempotent payments
- Transactional outbox → **RabbitMQ** → risk-monitor consumer, with idempotent processing and a dead-letter queue
- CI gates: pytest (≥90% coverage, 110+ tests), Semgrep, Bandit, CodeQL, Gitleaks, pip-audit, Checkov, Grype + SBOM, then deploy to Kubernetes and run end-to-end tests
- **Terraform** for AWS (KMS, ECR, CloudWatch, Secrets Manager, GitHub OIDC), canary releases with **Argo Rollouts**, Prometheus alerts, a Grafana dashboard, runbooks and a **PCI DSS v4.0** control mapping

**[Security Triage Bot](https://github.com/harshithkonatham/security-triage-bot)**: Claude sorts security-scanner findings into real issues, false alarms and "needs a human"

- Reads SARIF from any scanner, merges duplicates across tools, and shows Claude a numbered excerpt of the flagged code
- Guardrails: secrets redacted before code leaves the machine, prompt-injection checks, and verdicts without valid evidence are downgraded
- Scored against a labelled benchmark on *dangerous dismissals*; 57 tests, strict mypy, CI with security scans

**[Agentic Data Analyst](https://github.com/harshithkonatham/agentic-data-analyst)**: a team of Claude agents that analyses any CSV like a data team

- **Planner → Analyst → Reviewer** agents built on the Anthropic SDK (tool runner + structured outputs)
- Every number comes from a real tool and every finding must cite evidence; the Reviewer rejects overclaims
- Offline mode runs without an API key; 20 tests, ~97% coverage

**[Flight Delay Prediction](https://github.com/harshithkonatham/flight-delay-prediction)**: my MSc dissertation, rebuilt as a data pipeline and prediction API

- **2.24M US flights** ingested with DuckDB into Parquet, with 14 data-quality checks
- Found and fixed target leakage (100% "accuracy" → an honest ROC-AUC of 0.65 on unseen later dates)
- FastAPI service in a hardened container; 60 tests at 98% coverage

**More:** [Edge IoT Anomaly Agent](https://github.com/harshithkonatham/edge-iot-anomaly-agent) (streaming anomaly detection + Claude diagnosis) · [AI DevOps Agents](https://github.com/harshithkonatham/devops-ai-toolkit/tree/main/tools/ai-agents) (AI PR reviewer, incident responder, CrewAI team) · [Flask Task Manager](https://github.com/harshithkonatham/flask-task-manager) (secure, containerised Flask app)

## 📊 GitHub Stats

![](https://github-readme-stats.shion.dev/api?username=harshithkonatham&theme=dark&hide_border=false&include_all_commits=true&count_private=true)<br/>
![](https://streak-stats.demolab.com/?user=harshithkonatham&theme=dark&hide_border=false)<br/>
![](https://github-readme-stats.shion.dev/api/top-langs/?username=harshithkonatham&theme=dark&hide_border=false&include_all_commits=true&count_private=true&layout=compact)

## 🎓 Education & Certifications

- **MSc Data Science with Integrated Placement**, Middlesex University, London (Jan 2025 – Jan 2027, expected). Dissertation: *Airline Flight Delay Prediction*
- **BTech Electronics & Communication**, Sir C R Reddy College of Engineering, India (2020 – 2024): First Class Honours; President, IETE Student Chapter
- **Certifications:** AWS Cloud Foundations (Eduskills) · Pega CSA / CSSA (trainee)
