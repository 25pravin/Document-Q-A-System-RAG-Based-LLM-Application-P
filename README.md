# 📄 RAG-Based Document Q&A System

Ask natural-language questions over your own PDF/DOCX/TXT documents and get accurate, **source-cited** answers — fully local, free, and open-source. No paid APIs, no data leaving your machine.

![Python](https://img.shields.io/badge/python-3.10+-blue) ![License](https://img.shields.io/badge/license-MIT-green) ![Cost](https://img.shields.io/badge/cost-%240-brightgreen)

## ✨ Features

- 📥 Upload multiple PDF / DOCX / TXT files
- ✂️ Smart chunking that respects paragraph/sentence boundaries
- 🔍 Semantic search powered by FAISS + Sentence-Transformers (`all-MiniLM-L6-v2`)
- 🤖 Local LLM inference via [Ollama](https://ollama.com) — no API keys, zero cost
- 📚 Answers cite the exact source document and page number
- 💬 Streamlit chat interface with persistent history within a session
- ✅ Unit-tested core pipeline components

## 🏗️ Architecture

```
Upload → Load (PyPDF/docx2txt) → Chunk (RecursiveCharacterTextSplitter)
       → Embed (MiniLM, local) → Index (FAISS) → [saved to disk]

Query  → Embed question → FAISS similarity search → top-k chunks
       → Prompt template (context + question) → Local LLM (Llama 3.2 via Ollama)
       → Answer + citations → Streamlit UI
```

Full diagram and design rationale: [`docs/01_PROJECT_GUIDE.md`](docs/01_PROJECT_GUIDE.md)

## 🧰 Tech Stack

| Layer | Tool | Why |
|---|---|---|
| Orchestration | LangChain | Standard RAG component interfaces |
| Embeddings | Sentence-Transformers | Free, local, no API key |
| Vector Store | FAISS | Free, local, industry-standard |
| LLM | Ollama (Llama 3.2 / Phi-3) | Free, local, private |
| UI | Streamlit | Fast to build, Python-only |

Every choice — and every alternative considered and rejected — is documented in [`docs/02_TECHNOLOGY_COMPARISONS.md`](docs/02_TECHNOLOGY_COMPARISONS.md).

## 🚀 Quickstart

```bash
# 1. Clone
git clone https://github.com/<your-username>/rag-doc-qa.git
cd rag-doc-qa

# 2. Virtual environment
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Install Ollama and pull a model (https://ollama.com)
ollama pull llama3.2:3b

# 5. Run
streamlit run app.py
```

Optional CLI ingestion (build index without the UI):
```bash
# Place files in data/raw/ first
python -m src.ingest
```

## 🧪 Tests

```bash
pytest tests/
```

## 📁 Project Structure

```
rag-doc-qa/
├── app.py                  # Streamlit UI
├── src/                    # Core pipeline (loaders, splitter, embeddings, FAISS, LLM, RAG orchestration)
├── data/raw/                # Uploaded documents
├── vectorstore/             # Persisted FAISS index
├── tests/                   # Unit tests
├── notebooks/                # Colab-friendly exploration notebook
└── docs/                     # Full project documentation & interview prep
```

## 📚 Documentation

- [Full Project Guide](docs/01_PROJECT_GUIDE.md) — business problem, architecture, workflow, deployment
- [Technology Comparisons](docs/02_TECHNOLOGY_COMPARISONS.md) — every tool choice justified vs. alternatives
- [Interview Prep](docs/03_INTERVIEW_PREP.md) — resume/LinkedIn copy, viva questions, cross-questions
- [Future Improvements](docs/04_FUTURE_IMPROVEMENTS.md) — prioritized roadmap

## 🔮 Roadmap Highlights

- [ ] RAGAS-based retrieval/generation evaluation
- [ ] Cross-encoder re-ranking
- [ ] Hybrid (BM25 + dense) search
- [ ] Streaming responses

See [`docs/04_FUTURE_IMPROVEMENTS.md`](docs/04_FUTURE_IMPROVEMENTS.md) for the full list.

## 📄 License

MIT
