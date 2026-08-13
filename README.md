# Market Intelligence Research Copilot

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![LangGraph](https://img.shields.io/badge/LangGraph-Agents-1C3C3C?style=flat-square)](https://langchain-ai.github.io/langgraph/)
[![OpenAI](https://img.shields.io/badge/OpenAI-gpt--4.1--nano-412991?style=flat-square&logo=openai&logoColor=white)](https://openai.com/)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-VectorDB-6C5CE7?style=flat-square)](https://www.trychroma.com/)
[![sentence-transformers](https://img.shields.io/badge/sentence--transformers-Embeddings-2C3E50?style=flat-square)](https://www.sbert.net/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org/)

A four-agent LangGraph pipeline — **Researcher → Analyst → Writer → Validator** — that turns
a natural-language research query into an executive-grade briefing memo, with every claim
traceable to a source document.

## How it works

1. **Researcher** — retrieves and chunks relevant evidence from a real document set
   (news articles + internal docs) using ChromaDB + sentence-transformers
2. **Analyst** — synthesizes the evidence into structured findings
3. **Writer** — drafts the executive briefing memo
4. **Validator** — re-checks every claim against the source documents and produces a
   verification report

**Stack:** OpenAI `gpt-4.1-nano` · ChromaDB + sentence-transformers · LangGraph · gdown
(real Google Drive document set: 10 news articles + 3 internal docs + 5 research queries)

## Output

- An **executive briefing memo** answering the research query, with claims cited to
  source documents
- A **validation report** from the Validator agent confirming claim-by-claim traceability

## Getting started

```bash
export OPENAI_API_KEY="sk-..."   # or set it in the notebook
jupyter notebook Market_Intelligence_Research_Copilot.ipynb
```

Or open the notebook in [Google Colab](https://colab.research.google.com/) — the document
set downloads automatically from Google Drive on first run.

**Requirements:** `langgraph`, `openai`, `chromadb`, `sentence-transformers`, `pandas`, `gdown`

## Repository structure

```
market-intelligence-copilot/
├── Market_Intelligence_Research_Copilot.ipynb   # end-to-end pipeline (35 cells)
└── README.md
```
