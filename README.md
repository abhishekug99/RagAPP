# RagAPP – Mini AI Agent using RAG, Qdrant, and Inngest

RagAPP is a lightweight **Retrieval-Augmented Generation (RAG)** based AI agent designed to answer user queries using custom knowledge instead of relying only on a language model’s internal training.  
The system combines **Qdrant** for vector search, **Inngest** for workflow orchestration and observability, and an **AI API** for embeddings and response generation.

This project demonstrates how modern AI agents can be built with **clear data flow, traceable AI requests, and scalable background processing**.

---

## What this project does

- Ingests textual data and converts it into semantic vector embeddings  
- Stores embeddings and metadata in **Qdrant** (vector database)
- Accepts user queries and retrieves the most relevant context using similarity search
- Augments the query with retrieved context (RAG)
- Sends a structured prompt to an AI API to generate grounded answers
- Uses **Inngest** to orchestrate and observe ingestion, retrieval, and generation workflows

---

## High-level architecture

Background workflows such as ingestion and embedding are handled asynchronously using Inngest.

---

## How RAG is implemented

Retrieval-Augmented Generation in this project follows these steps:

1. **Data ingestion**
   - Raw text is split into smaller semantic chunks
   - Each chunk is associated with metadata such as source or identifier

2. **Embedding**
   - Each chunk is converted into a vector embedding using an embedding model
   - Embeddings represent semantic meaning in high-dimensional space

3. **Vector storage**
   - Chunk embeddings and metadata are stored in a Qdrant collection

4. **Query time retrieval**
   - User queries are embedded using the same embedding model
   - Qdrant performs similarity search to find the most relevant chunks

5. **Augmented generation**
   - Retrieved chunks are injected into the prompt as context
   - The AI model generates an answer grounded in retrieved data

This approach reduces hallucinations and ensures responses are based on stored knowledge.

---


## How Qdrant is used and why it is important

Qdrant acts as the **knowledge memory** of the AI agent.

It stores:
- Vector embeddings
- Text chunks
- Metadata (source, document id, timestamps, etc.)

Qdrant enables:
- Fast nearest-neighbor search
- Scalable retrieval over large datasets
- Filtering and metadata-based constraints
- Incremental updates without retraining models

Without Qdrant, semantic retrieval at scale would not be feasible.

---

## How Inngest works in this project

Inngest is used as the **workflow orchestrator and observability layer**.

It manages:
- Document ingestion pipelines
- Embedding and upsert workflows
- Query → retrieve → generate pipelines
- Retry logic and failure handling

Key benefits:
- Each AI request is broken into traceable steps
- Clear visibility into data flow and failures
- Easier debugging of AI behavior
- Asynchronous and reliable background execution

Inngest provides a timeline view that helps analyze exactly how data moves through the system.

---

## AI API request lifecycle and observability

Each AI request follows a structured lifecycle:

1. Receive user query
2. Generate query embedding
3. Retrieve relevant context from Qdrant
4. Build RAG prompt
5. Send request to AI API
6. Parse and return response

Using Inngest, each step can be:
- Logged
- Timed
- Retried on failure
- Inspected independently

This makes it easier to analyze:
- Prompt size and quality
- Retrieved context relevance
- API latency and errors
- Model behavior and outputs

---

## Setup and installation

### Prerequisites

- Python 3.10 or later
- Docker (for Qdrant)
- AI API key (OpenAI or compatible provider)
- Node.js (optional, for Inngest dev server)

### RUN
- Run app - uv run uvicorn main:app
- Qdrant dp docker image set up - docker run -d --name [db name] -p 6333:6333 -v "$(pwd)/qdrant_storage:/qdrant/storage" qdrant/qdrant
-  Inngest UI - npx inngest-cli@latest dev -u http://127.0.0.1:8000/api/inngest --no-discovery
- APP UI - uv run streamlit run .\streamlit_app.py

### Steps to RUN
- 1: Run Fast API APP
- 2: set up Qdrant db
- 3: Run Inngest
- 4: Run App ui (optional)

## Environment variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_api_key_here
OPENAI_MODEL=gpt-4o-mini
OPENAI_EMBEDDING_MODEL=text-embedding-3-small

QDRANT_URL=http://localhost:6333
QDRANT_COLLECTION=rag_collection

INNGEST_EVENT_KEY=local
INNGEST_SIGNING_KEY=local