<div align="center">

<img src="./assets/header.svg" width="100%" alt="Akhilesh R - AI Engineer" />

<br/>

<img src="https://img.shields.io/badge/OPEN%20TO-AI%20ENGINEER%20ROLES-0D9488?style=for-the-badge" />
<img src="https://img.shields.io/github/followers/akhileshr24?style=for-the-badge&logo=github&color=6366f1&label=FOLLOWERS" />
<img src="https://img.shields.io/badge/BASED%20IN-CHENNAI%2C%20INDIA-0891B2?style=for-the-badge" />

<br/><br/>

<a href="https://www.linkedin.com/in/akhilesh-r-a4aa86294/">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>
<a href="https://github.com/akhileshr24?tab=repositories">
<img src="https://img.shields.io/badge/Repositories-Explore-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>

</div>

---

## 👋 About Me

I'm **Akhilesh R**, a final-year Computer Science student and aspiring **AI Engineer**. I build practical AI systems that go beyond a single API call: document ingestion, hybrid retrieval, agent workflows, and measurable evaluation.

| | |
|---|---|
| 🔭 **Focus** | Agentic AI, RAG architecture, LLM applications, backend engineering |
| 🧱 **Background** | Full-stack (Node.js, React, Next.js), now extended into AI / LLM systems |
| 📏 **Approach** | Measure retrieval quality (Precision@K, Recall@K, MRR, nDCG) instead of guessing |
| 🎯 **Goal** | Junior AI Engineer / AI Developer role |

---

## 🛠️ Tech Stack

<div align="center">

**Languages**<br/><br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white" />

<br/><br/>

**Backend & Frameworks**<br/><br/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" />
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />

<br/><br/>

**AI / LLM Engineering**<br/><br/>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/LangGraph-6C43C7?style=for-the-badge&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/RAG-7C3AED?style=for-the-badge" />
<img src="https://img.shields.io/badge/Hybrid%20Search-0D9488?style=for-the-badge" />
<img src="https://img.shields.io/badge/Reranking-9333EA?style=for-the-badge" />
<img src="https://img.shields.io/badge/Groq-F55036?style=for-the-badge" />
<img src="https://img.shields.io/badge/OpenAI--compatible%20APIs-412991?style=for-the-badge" />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />

<br/><br/>

**Vector DBs & Tools** (used in my projects)<br/><br/>
<img src="https://img.shields.io/badge/Pinecone-000000?style=for-the-badge" />
<img src="https://img.shields.io/badge/Qdrant-DC382D?style=for-the-badge" />
<img src="https://img.shields.io/badge/ChromaDB-5B21B6?style=for-the-badge" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />

</div>

---
## Engineering Highlights

### SupportPilot: Agent Workflow

```mermaid
flowchart LR
    Q[Question] --> R[Classify and route by department]
    R --> P[Retrieve from the department's Pinecone namespace]
    P --> G{Is the evidence good enough?}
    G -- Yes --> A[Final answer]
    G -- No --> W[Rewrite query, bounded retries]
    W --> P
    W -. still insufficient .-> T[Tavily web search fallback]
    T --> A
```

### Retrieval Evaluation

| Project | Retrieval method | nDCG@5 | Evaluation set |
|---|---|---|---|
| **ResearchAI** | Dense + BM25 merged with RRF, then cross-encoder reranking | **0.807** | 17 manually graded questions |

Measured with Precision@K, Recall@K, MRR, and nDCG.
---

## 🚀 Featured Projects

### 🏢 SupportPilot: Enterprise Agentic RAG Copilot

<a href="https://github.com/akhileshr24/SupportPilot"><img src="https://img.shields.io/badge/VIEW%20PROJECT-312E81?style=for-the-badge&logo=github&logoColor=white" /></a>
<img src="https://img.shields.io/github/last-commit/akhileshr24/SupportPilot?style=for-the-badge&color=0891B2" />

An enterprise knowledge assistant that answers internal support questions across **IT, HR, Finance, and Legal**.

```mermaid
flowchart LR
    A[Question] --> B[Department Router]
    B --> C[Pinecone Namespace Retrieval]
    C --> D{Evidence Good?}
    D -- Yes --> F[Grounded Answer]
    D -- No --> E[Bounded Query Rewrite]
    E --> C
    E -. fallback .-> G[Tavily Web Search]
    G --> F
```

- Stateful agent workflows with **LangGraph**
- Department-aware classification and routing
- Private document retrieval using **Pinecone namespaces**
- Evidence grading and bounded query rewriting
- **Tavily** web search fallback when internal evidence is weak
- **FastAPI** backend with **Docker** packaging

`Python` `FastAPI` `LangGraph` `Groq` `Pinecone` `Tavily` `Docker`

---

### 🔬 ResearchAI: Research Assistant & Hybrid RAG

<a href="https://github.com/akhileshr24/researchAi"><img src="https://img.shields.io/badge/VIEW%20PROJECT-0E7490?style=for-the-badge&logo=github&logoColor=white" /></a>
<img src="https://img.shields.io/badge/nDCG%405-0.807-16A34A?style=for-the-badge" />

An AI research assistant combining document-grounded Q&A, web research, and hybrid retrieval.

- Dense retrieval with **Sentence Transformers + ChromaDB**
- Sparse keyword retrieval with **BM25**
- **Reciprocal Rank Fusion** to merge results
- **Cross-encoder reranking** for context selection
- Source citations on document-grounded answers
- Evaluation with Precision@K, Recall@K, MRR, and nDCG

> 📈 **0.807 nDCG@5** with hybrid retrieval and cross-encoder reranking, on a manually graded 17-question evaluation set.

`Python` `FastAPI` `LangGraph` `ChromaDB` `BM25` `RRF` `Cross-Encoder`

---

### 📚 PDF Chat: Document Intelligence

<a href="https://github.com/akhileshr24/pdf-chat"><img src="https://img.shields.io/badge/VIEW%20PROJECT-6D28D9?style=for-the-badge&logo=github&logoColor=white" /></a>

A PDF question-answering app that generates answers grounded in uploaded documents.

- PDF parsing and chunking
- Dense retrieval with **Qdrant**
- BM25 keyword search and hybrid retrieval
- Cross-encoder reranking
- **Groq**-powered answers with source citations and citation verification

`Python` `FastAPI` `Qdrant` `BM25` `Sentence Transformers` `Groq`

---

### 💻 Qwen Coder Chat: AI Coding Assistant

<a href="https://github.com/akhileshr24/qwen-coder-chat"><img src="https://img.shields.io/badge/VIEW%20PROJECT-0369A1?style=for-the-badge&logo=github&logoColor=white" /></a>

An AI coding assistant using a hosted **Qwen2.5-Coder-3B** model through an OpenAI-compatible API.

- Code generation, debugging, explanation, and review
- Streaming responses and conversation context handling
- FastAPI backend with a JavaScript frontend
- Backend-side API credential management

`Python` `FastAPI` `JavaScript` `Qwen2.5-Coder`

---

## 🎯 Currently

| | |
|---|---|
| 🔨 **Building** | Agentic RAG systems with LangGraph and production-style FastAPI backends |
| 📚 **Learning** | Retrieval evaluation, agent design, PyTorch fundamentals |
| 🌱 **Next** | Stronger evaluation, observability, and deployment for my RAG projects |

---

## 🤝 Let's Connect

<div align="center">

I'm open to **AI Engineer / AI Developer** internships and roles.

<a href="https://www.linkedin.com/in/akhilesh-r-a4aa86294/">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>
<a href="https://github.com/akhileshr24">
<img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>

<br/>

<img src="./assets/footer.svg" width="100%" alt="" />

</div>
