# Hi there 👋 I'm Ashish Velaparthi

Software Engineer (4.5+ years) focused on **Backend + Production AI**: building reliable, scalable systems and LLM applications that are safe to automate.

- 🛡️ Currently building **production AI services for insurance compliance**: automated decisions, human review for high-risk cases, and full audit trails
- 🧠 Building **[claimcascade](https://github.com/ashishvelaparthi17/claimcascade)**: an LLM cascade that sends each request to the cheapest model that can handle it safely
- 📍 Phoenix, AZ · M.S. Information Technology, Arizona State University

---

## 💼 What I do now (Backend & AI Engineering in Insurance)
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
- Earlier in my career: **Kafka** streaming at very high event volumes, **PySpark + Airflow** pipelines over terabytes of data, and **Go** microservices for real-time analytics

---

## 🚀 What I'm building (Reliable, affordable LLMs)

### [claimcascade](https://github.com/ashishvelaparthi17/claimcascade): cost-aware claims intake on open models
- A **fine-tuned 1.5B model (LoRA)** handles routine claim messages, uncertain ones go to a **7B model**, and disagreements go to a **human**
- Routing thresholds are **calibrated against an error budget** on a validation split and reported once on a held-out test set
- **Labels-first synthetic data** with a quality gate, so training labels are never model guesses
- **Results on held-out test:** the fine-tuned 1.5B model routes **99.1%** of messages correctly with a **0.9%** critical error rate, vs **80.6%** and **14.1%** for the prompted 7B
- Production-shaped: **FastAPI** service that fails safe to human review, **Prometheus** metrics, **Docker**, CI on Python 3.11–3.13
- Runs entirely on a laptop at **$0** in API costs

**Next:** testing tools for AI agents, and a retrieval-grounded assistant for production incidents.

---

## 🧰 Tech Stack

### 👨‍💻 Languages
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-1F2937?style=for-the-badge&logo=postgresql&logoColor=white)

### 🤖 AI / LLM
![LoRA](https://img.shields.io/badge/LoRA%20Fine--tuning-6E40C9?style=for-the-badge)
![MLX](https://img.shields.io/badge/MLX-111111?style=for-the-badge&logo=apple&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=000)
![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=for-the-badge)
![Amazon Bedrock](https://img.shields.io/badge/Amazon%20Bedrock-01A88D?style=for-the-badge&logo=amazonaws&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-111111?style=for-the-badge&logo=langchain&logoColor=white)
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
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-111111?style=for-the-badge&logo=apachekafka&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)
![Spark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)

### ☁️ Cloud, Containers & CI/CD
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=black)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-0db7ed?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326ce5?style=for-the-badge&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2671E5?style=for-the-badge&logo=githubactions&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-2C5263?style=for-the-badge&logo=jenkins&logoColor=white)

### 🧪 Testing & Observability
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![CloudWatch](https://img.shields.io/badge/CloudWatch-FF9900?style=for-the-badge&logo=amazonaws&logoColor=black)
![Splunk](https://img.shields.io/badge/Splunk-111111?style=for-the-badge&logo=splunk&logoColor=white)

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
