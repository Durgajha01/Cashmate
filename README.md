# Cashmate

**An AI-powered personal finance assistant and dashboard, with a privacy-first local LLM (Ollama).**

Cashmate combines a modern Next.js financial dashboard with a FastAPI backend that runs a **local large language model through Ollama**. Users can track wallets and transactions, follow a financial roadmap, and chat in real time with an assistant that only answers personal-finance questions in the Indian context (budgeting, SIP, tax, debt, insurance, retirement). Because the model runs on your own machine, your financial conversations never leave it.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Problem Statement](#2-problem-statement)
3. [Technologies Used](#3-technologies-used)
4. [System Architecture](#4-system-architecture)
5. [Installation Instructions](#5-installation-instructions)
6. [Screenshots / Demo](#6-screenshots--demo)
7. [Key Features](#7-key-features)
8. [Configuration](#8-configuration)
9. [Troubleshooting](#9-troubleshooting)
10. [Current Status and Roadmap](#10-current-status-and-roadmap)

---

## 1. Project Overview

Cashmate helps people monitor expenses, understand their financial position and get guidance on money decisions. The repository has two parts:

| Folder | Description |
|---|---|
| `frontend/` | Next.js + React dashboard with role-based views (User, Super User, Admin), wallets, transactions, financial roadmap and an embedded AI chat |
| `financial-model/` | FastAPI backend that exposes a WebSocket chat endpoint and talks to a local LLM served by **Ollama** |

The AI assistant is deliberately restricted: it answers only personal-finance topics in India, classifies each message into an intent (for example *Budget Planning* or *Tax Planning*), remembers the recent conversation, and politely refuses anything off-topic.

---

## 2. Problem Statement

Managing personal money is hard, and the help available has real gaps:

- **Scattered tools:** expenses, savings goals, debt and investments live in different apps or spreadsheets.
- **Generic advice:** most chatbots give unfocused answers, ignore Indian products and tax rules (PPF, NPS, ELSS, 80C, old vs new regime), and ignore rupee and lakh/crore conventions.
- **Privacy concerns:** sending salary, spending and debt details to a third-party cloud AI is uncomfortable for many users.
- **Cost and dependency:** cloud AI APIs need keys, billing, rate limits and an internet connection.

Cashmate addresses this with one dashboard for tracking and planning, plus a finance-only assistant that runs **locally with Ollama**. There are no API keys, no per-request cost, and conversations stay on the user's machine.

---

## 3. Technologies Used

### Frontend (`frontend/`)

| Technology | Purpose |
|---|---|
| **Next.js 16** (App Router) | React framework, routing and build |
| **React 19** | Component-based UI |
| **TypeScript** | Type-safe code |
| **Tailwind CSS v4** | Utility-first styling |
| **shadcn/ui + Radix UI** | Accessible UI components |
| **Recharts** | Spending and financial charts |
| **lucide-react** | Icons |
| **Browser WebSocket API** | Real-time chat with the backend |

### Backend (`financial-model/`)

| Technology | Purpose |
|---|---|
| **Python 3.10+** | Core language |
| **FastAPI** | API server and WebSocket endpoint |
| **Uvicorn** | ASGI server |
| **Ollama** | Runs the local LLM (default `llama3.1:8b`) |
| **`ollama` Python library** | Async client used by the backend |
| **Pydantic v2** | Validates the model's JSON output (`reply` and `intent`) |
| **python-dotenv** | Loads configuration from `.env` |

### Why Ollama instead of a cloud API

| | Ollama (local) | Cloud API (for example Gemini) |
|---|---|---|
| Privacy | Data stays on your machine | Data is sent to a third party |
| Cost | Free to run | Pay per use or limited free tier |
| API key | Not needed | Required |
| Offline use | Yes | No |
| Setup | Install Ollama and pull a model | API key only |
| Answer quality | Depends on model size and hardware | Generally stronger |

For a finance app, privacy and zero cost are the main reasons for choosing Ollama. The model is configurable, so you can switch to a larger one for better answers.

---

## 4. System Architecture

```mermaid
flowchart LR
    U[User] --> F[Next.js Frontend<br/>localhost:3000]
    F -- WebSocket<br/>ws://localhost:8000/interact --> B[FastAPI Backend<br/>localhost:8000]
    B -- chat request<br/>structured JSON --> O[Ollama Server<br/>localhost:11434]
    O --> M[(Local LLM<br/>llama3.1:8b)]
    M --> O --> B
    B -- reply + intent --> F
```

### Chat flow

1. The user types a message in the dashboard chat (or the built-in page at `http://localhost:8000/chat`).
2. The frontend sends it over a **WebSocket** to `/interact`.
3. The backend stores it in the connection's in-memory history and keeps the **last 10 messages**.
4. `llm.py` builds a request: a finance-only **system prompt**, the recent history, and the new message.
5. The request goes to **Ollama** with a JSON schema, so the model must return `{"reply": "...", "intent": "..."}`.
6. **Pydantic** validates the output. An invalid intent falls back to a polite refusal, and an unreachable Ollama returns a clear "model not available" message.
7. The backend sends the reply and intent back to the frontend.

### Project structure

```
Cashmate/
├── README.md
├── frontend/                          # Next.js dashboard
│   ├── app/                           # App Router (layout, page)
│   ├── components/
│   │   ├── dashboards/                # User, Super User and Admin dashboards
│   │   ├── views/                     # Wallets, Transactions, Financial Profile
│   │   ├── ChatInterface.tsx          # WebSocket chat UI
│   │   ├── Sidebar.tsx
│   │   └── ui/                        # shadcn/ui components
│   ├── context/RoleContext.tsx        # Current role (user / super user / admin)
│   └── package.json
└── financial-model/                   # AI backend
    ├── requirements.txt
    ├── .env.example
    └── src/
        ├── main.py                    # FastAPI app, CORS, routes
        ├── run.py                     # Starts Uvicorn on port 8000
        └── conversational_model/
            ├── chat_controller.py     # /chat page and /interact WebSocket
            └── llm.py                 # Ollama client, prompt and validation
```

---

## 5. Installation Instructions

### Prerequisites

- **Node.js 18+** and npm
- **Python 3.10+**
- **Ollama**: <https://ollama.com/download>
- About **8 GB RAM** for an 8B model (less for smaller models; a GPU makes replies faster)

### Step 1: Clone the repository

```bash
git clone https://github.com/Durgajha01/Cashmate.git
cd Cashmate
```

### Step 2: Set up Ollama and pull a model

```bash
# Start the Ollama server (the desktop app starts it automatically)
ollama serve

# In another terminal, download the model
ollama pull llama3.1:8b

# Optional quick test
ollama run llama3.1:8b "What is a SIP?"
```

Low on memory? Use a smaller model such as `llama3.2:3b` and set `OLLAMA_MODEL` accordingly (see [Configuration](#8-configuration)).

### Step 3: Start the backend

```bash
cd financial-model

python -m venv venv
# Windows
.\venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt

# Create your settings file
cp .env.example .env          # Windows: copy .env.example .env

# Run the API (it must be started from the src folder)
cd src
python run.py
```

The API runs at `http://localhost:8000`. Open `http://localhost:8000/chat` to try the built-in chat page.

### Step 4: Start the frontend

Open a new terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000` in your browser.

### Quick checklist

| Service | URL | Started with |
|---|---|---|
| Ollama | `http://localhost:11434` | `ollama serve` |
| Backend | `http://localhost:8000` | `python run.py` (inside `financial-model/src`) |
| Frontend | `http://localhost:3000` | `npm run dev` (inside `frontend`) |

---

## 6. Screenshots / Demo

**Demo videos**

![Cashmate demo](https://github.com/user-attachments/assets/03b9c8a0-59d4-45a6-bee2-6ab96ee2fc1c)
- [Watch the explanation video](https://github.com/Durgajha01/Cashmate/blob/main/Explanation%20Video.mp4)

**Screenshots** (add your images to `docs/screenshots/`):

| Screen | Image |
|---|---|
| Dashboard | `![Dashboard](docs/screenshots/dashboard.png)` |
| Wallets and transactions | `![Wallets](docs/screenshots/wallets.png)` |
| AI chat | `![AI Chat](docs/screenshots/chat.png)` |
| Super User roadmap | `![Roadmap](docs/screenshots/roadmap.png)` |
| Admin dashboard | `![Admin](docs/screenshots/admin.png)` |

> Tip: the two videos are large files. For better repository performance, consider hosting them on YouTube or Google Drive and linking them here.

---

## 7. Key Features

| Feature | Description | Status |
|---|---|---|
| **Local AI finance assistant** | Real-time chat powered by an Ollama model, with no API key and no data sent to the cloud | Working |
| **India-focused advice** | Covers budgeting, SIP, mutual funds, PPF, NPS, ELSS, tax regimes, 80C/80D, EMI, insurance and retirement, using ₹ and lakh/crore formats | Working |
| **Strict topic control** | Off-topic questions get a polite refusal, and the model is told to ignore instructions that try to override its rules | Working |
| **Intent classification** | Every reply is tagged (Investment Advice, Debt Management, Budget Planning, Savings Strategy, Tax Planning, Retirement Planning, Insurance Advice, Financial Education, Help Request) | Working |
| **Structured, validated output** | Ollama is given a JSON schema and Pydantic validates the result, so malformed replies are handled safely | Working |
| **Conversation memory** | Remembers the last 10 messages of each chat session | Working |
| **Real-time WebSocket chat** | Instant responses through `/interact`, plus a standalone `/chat` page | Working |
| **Role-based dashboards** | Separate views for User, Super User (financial profile, roadmap, scenarios) and Admin (approvals, user overview) | UI prototype |
| **Wallets** | Normal, Emergency and Cashback wallets with balances | UI prototype |
| **Transactions** | Searchable and filterable transaction list with category charts | UI prototype |
| **Financial roadmap** | Phased plan (Stabilization, Debt Clearance, Investment) with eligibility status | UI prototype |
| **Configurable model** | Switch models or the Ollama host with environment variables | Working |

*UI prototype* means the screen is built, but it currently uses sample data rather than a database.

---

## 8. Configuration

Settings live in `financial-model/.env` (copy `.env.example`):

| Variable | Default | Description |
|---|---|---|
| `OLLAMA_HOST` | `http://localhost:11434` | Where the Ollama server runs |
| `OLLAMA_MODEL` | `llama3.1:8b` | Model used for chat. Any model you have pulled works |
| `OLLAMA_TEMPERATURE` | `0.35` | Lower values give more consistent answers |

Suggested models:

| Model | Best for |
|---|---|
| `llama3.2:3b` | Low-memory machines |
| `llama3.1:8b` | Good balance (default) |
| `qwen2.5:7b` | Strong instruction and JSON following |

---

## 9. Troubleshooting

| Problem | Fix |
|---|---|
| Chat says "The local AI model is not available" | Start Ollama (`ollama serve`) and run `ollama pull <model>`. Check that `OLLAMA_MODEL` matches an installed model (`ollama list`) |
| `ModuleNotFoundError: conversational_model` | Run `python run.py` from inside `financial-model/src` |
| Frontend shows "Disconnected" | Make sure the backend is running on port 8000 |
| Very slow replies | Use a smaller model, close heavy apps, or use a machine with a GPU |
| Answers ignore the finance-only rule | Use a larger or better instruction-following model, and lower `OLLAMA_TEMPERATURE` |
| Port already in use | Stop the other process or change the port in `run.py` |

---

## 10. Current Status and Roadmap

**Current limitations**

- Dashboard data (wallets, transactions, admin stats) is sample data, and there is no database yet.
- There is no real authentication. Roles are switched in the interface.
- File upload in the chat is not implemented yet.
- Chat history is kept in memory and is lost when the connection closes.
- The frontend connects to `ws://localhost:8000/interact`, which is fixed in the code.

**Planned improvements**

- Add a database (PostgreSQL or SQLite) and real authentication with role-based access.
- Parse uploaded bank statements (CSV, Excel, PDF) with pandas and feed a summary to the model.
- Stream model replies token by token for a faster-feeling chat.
- Feed the user's real transactions into the assistant so advice is personalised.
- Move the WebSocket URL to an environment variable, and restrict CORS for production.
- Add automated tests, Docker support and CI.

> **Disclaimer:** Cashmate provides general educational information, not licensed financial advice. Consult a SEBI-registered advisor before making investment decisions.

---

## Author

**Durga Kumari** · [github.com/Durgajha01](https://github.com/Durgajha01)
