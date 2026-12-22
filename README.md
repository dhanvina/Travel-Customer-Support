# 🌍 Travel Customer Support

> Build an intelligent travel and tourism customer support application using LangGraph, Ateve Web Search, NVIDIA NeMo Guardrails, Pinecone Memory and Human-in-the-Loop (HITL).

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi) ![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-176B52) ![Ateve](https://img.shields.io/badge/Ateve-Web%20Search-2563EB)

## 📖 Project overview

Travel Customer Support Agent is a multi-agent application that routes customer requests to specialized workflows for general travel assistance, booking guidance, current information research and sensitive-action approval. It combines a browser-based chat interface with a FastAPI backend, LangGraph orchestration, OpenAI models, Pinecone semantic memory and NeMo input/output safety checks.

## ✨ Key features

| Feature | Description |
|---|---|
| Multi-agent orchestration | Supervisor routes requests to specialized LangGraph nodes. |
| Ateve Web Search | Retrieves current external evidence for research queries. |
| Highlights comparison | Optionally generates answers using compact and full-text evidence and reports token usage. |
| Pinecone memory | Retrieves relevant prior conversation turns within the current session. |
| NeMo Guardrails | Checks user inputs and generated responses against configured safety policies. |
| Human-in-the-Loop | Pauses sensitive requests for explicit approval or rejection. |
| Web interface | Chat UI built with Jinja2, JavaScript and CSS. |
| FastAPI | Provides chat and approval endpoints. |

## 🏗️ System architecture

![Multi-agent architecture](docs/Ateve%20Multi-Agent%20Travel%20Support%20Architecture.png)

```mermaid
flowchart TD
    U[User / Chat UI] --> F[FastAPI]
    F --> G[NeMo Input Guardrails]
    G -->|Blocked| X[Blocked response]
    G -->|Passed| M[Recall Pinecone memory]
    M --> S[LangGraph Supervisor]
    S --> A[Support Agent]
    S --> B[Booking Agent]
    S --> R[Research Agent]
    S --> H[Approval Node]
    R --> W[Ateve Web Search]
    W --> E[Highlights and source evidence]
    E --> L[Response Agent]
    A --> L
    B --> L
    L --> O[NeMo Output Guardrails]
    O -->|Blocked| X
    O -->|Passed| V[Save conversation to Pinecone]
    H --> D{Human decision}
    D -->|Approve or reject| C[Fixed confirmation]
    C --> V
    V --> Z[Final response]
```
### Agent responsibilities

| Agent / node | Responsibility |
|---|---|
| Supervisor | Classifies intent and selects the appropriate route. |
| Support | Provides general, timeless travel guidance. |
| Booking | Explains booking and cancellation procedures without executing transactions. |
| Research | Generates a search query, calls Ateve and prepares evidence. |
| Response | Synthesizes answers using LLM and available context. |
| Approval | Uses LangGraph interrupts to request a human decision. |

## 🧰 Technology stack

| Layer | Technology |
|---|---|
| Language | Python |
| Agent orchestration | LangGraph |
| LLM | Groq API |
| Search | Ateve Web Search API |
| Safety | NVIDIA NeMo Guardrails |
| Vector memory | Pinecone |
| Embeddings | Need to update |
| Backend | FastAPI, Uvicorn |
| Frontend | Jinja2, HTML, CSS, JavaScript |
| Deployment architecture (design) | Need to update |

## 📁 Project structure


## 🚀 Getting started

### 1. Prerequisites

- Python 3.15.2
- UV
- Groq API key
- Ateve API key
- Pinecone API key and access to a supported serverless region

### 2. Install dependencies

Clone this repository, then open a terminal in its root directory.

```bash
setup uv
```

Alternatively, create a virtual environment with `python -m venv .venv`, activate it for your operating system and install the same requirements.

### 3. Configure environment variables

Create a `.env` file in the project root using your own credentials:

```dotenv
OPENAI_API_KEY=your_openai_api_key
ATEVE_API_KEY=your_ateve_api_key
PINECONE_API_KEY=your_pinecone_api_key

OPENAI_MODEL=gpt-4o-mini
ATEVE_BASE_URL=https://api.ateve.ai
PINECONE_INDEX_NAME=travel-support-memory
PINECONE_CLOUD=aws
PINECONE_REGION=us-east-1
```

The Pinecone index is initialized on startup if it does not exist. An existing index must be dense, 1,536-dimensional and use cosine similarity. The NeMo model is configured separately in `guardrails/config.yml`.

> Never commit or distribute your `.env` file or API credentials. API usage may incur provider charges.

### 4. Run the application

```bash
uvicorn app.main:app --reload
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser. Interactive API documentation is available at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

## 💬 Example use cases

| Example prompt | Expected workflow |
|---|---|
| What should I pack for a long-haul flight? | Support |
| How do I change a hotel reservation? | Booking guidance |
| What are the current visa requirements for an Indian citizen visiting Japan? | Research with Ateve |
| What is the latest baggage policy for Emirates? | Research with Ateve |
| Cancel my flight reservation. | Human approval (simulation only) |

Try the Highlights comparison option with a research question to inspect the reported token usage.

## 🔌 API reference

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Opens the chat interface and establishes a session cookie. |
| POST | `/api/chat` | Processes a question and optionally compares evidence modes. |
| POST | `/api/approve` | Resumes a pending approval workflow. |
| GET | `/docs` | FastAPI interactive API documentation. |

Chat request example (requires a session cookie from `GET /`):

```json
{"question": "What is the latest Emirates baggage policy?", "compare": true}
```

Approval request example (use the actual ID returned by the chat endpoint and the same session):

```json
{"approved": true, "approval_id": "returned_approval_id"}
```

## 🧠 Memory, safety and human oversight

Pinecone stores conversation text and embeddings in session-specific namespaces and retrieves up to four relevant matches for each request. NeMo Guardrails checks inputs and generated outputs, including the optional comparison answer. Fixed approval confirmations follow a separate path.

Sensitive actions such as refunds, cancellations, payments and booking modifications trigger a LangGraph interrupt. Approval resumes the workflow but **does not execute a real external transaction**. No airline, hotel or payment booking API is connected.

## ⚠️ Current limitations and production considerations

- This is an educational implementation; production readiness has not been established.
- Session tracking, pending approvals and LangGraph checkpoints are in process memory. Restarting the server loses this state; durable storage and authentication are needed for multi-user production deployments.
- Conversation text is stored in Pinecone. Avoid sensitive personal data and implement retention, deletion and privacy controls before public use.
- Search evidence may be incomplete or outdated; verify consequential travel information with official providers.
- Guardrails reduce risk but do not guarantee safety or factual accuracy.
- Add automated tests, monitoring, rate limiting, HTTPS and secure credential management before deploying publicly.

## 📚 Documentation

- [Project documentation](docs/Travel-Support-AI-Documentation.md)
- [Implementation order](docs/Travel-Support-AI-Implementation-Order.md)
- [Ateve](https://ateve.ai/)

---