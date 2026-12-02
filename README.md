# 🧭 Multi-Source Agentic RAG 

An **agentic RAG** system built with **LangGraph**. Instead of sending every question to one retriever, it first decides **where** to look (indexed documents, a SQL database, or the web), checks the quality of what it found, and retries a bounded number of times if the evidence is weak.

---

## ✨ Features

| Capability | Implementation |
|---|---|
| Agent workflow | LangGraph `StateGraph` with conditional edges |
| LLM | Groq API via `ChatGroq` (default `llama-3.3-70b-versatile`) |
| Embeddings | `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (local, CPU) |
| Vector store | ChromaDB (chunks of 800 characters, 120 overlap, top-k = 4) |
| Structured data | SQLite + Text-to-SQL with a read-only `SELECT` guard |
| Web search | DuckDuckGo (`ddgs`, no API key) |
| Evaluation | RAGAS (faithfulness, response relevancy, context precision, context recall) |
| Interfaces | Streamlit chat UI and command-line interface |

---

## 🔄 How it works

```mermaid
flowchart TD
    START([question]) --> route[🧭 route]

    route -->|vectorstore| retrieve[📚 retrieve<br/>Chroma]
    route -->|web_search| web[🌐 web_search<br/>DuckDuckGo]
    route -->|sql| sql[🗄️ query_sql<br/>SQLite]

    retrieve --> grade[🔍 grade_documents]
    grade -->|relevant docs found| generate[💬 generate]
    grade -->|none relevant,<br/>retries left| rewrite[✏️ rewrite_query]
    grade -->|none relevant,<br/>budget exhausted| web
    grade -.->|none relevant, budget exhausted,<br/>question restricted to documents| generate

    rewrite -->|original source: documents| retrieve
    rewrite -->|original source: web| web

    web --> generate
    sql --> generate

    generate --> check{grounded in<br/>evidence?}
    check -->|yes| END([answer + sources])
    check -->|no, retries left| rewrite
    check -->|no, budget exhausted| END
```

**Step by step**

1. **Route** – A regex first catches phrases like "according to the provided documents" and sends them straight to the vector store. Otherwise an LLM picks one of `vectorstore`, `sql` or `web_search`, guided by descriptions in `.env`. Unexpected output defaults to `vectorstore`.
2. **Retrieve + grade** – The top 4 chunks are fetched, then an LLM grader keeps only the relevant ones.
3. **Rewrite** – If nothing survives, the query is rewritten and retried, up to `MAX_RETRIES` (default 2).
4. **Fallback** – When retries are exhausted, the agent falls back to web search (unless the question was restricted to the user's documents).
5. **Generate** – The answer is written from the gathered evidence only, and the prompt tells the model which source the evidence came from.
6. **Grounding check** – An LLM grader checks that the answer is supported by the evidence. If not, and retries remain, the query is rewritten. SQL answers skip this check.

Retry logic is bounded, so the loop always terminates.

---

## 📁 Project structure

```text
├── app.py                       Streamlit chat UI
├── src/agentic_rag/
│   ├── config.py                Settings read from environment / .env
│   ├── ingestion.py             Documents → chunks → embeddings → Chroma
│   ├── tabular.py               CSV/Excel → SQLite tables
│   ├── cli.py                   Command-line interface
│   ├── graph/
│   │   ├── state.py             Shared state passed between nodes
│   │   ├── chains.py            Prompts: router, graders, rewriter, generator
│   │   ├── nodes.py             Graph nodes and decision functions
│   │   └── build.py             Graph assembly
│   └── tools/
│       ├── sql.py               Text-to-SQL with safety guard and retries
│       └── web_search.py        DuckDuckGo search
├── data/documents/              Knowledge-base documents (.md, .txt, .pdf)
├── data/tables/                 CSV/Excel files loaded into SQLite
├── scripts/create_sample_db.py  Creates the products and sales tables
├── evaluation/                  Evaluation dataset and RAGAS runner
└── tests/                       Unit tests
```

---

## 🚀 Setup (Windows + VS Code)

**Requirements:** Python 3.10 or newer, and a free [Groq API key](https://console.groq.com).

```powershell
# 1. Create and activate a virtual environment
py -m venv .venv
.venv\Scripts\activate

# 2. Install the project with UI, evaluation and test extras
pip install -e ".[ui,eval,dev]"

# 3. Create your private .env file
copy .env.example .env
# Open .env and set GROQ_API_KEY=your_key_here
```

> The first run downloads the embedding model from Hugging Face and the dependencies include PyTorch, so the first install can take a while.

If PowerShell blocks the activation script, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, then try again.

### Prepare the SQL data

`data/sample.db` is git-ignored, so create it yourself:

```powershell
python scripts/create_sample_db.py   # creates the products and sales tables
agentic-rag-ingest-csv               # loads product_reviews.csv as a table
```

### Run

```powershell
streamlit run app.py                         # web UI
agentic-rag "What is retrieval grading?"     # one-off CLI question
agentic-rag -v                               # interactive mode with reasoning steps
pytest                                       # unit tests
python evaluation/run_evaluation.py          # RAGAS evaluation (calls the Groq API)
```

The document index is built automatically on first run. To re-index after changing files in `data/documents/`, run `agentic-rag-ingest`.

---

## 💡 Example questions

| Question | Expected route |
|---|---|
| "What is retrieval grading and why is it useful?" | 📚 Vector store |
| "Which product had the most sales in Spain?" | 🗄️ SQL |
| "What happened in the news today?" | 🌐 Web search |

---

## Credits

- Original project: **Andrea** – (https://github.com/Slahnia/agentic-rag)
