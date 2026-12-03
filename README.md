# Agent Valley: Modular Multi-Agent AI System

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-REST_API-009688?style=flat-square&logo=fastapi&logoColor=white)
![LLMs](https://img.shields.io/badge/Models-Groq_%7C_Gemini_%7C_SambaNova-194BA0?style=flat-square)
![Security](https://img.shields.io/badge/Execution-Sandboxed_Timeout-2E7D32?style=flat-square)

A modular multi-agent AI architecture built with **Python** and **FastAPI** featuring dynamic task routing, multi-provider LLM comparison (**Groq**, **Gemini**, **SambaNova**), document ingestion (**PDF / CSV**), live web research (**Tavily**), and **sandboxed Python code execution**.

---

## Architecture

```mermaid
flowchart TD
    UI["Web UI & File Upload\n(PDF / CSV / Text Prompt)"] --> API["FastAPI Server\n(main.py)"]
    API --> MGR["Manager Agent\n(Dynamic Task Router)"]
    MGR --> R["Research Skill\n(Tavily Web Search)"]
    MGR --> RW["Rewrite Skill\n(Tone & Editing)"]
    MGR --> C["Career Skill\n(CV & Cover Letter Tailoring)"]
    MGR --> T["Think Skill\n(Deep Analysis)"]
    MGR --> EXEC["Sandboxed Code Executor\n(15s Timeout, stdout/stderr)"]
    R & RW & C & T & EXEC --> OUT["Outputs Store\n(code / images / career)"]
```

---

## Key Features

| Component | Details |
|---|---|
| **Dynamic Manager Agent** | Routes incoming user tasks automatically to specialized skills (`Research`, `Rewrite`, `Career`, `Think`) with optional manual override. |
| **Unified Multi-LLM Layer** | Wraps **Groq**, **Google Gemini**, and **SambaNova** behind a single interface for fast routing and model comparison on identical tasks. |
| **Sandboxed Code Execution** | Isolates generated Python code with a strict 15-second timeout and returns captured `stdout` / `stderr` safely. |
| **File Ingestion (PDF & CSV)** | Extracts text from PDFs (`PyPDF2`) and parses CSVs (`Pandas`, capped at 100 rows for context safety) directly into agent workflows. |
| **Web Interface & Output Store** | Chat-style frontend at `/` with structured artifact saving under `outputs/code/`, `outputs/images/`, and `outputs/career/`. |

---

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Serves the interactive web interface |
| `POST` | `/run` | Executes the multi-agent pipeline with a task and optional PDF/CSV upload |
| `POST` | `/execute` | Runs generated Python code inside the timeout-limited sandbox |
| `POST` | `/save` | Persists generated outputs to `outputs/` |

---

## Project Structure

```text
ai-agent-system/
├── main.py                 # FastAPI application and endpoints
├── requirements.txt        # Python dependencies
├── system_check.py         # Environment and health checks
├── test_all_agents.py      # End-to-end agent test suite
├── agents/
│   ├── manager_agent.py    # Orchestration and dynamic routing
│   └── tools.py            # Agent tools, search, and sandbox executor
├── ui/
│   └── index.html          # Chat-based web interface
└── outputs/                # Saved code, images, and career artifacts
```

---

## Quickstart

```bash
git clone https://github.com/Fakharalamkhan/Agent-valley.git
cd Agent-valley/ai-agent-system
pip install -r requirements.txt
```

Create a `.env` file with your API keys:

```env
GROQ_API_KEY=your_groq_key
TAVILY_API_KEY=your_tavily_key
GEMINI_API_KEY=your_gemini_key
```

Run the server and open `http://localhost:8000`:

```bash
uvicorn main:app --reload
```
