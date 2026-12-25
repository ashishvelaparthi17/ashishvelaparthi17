# Hi there 👋 I'm Ashish Velaparthi

Software Engineer focused on **Backend & AI Systems**: I build reliable backend systems for AI, so automated decisions are safe, measurable and affordable.

- 🛡️ Currently building **production AI services for insurance compliance**: automated decisions, human review for high-risk cases, and full audit trails
- 🧠 Built **[claimcascade](https://github.com/ashishvelaparthi17/claimcascade)**: an LLM cascade that sends each request to the cheapest model that can handle it safely
- 🧪 Built **[agentmisstep](https://github.com/ashishvelaparthi17/agentmisstep)**: breaks an AI agent's tools on purpose, then checks whether it did the right thing and reported it truthfully
- 🎓 M.S. Information Technology, Arizona State University

---

## 💼 What I do now (Backend & AI Systems in Insurance)
I work end to end on AI-assisted decision workflows, from the APIs to the agents to production operations.

**AI & Agents**
- Design **multi-agent workflows** with **RAG** over policy and reference data, so decisions are grounded and explainable
- Route anything uncertain or high-risk to **human-in-the-loop review** instead of guessing
- Add **guardrails, tracing and audit trails** so every automated decision can be explained later

**Backend (APIs & Workflows)**
- Build **Python + FastAPI** services for high-stakes transaction workflows, with clear error handling and status tracking
- Design **event-driven AWS** workflows (Lambda, API Gateway, EventBridge, S3) backed by DynamoDB and RDS
- Use **Redis caching** to cut redundant database calls and keep APIs fast

**Production Engineering**
- Ship **observability** from day one: structured logs, metrics, traces, alerts

---

## 🚀 What I'm building (Reliable, affordable LLMs)

### [agentmisstep](https://github.com/ashishvelaparthi17/agentmisstep): fault-injection tests for AI agents
- Breaks one tool at a time (**timeouts, outages, pending actions, cut-off data, injected instructions**) and compares what the agent *said* with what *really changed*
- Verdicts come from a log of real changes, so there is **no AI judge** to trust
- **Results on 1,680 runs of Qwen2.5-7B:** correct outcomes under faults went from **43%** to **76%** with a small code guard (idempotent retries, "done" checked against the record). A more careful prompt alone reached **44%**
- **Known gap:** the guard does nothing about injected instructions or made-up amounts
- A **CI gate** with significance tests, so builds fail on real drops and not on noise

### [claimcascade](https://github.com/ashishvelaparthi17/claimcascade): cost-aware claims intake on open models
- A **fine-tuned 1.5B model (LoRA)** handles routine claim messages, uncertain ones go to a **7B model**, and disagreements go to a **human**
- Routing thresholds are **calibrated against an error budget** on a validation split and reported once on a held-out test set
- **Labels-first synthetic data** with a quality gate, so training labels are never model guesses
- **Results on held-out test:** the fine-tuned 1.5B model routes **99.1%** of messages correctly with a **0.9%** critical error rate, vs **80.6%** and **14.1%** for the prompted 7B
- Production-shaped: **FastAPI** service that fails safe to human review, **Prometheus** metrics, **Docker**, CI on Python 3.11–3.13
- Runs entirely on a laptop at **$0** in API costs

**Next:** testing agentmisstep on more model families.

---

## 🧰 Tech Stack

### 👨‍💻 Languages
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-1F2937?style=for-the-badge&logo=postgresql&logoColor=white)

### 🤖 AI / LLM
![LoRA](https://img.shields.io/badge/LoRA%20Fine--tuning-6E40C9?style=for-the-badge)
![MLX](https://img.shields.io/badge/MLX-111111?style=for-the-badge&logo=apple&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=000)
![Amazon Bedrock](https://img.shields.io/badge/Amazon%20Bedrock-01A88D?style=for-the-badge&logo=amazonaws&logoColor=white)
![RAG](https://img.shields.io/badge/RAG%20Pipelines-1D4ED8?style=for-the-badge&logo=readthedocs&logoColor=white)
![Evals](https://img.shields.io/badge/LLM%20Evaluation-0F172A?style=for-the-badge)

### 🧩 Backend & Frameworks
![FastAPI](https://img.shields.io/badge/FastAPI-0B9688?style=for-the-badge&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-111111?style=for-the-badge&logo=flask&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![REST](https://img.shields.io/badge/REST%20APIs-0F172A?style=for-the-badge&logo=swagger&logoColor=white)

### 🗄️ Data, Databases & Messaging
![Postgres](https://img.shields.io/badge/Postgres-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

### ☁️ Cloud, Containers & CI/CD
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=black)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-0db7ed?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2671E5?style=for-the-badge&logo=githubactions&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)

### 🧪 Testing & Observability
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![CloudWatch](https://img.shields.io/badge/CloudWatch-FF9900?style=for-the-badge&logo=amazonaws&logoColor=black)

---

## 🎓 Certifications
- AWS Certified AI Practitioner
- AWS Certified Developer – Associate

---

## 📊 GitHub Stats
![](https://github-readme-stats.vercel.app/api/top-langs/?username=ashishvelaparthi17&theme=dark&hide_border=false&layout=compact)

---

## 🌐 Links
- Portfolio: https://ashishvelaparthi17.github.io
- LinkedIn: https://www.linkedin.com/in/ashishv01
