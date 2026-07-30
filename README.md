<h1 align="center">Hi 👋, I'm Abdul Moaeed</h1>

Hi! I'm an AI Systems Engineer specializing in **Agentic RAG Workflows**, **Multi-Modal Data Extraction**, and **End-to-End Machine Learning Pipelines**. 

Below are two showcase enterprise-grade AI projects hosted directly on my GitHub, complete with dynamic routing, hybrid vector search, relational database integrations, and interactive dashboards.

---

## 🛠️ Key Technical Stack

* **AI Architecture & RAG:** Agentic Workflows (LangGraph), Self-RAG, Parent-Child Hierarchical Chunking, BM25 + Vector Hybrid Search, Reciprocal Rank Fusion (RRF), Cross-Encoder Reranking (`bge-reranker-base`), Evaluation (Ragas).
* **LLMs & Frameworks:** LangChain, LangGraph, Groq API (Llama 3.3 70B), Local Embeddings (`all-MiniLM-L6-v2`), Ollama.
* **Machine Learning & Data Science:** Scikit-Learn (Random Forest, Logistic Regression), Feature Engineering, Model Evaluation, Pandas, NumPy, Matplotlib, Seaborn.
* **Databases & Vector Stores:** Qdrant (Vector DB), MySQL, SQLAlchemy, Relational Schema Design, Vector Similarity Search.
* **Tools & Visualization:** Python (3.11+), Streamlit, Power BI, Git, `pdfplumber`, `python-dotenv`.

---

## 💻 Featured Projects

### 1. 🏛️ Agentic Multi-Modal Graph-RAG Engine for SEC 10-K Filings
> **Repository:** [`sec-graph-rag`](https://github.com/amoaeed0311/agentic-sec-multimodal-rag)  
> **Tech Stack:** LangGraph, Qdrant, Groq (Llama 3.3 70B), BAAI/bge-reranker-base, BM25, Streamlit, Python

[cite_start]A production-grade, thesis-level RAG engine designed to process complex, unstructured financial SEC disclosures and balance sheet tables into structured Markdown without context clipping or hallucinated figures [cite: 19, 90-94].

#### 🔑 Key Features & Architecture:
* [cite_start]**Structural Multimodal Extraction:** Utilizes `pdfplumber` to convert multi-column financial tables and balance sheets directly into structured Markdown formats, preserving column alignment and header relationships[cite: 19, 126, 310].
* [cite_start]**Hierarchical (Parent-Child) Indexing:** Indexes small **128-token Child vectors** for maximum semantic similarity search precision, but retrieves linked **1024-token Parent context blocks** to provide full contextual paragraphs to the generator LLM[cite: 20, 98, 99, 311].
* [cite_start]**Neural Hybrid Search & Reranking:** Combines Qdrant dense vector search with BM25 sparse keyword search via **Reciprocal Rank Fusion (RRF)**, re-scoring candidates through a local **Cross-Encoder (`bge-reranker-base`)** to filter out retrieval noise [cite: 21, 130, 313-315].
* [cite_start]**Corrective Self-RAG (LangGraph DAG):** Implemented a Directed Acyclic Graph state machine featuring an LLM-as-a-Judge relevance grader and automated query re-writer loop to prevent hallucinations [cite: 22, 102, 316-319].
* [cite_start]**Interactive Streamlit Dashboard:** Displays real-time agent execution status traces (Retrieval → Grading → Generation), expandable parent source blocks, and exact page citations[cite: 23, 248, 320].

---

### 2. 📊 End-to-End Predictive ML & Automated SQL Data Analyst Agent
> **Repository:** [`ecommerce-ml-agent-portfolio`](https://github.com/amoaeed0311/ecommerce-ml-agent)  
> **Tech Stack:** Scikit-Learn, LangChain, Groq API (Llama 3.3 70B), MySQL, Pandas, Power BI, Python

[cite_start]An end-to-end data intelligence platform combining a relational MySQL backend, automated Python ETL pipelines, a predictive Scikit-Learn churn model, and an interactive natural-language-to-SQL AI agent [cite: 24, 332-345].

#### 🔑 Key Features & Architecture:
* [cite_start]**Relational Database & ETL Pipeline:** Designed an e-commerce MySQL schema (`customers`, `products`, `orders`) with foreign key constraints, coupled with an automated Python pipeline using Pandas and SQLAlchemy for data extraction and cleaning[cite: 24, 332, 333, 762, 763].
* [cite_start]**Predictive Churn Classifier & Writeback:** Trained a **Scikit-Learn Random Forest Classifier** to predict customer retention risk; automatically exports prediction probabilities (`churn_predictions`) directly back into MySQL for business consumption [cite: 25, 26, 337-339, 766, 767].
* [cite_start]**Interactive AI SQL Analyst Agent:** Built an LLM agent with LangChain and Groq that inspects relational database schemas, translates natural language user prompts into validated SQL queries, executes them against MySQL, and synthesizes clear executive summaries [cite: 27, 342-344, 768-771].
* [cite_start]**Executive Power BI Dashboard:** Connected directly to the live MySQL database to visualize sales KPIs, category revenue breakdowns, and model churn predictions[cite: 28, 334, 339, 764].

---

## 📬 Connect With Me

* **LinkedIn:** (www.linkedin.com/in/abdul-moaeed-)
* **Email:** abdulmueedparhar@gmail.com
