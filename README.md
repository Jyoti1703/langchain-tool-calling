# Intelligent LangChain Agent with RAG

A mini practice project demonstrating how to build an intelligent AI agent using **LangChain**, **OpenAI**, and **FAISS**. The agent can perform arithmetic operations, search the web for real-time information, and answer questions from a local document using Retrieval-Augmented Generation (RAG).

## Features

- Tool-calling AI agent
- Arithmetic tools (Addition, Subtraction, Multiplication)
- Web search using DuckDuckGo
- Retrieval-Augmented Generation (RAG)
- Document chunking with Recursive Character Text Splitter
- Vector embeddings using OpenAI Embeddings
- FAISS vector database for semantic search
- Hybrid agent combining tools and document retrieval

## Tech Stack

- Python 3.11+
- LangChain
- OpenAI
- FAISS
- DuckDuckGo Search
- Jupyter Notebook

## Project Structure

```text
Intelligent-LangChain-Agent-with-RAG/
│
├── notebooks/
│   └── Intelligent_LangChain_Agent_with_RAG.ipynb
│
├── sample_document.txt
├── requirements.txt
├── README.md
├── .gitignore
└── .env
```

## Installation

Clone the repository

```bash
git clone <repository-url>
cd Intelligent-LangChain-Agent-with-RAG
```

Create a virtual environment

```bash
python -m venv .venv
```

Activate the environment

### Windows

```bash
.venv\Scripts\activate
```

### Linux / macOS

```bash
source .venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

or, if using **uv**

```bash
uv sync
```

## Environment Variables

Create a `.env` file in the project root.

```env
OPENAI_API_KEY=your_openai_api_key
```

## Running the Project

Open the notebook inside the `notebooks` folder and execute each cell sequentially.

The notebook demonstrates:

1. Creating custom LangChain tools
2. Integrating DuckDuckGo web search
3. Building a LangChain agent
4. Loading and splitting documents
5. Creating embeddings
6. Building a FAISS vector database
7. Implementing Retrieval-Augmented Generation (RAG)
8. Building a hybrid agent using tools and document retrieval

## Sample Queries

### Arithmetic

```
What is 47 multiplied by 12?
```

### Document Search

```
What are the main components of LangChain?
```

### Web Search

```
What are the latest developments in AI this week?
```

## Learning Objectives

This project demonstrates:

- LangChain tools
- Tool calling agents
- Prompt engineering
- OpenAI Embeddings
- FAISS vector databases
- Retrieval-Augmented Generation (RAG)
- Hybrid AI agents

## Future Improvements

- Streamlit interface
- Chat memory
- Multiple document support
- PDF ingestion
- Conversation history
- Source citations
- LangSmith tracing

## License

This project is created for learning and educational purposes.