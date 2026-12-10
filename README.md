<div align="center">

# 🤖 Agentic Chatbot using LangGraph

**A tool-using AI assistant built with LangGraph, Google Gemini and Streamlit: it searches the web, reads your PDFs, checks the weather and stocks, and asks for your approval before it acts.**

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![LangGraph](https://img.shields.io/badge/LangGraph-1.x-1C3C3C?logo=langchain&logoColor=white)](https://github.com/langchain-ai/langgraph)
[![Gemini](https://img.shields.io/badge/Google-Gemini%202.5%20Flash-4285F4?logo=google&logoColor=white)](https://ai.google.dev/)
[![Streamlit](https://img.shields.io/badge/Streamlit-UI-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![AWS EC2](https://img.shields.io/badge/Deploy-AWS%20EC2-FF9900?logo=amazonaws&logoColor=white)](https://aws.amazon.com/ec2/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

---

## ✨ Features

| | Feature | Description |
|---|---|---|
| 🧠 | **Agentic reasoning** | A LangGraph `StateGraph` decides, at every turn, whether to answer directly or call a tool. |
| 📄 | **Chat with your PDFs (RAG)** | Attach a PDF to the chat input; it is split, embedded with Gemini embeddings and stored in a FAISS index. |
| 🌐 | **Web search** | Up-to-date answers through the Tavily search API. |
| 🌦️ | **Live weather** | Current conditions for any city via OpenWeather. |
| 📈 | **Stock prices** | Latest quotes through Alpha Vantage. |
| 🛒 | **Human-in-the-loop** | Simulated stock purchases pause the graph with `interrupt()` and wait for your **yes / no**. |
| 🧮 | **Calculator** | Safe evaluation of math expressions. |
| 💬 | **Persistent conversations** | Every thread is saved in SQLite, so you can reopen, continue and rename past chats. |
| 🏷️ | **Auto-generated titles** | The LLM names each conversation from its first message. |
| ⚡ | **Streaming responses** | Tokens stream live, with a status box showing which tool is running. |
| 🔍 | **Tracing** | Optional LangSmith tracing for every run. |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U([👤 User]) -->|message / PDF| UI[Streamlit UI<br/>app.py]
    UI -->|stream| G

    subgraph G[LangGraph agent · backend.py]
        direction LR
        S((START)) --> C[chat_node<br/>Gemini 2.5 Flash]
        C -->|tool call?| T[ToolNode]
        T --> C
        C -->|final answer| E((END))
    end

    T --> R[📄 rag_tool<br/>FAISS]
    T --> W[🌐 Tavily search]
    T --> WX[🌦️ Weather]
    T --> SP[📈 Stock price]
    T --> P[🛒 purchase_stock<br/>⏸ interrupt]
    T --> K[🧮 Calculator]

    G <--> DB[(SQLite<br/>chatbot.db)]
```

- **`chat_node`**: Gemini, bound to all tools, picks the next step.
- **`tools_condition`**: routes to the `ToolNode` when the model requests a tool and loops back until a final answer is ready.
- **`SqliteSaver` checkpointer**: stores the graph state per `thread_id`, which provides conversation memory and makes it possible to resume after a human-in-the-loop interrupt.

---

## 📁 Project structure

```
Agentic-Chatbot-using-LangGraph/
├── app.py                 # Streamlit front end: chat UI, threads, PDF upload, HITL approval
├── backend.py             # LangGraph graph, LLM, tools, RAG, SQLite persistence
├── requirements.txt       # Python dependencies
├── Dockerfile             # Production container image
├── .dockerignore
├── .github/workflows/     # CI/CD pipeline: Docker Hub → AWS EC2
└── LICENSE
```

---

## 🚀 Getting started

### 1. Prerequisites

- Python **3.11+**
- API keys for:
  - [Google AI Studio](https://aistudio.google.com/) (Gemini LLM and embeddings)
  - [Tavily](https://tavily.com/) (web search)
  - [OpenWeather](https://openweathermap.org/api) (weather)
  - [LangSmith](https://smith.langchain.com/) (optional, tracing)

### 2. Clone and install

```bash
git clone https://github.com/somaiyassine/Agentic-Chatbot-using-LangGraph.git
cd Agentic-Chatbot-using-LangGraph

python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_google_api_key
TAVILY_API_KEY=your_tavily_api_key
OPENWEATHER_API_KEY=your_openweather_api_key

# Optional: LangSmith tracing
LANGSMITH_TRACING=true
LANGSMITH_ENDPOINT=https://api.smith.langchain.com
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_PROJECT=agentic-chatbot
```

> ⚠️ `.env` is listed in `.gitignore`. Never commit your keys.

### 4. Run

```bash
streamlit run app.py
```

Open **http://localhost:8501** in your browser 🎉

---

## 🐳 Run with Docker

```bash
# Build the image
docker build -t agentic-chatbot .

# Run it with your keys
docker run -d --name stapp -p 8501:8501 --env-file .env agentic-chatbot
```

The image is based on `python:3.11-slim` and runs Streamlit in headless mode on port `8501`.

---

## ⚙️ CI/CD: GitHub Actions → Docker Hub → AWS EC2

Every push to `main` (except README-only changes) triggers [`.github/workflows`](.github/workflows):

```mermaid
flowchart LR
    A[Push to main] --> B[✅ Continuous Integration]
    B --> C[🐳 Build & push image<br/>to Docker Hub]
    C --> D[🚀 Deploy on EC2<br/>self-hosted runner]
    D --> E[❤️ Health check<br/>/_stcore/health]
```

**Required GitHub secrets**

| Secret | Purpose |
|---|---|
| `DOCKER_USERNAME`, `DOCKER_PASSWORD` | Docker Hub login |
| `IMAGE_NAME` | Docker Hub repository name |
| `GOOGLE_API_KEY` | Gemini LLM and embeddings |
| `TAVILY_API_KEY` | Web search |
| `OPENWEATHER_API_KEY` | Weather tool |
| `LANGSMITH_TRACING`, `LANGSMITH_ENDPOINT`, `LANGSMITH_API_KEY`, `LANGSMITH_PROJECT` | Tracing |

The EC2 instance must have Docker installed and be registered as a **self-hosted GitHub Actions runner**. The app is served on port `8501`, so open that port in the instance's security group.

---

## 💡 Example prompts

```text
What's the weather in Tunis right now?
What is the current price of AAPL?
Buy 10 shares of TSLA            ← you'll be asked to approve
Search the latest news about LangGraph
What is sqrt(144) * 12.5?
Summarize the PDF I just uploaded
```

---

## 🛠️ Tech stack

**LangGraph** · **LangChain** · **Google Gemini 2.5 Flash** · **Gemini Embeddings** · **FAISS** · **Tavily** · **Streamlit** · **SQLite** · **Docker** · **GitHub Actions** · **AWS EC2** · **LangSmith**

---

## 📜 License

Released under the [MIT License](LICENSE).

<div align="center">

⭐ If you find this project useful, consider giving it a star!

</div>
