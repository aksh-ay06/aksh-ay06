<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0B1220,45:0F3D5E,100:14B8A6&text=AKSHAY%20PATEL&fontColor=FFFFFF&fontSize=42&fontAlignY=36&desc=ML%20Engineer%20%E2%80%A2%20AI%20Engineer%20%E2%80%A2%20Data%20Scientist&descAlignY=58&descSize=17&animation=fadeIn" alt="Akshay Patel: ML Engineer, AI Engineer, Data Scientist"/>

<a href="https://akshayxcode.com"><img src="https://img.shields.io/badge/Portfolio-0F766E?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>
<a href="https://www.linkedin.com/in/aksh-ay06"><img src="https://img.shields.io/badge/LinkedIn-0F3D5E?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:akshaypatelnitb6@gmail.com"><img src="https://img.shields.io/badge/Email-134E4A?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>

</div>

## About

I build machine learning and LLM systems , recommenders, retrieval, and agents, and I spend much of my time on evaluation: held-out sets, baselines, and what each result actually costs. I have an M.S. in Industrial Engineering from West Virginia University and am based in Boston.

**Open to:** ML Engineering · AI Engineering · Data Science roles.

## Projects

Four of these form one system for health-insurance claims: a coverage assistant, a triage agent and an extraction pipeline, all running through a shared LLM gateway. Each has a full write-up on [my portfolio](https://akshayxcode.com/projects).

| Project | What it does | Stack |
| :-- | :-- | :-- |
| [**Claims triage agent**](https://github.com/aksh-ay06/claims-triage-agent) · [write-up](https://akshayxcode.com/projects/claims-triage-agent) | LLM agent for a payer's pended-claims queue: researches the claim, member history, provider and Medicare coverage, then proposes one action with cited evidence behind a human approval gate. **86 of 90 held-out claims correct** with one wrong payment, against the labels as frozen before the runs; **88 of 90** with none after two label corrections. A rules baseline got **45 of 90** on the corrected labels | Claude API · Tool Runner · SQLite · FastAPI |
| [**Coverage policy assistant**](https://github.com/aksh-ay06/coverage-policy-assistant) · [write-up](https://akshayxcode.com/projects/coverage-policy-assistant) | Cited answers to Medicare coverage questions from CMS's 345 National Coverage Determinations, refusing when the policy is silent. On held-out questions, **55 of 57** answerable ones answered and **12 of 14** labelled unanswerable refused, every quote verified verbatim in code | Claude API · BM25 · sentence-transformers · FastAPI |
| [**Claims document extraction**](https://github.com/aksh-ay06/claims-document-extraction) · [write-up](https://akshayxcode.com/projects/claims-document-extraction) | OCR'd claim forms and invoices to schema-validated JSON through a rules → Haiku → Opus cascade that accepts fields only on checks the code can verify. **98.4% field accuracy**, matching Opus alone at **24% lower cost**; **68%** of documents need no human review | Claude API · Structured outputs · Pydantic · FastAPI |
| [**LLM gateway**](https://github.com/aksh-ay06/llm-gateway) · [write-up](https://akshayxcode.com/projects/llm-gateway) | Anthropic-compatible gateway for the three apps above: failover, exact and paraphrase caching, per-app budgets, versioned prompts, traces and cost records. **146 req/s at 1.06 s p95**; during a provider outage, **0% errors** with failover vs. **8.6%** without | FastAPI · OpenTelemetry · Prometheus · Grafana |
| [**Two-stage recommender**](https://github.com/aksh-ay06/two-stage-recommender) · [write-up](https://akshayxcode.com/projects/two-stage-recommender) | Two-tower and EASE retrieval with a LightGBM LambdaRank reranker on MovieLens-1M and H&M (31.8M purchases). **+21.8% MAP@12** over the best H&M baseline; the served model runs at **9 ms p50** | PyTorch · LightGBM · FastAPI |
| [**arXiv RAG**](https://github.com/aksh-ay06/RAG) · [write-up](https://akshayxcode.com/projects/arxiv-rag) | Question answering over arXiv CS papers ingested every weekday, with hybrid BM25 + k-NN search, reranking and a local LLM. Finds **69.7%** of the right papers in the top 3 vs. **62.4%** for BM25 alone; **334 tests** | FastAPI · OpenSearch · Airflow · Ollama |
| [**ML monitoring**](https://github.com/aksh-ay06/Production-ML-Monitoring-Drift-Detection-System) | A taxi-fare model with PSI drift detection and champion/challenger retraining | MLflow · Prometheus · FastAPI |
| [**Pollution and cancer**](https://github.com/aksh-ay06/BRFSS) · [write-up](https://akshayxcode.com/projects/brfss-pollution-cancer) | Survey-weighted regression and XGBoost on **433K** BRFSS respondents. State pollution was associated with cancer but added **no predictive gain** (ROC-AUC 0.799 with and without it) | statsmodels · XGBoost · SHAP |

## Experience

**Researcher / Data Analyst, Grant Fund Implementation** · Data Driven WV, West Virginia University · `Jul 2026 – Dec 2026`
- Data science for two West Virginia grant programs, opioid-settlement funding and broadband expansion: clustering and classification to find funding priorities and target populations.
- PowerBI dashboards and ArcGIS maps of funding allocation, program impact and broadband coverage gaps.

**Cybersecurity Analyst (NLP)** · Data Driven WV, West Virginia University · `Aug 2025 – Dec 2025`
- Led a team of 4 building an NLP system that maps security evidence to NIST 800-53 controls. A proof of concept, estimated to cut manual audit work by **30%**.
- MiniLM embeddings with rule-based checks in PostgreSQL, served on-prem through FastAPI with a React dashboard.

**Graduate Research Assistant** · Industrial & Management Systems Engineering, West Virginia University · `Jan 2024 – Dec 2025`
- Led energy audits for **9** industrial facilities, finding **$150K+** in annual savings and helping secure **$1M+** in USDA REAP grants.
- Built energy-use baselines and retrofit simulations with multivariate regression, identifying **120 tons/year** of CO₂ reductions.

## Education

- **M.S. Industrial Engineering**, West Virginia University · 2024 – 2026
- **B.Tech. Chemical Engineering**, Maulana Azad National Institute of Technology (NIT) Bhopal · 2019 – 2023

## Skills

<img src="https://skillicons.dev/icons?i=python,pytorch,sklearn,fastapi,postgres,redis,docker,aws,gcp,terraform,prometheus,grafana,githubactions,cpp,js&theme=dark" alt="Python, PyTorch, scikit-learn, FastAPI, PostgreSQL, Redis, Docker, AWS, GCP, Terraform, Prometheus, Grafana, GitHub Actions, C++, JavaScript"/>

![Claude API](https://img.shields.io/badge/Claude%20API-0F3D5E?style=flat-square&logo=anthropic&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-0F766E?style=flat-square)
![XGBoost](https://img.shields.io/badge/XGBoost-134E4A?style=flat-square)
![MLflow](https://img.shields.io/badge/MLflow-0F3D5E?style=flat-square&logo=mlflow&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-0F766E?style=flat-square&logo=apacheairflow&logoColor=white)
![OpenSearch](https://img.shields.io/badge/OpenSearch-134E4A?style=flat-square&logo=opensearch&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0F3D5E?style=flat-square)
![LangGraph](https://img.shields.io/badge/LangGraph-0F766E?style=flat-square&logo=langchain&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-134E4A?style=flat-square&logo=opentelemetry&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-0F3D5E?style=flat-square&logo=googlebigquery&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-0F766E?style=flat-square&logo=postgresql&logoColor=white)

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=110&section=footer&color=0:0B1220,45:0F3D5E,100:14B8A6" alt=""/>

</div>
