# 🤖 Agentic RAG with LangGraph

A smart RAG (Retrieval-Augmented Generation) system built with **LangGraph** that dynamically routes queries through different processing pipelines based on query complexity.

> Part of my LLM learning journey , implementing Agentic RAG patterns with LangGraph and OpenAI-compatible APIs.

---

## 🧠 What is Agentic RAG?

Traditional RAG systems treat every query the same way. This project implements an **intelligent workflow** where the system:

1. **Classifies** the query type using an LLM router
2. **Routes** it to the appropriate processing node
3. **Retrieves** relevant documents with similarity scoring
4. **Falls back** to HyDE if retrieval quality is low

---

## 🏗️ Architecture

```
User Query
    │
    ▼
┌─────────────┐
│   Router    │  ← LLM classifies query type
└──────┬──────┘
       │
  ┌────┴────┐
  ▼         ▼
Expand   Decompose     ← based on query complexity
  │         │
  └────┬────┘
       ▼
┌─────────────┐
│  Retrieval  │  ← Vector DB + Cosine Similarity
└──────┬──────┘
       │
  ┌────┴────┐
  ▼         ▼
Answer    HyDE       ← HyDE fallback if score < threshold
            │
            ▼
          Answer
```

### Nodes

| Node | Description |
|------|-------------|
| **Router** | Classifies query as `expansion` or `decomposition` |
| **Query Expansion** | Enriches short/vague queries using LLM |
| **Query Decomposition** | Breaks complex queries into sub-questions |
| **Retrieval** | Searches vector DB, checks similarity threshold |
| **HyDE Fallback** | Generates hypothetical answer, re-searches |
| **Answer** | Combines context + query → final response |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- VS Code with Jupyter extension
- An OpenAI-compatible API key (tested with [GapGPT](https://gapgpt.app))

### Installation

```bash
# Clone the repo
git clone https://github.com/your-username/rag-langgraph-project.git
cd rag-langgraph-project

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Configuration

```bash
# Copy the example env file
cp .env.example .env

# Edit .env with your credentials
OPENAI_API_KEY=your_api_key_here
GAPGPT_BASE_URL=https://api.gapgpt.app/v1
```

### Run

Open `main.ipynb` in VS Code and run cells sequentially.

---

## 📁 Project Structure

```
rag-langgraph-project/
├── main.ipynb          # Main notebook , all cells with explanations
├── requirements.txt    # Python dependencies
├── .env.example        # Environment variable template
├── .gitignore          # Git ignore rules
└── README.md           # This file
```

---

## 📦 Dependencies

```
langgraph
langchain
langchain-openai
python-dotenv
```

---

## 🔍 Key Concepts

**Query Expansion** , When a query is short or ambiguous, the LLM rewrites it into a richer version that retrieves better results.

**Query Decomposition** , Complex, multi-part questions are broken into simpler sub-questions using Chain-of-Thought prompting.

**Similarity Threshold** , Retrieved documents are scored by cosine similarity. Only results above the threshold are used.

**HyDE (Hypothetical Document Embeddings)** , When retrieval fails, the LLM generates a hypothetical answer. That answer (which contains relevant vocabulary) is used as the new search query , often finding documents the original query missed.

---

## 🗺️ Roadmap

- [ ] Replace mock retrieval with ChromaDB or FAISS
- [ ] Add document ingestion pipeline
- [ ] Support multi-turn conversations
- [ ] Add evaluation metrics (faithfulness, relevance)
- [ ] Build a simple Streamlit UI

---

## 📚 Learning Resources

- [LangGraph Documentation](https://langchain-ai.github.io/langgraph/)
- [LangChain RAG Tutorial](https://python.langchain.com/docs/use_cases/question_answering/)
- [HyDE Paper](https://arxiv.org/abs/2212.10496)

---

## 🙋 Author

**Mustafa Mirzaie**
[LinkedIn](https://www.linkedin.com/in/mustafa-mirzaie/)

---

## 📄 License

MIT