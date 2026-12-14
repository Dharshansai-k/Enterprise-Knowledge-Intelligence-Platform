# EKIP --- Enterprise Knowledge Intelligence Platform

An AI-powered document intelligence platform for uploading PDF
documents, exploring their contents, and asking natural-language
questions across one or multiple documents using Retrieval-Augmented
Generation (RAG).

## Overview

EKIP reduces the effort required to search lengthy documents. Users can
upload PDFs, generate document insights, and ask questions. The backend
retrieves relevant document chunks and uses a language model to generate
context-aware answers with source information.

## Key Features

-   User registration and login
-   PDF upload and document management
-   Document summaries, key topics, key takeaways, sections, and
    statistics
-   Natural-language question answering
-   Single-document and multi-document retrieval
-   Source information for retrieved content
-   Conversation history
-   Experimental comparison of retrieval techniques

## Architecture

``` text
User
 |
 v
React Frontend
 |
 v
FastAPI Backend
 |                         |
 v                         v
PostgreSQL           Document Processing
- Users                    |
- Documents                v
- Conversations      Text Extraction
                           |
                           v
                        Chunking
                           |
                           v
                  Sentence Embeddings
                           |
                           v
                        ChromaDB
                           |
                           v
                   Retrieval Pipeline
                Dense / BM25 / Hybrid RRF
                           |
                           v
                    Relevant Context
                           |
                           v
                        Groq API
                     GPT-OSS-20B
                           |
                           v
                  Answer with Sources
```

## How It Works

### 1. Document Ingestion

1.  The user uploads a PDF through the frontend.
2.  The backend extracts text from the document.
3.  The extracted text is split into smaller chunks.
4.  Each chunk is converted into an embedding.
5.  Embeddings and metadata are stored in ChromaDB.
6.  Application records are maintained in PostgreSQL.

### 2. Embedding Generation

EKIP uses Sentence Transformers `all-MiniLM-L6-v2` to convert text
chunks into dense numerical vectors. These vectors represent text
meaning and support semantic similarity search.

### 3. Retrieval

When a user submits a question, the retrieval pipeline searches for
relevant document chunks.

The project has evaluated: - **Dense vector retrieval:** Finds
semantically similar chunks using embeddings. - **BM25:** Ranks chunks
using keyword relevance. - **Hybrid retrieval (RRF):** Combines dense
and BM25 rankings using Reciprocal Rank Fusion.

### 4. Answer Generation

Retrieved chunks are assembled into context and sent with the user's
question to the Groq API using `openai/gpt-oss-20b`. The generated
response is returned with source information.

## Technology Stack

  Area                    Technology
  ----------------------- ----------------------------------------------
  Frontend                React.js
  Backend                 Python, FastAPI
  Relational database     PostgreSQL
  Vector database         ChromaDB
  Embedding model         Sentence Transformers --- `all-MiniLM-L6-v2`
  LLM inference           Groq API
  Language model          `openai/gpt-oss-20b`
  Retrieval experiments   Dense retrieval, BM25, Hybrid RRF
  Reranking experiment    Cross-Encoder
  API testing             Postman
  Version control         Git, GitHub

## Database Responsibilities

### PostgreSQL

Stores structured application data, including user accounts, document
records, and conversation-related information.

### ChromaDB

Stores document chunk embeddings and metadata such as document ID,
filename, and chunk index. It supports similarity-based retrieval.

The FastAPI backend coordinates operations across both databases.

## Retrieval Evaluation

A preliminary benchmark used **20 manually labeled questions**, **9
document chunks**, and **5 documents**.

  Metric          Dense        BM25   Hybrid RRF
  ------------- ------- ----------- ------------
  Precision@5      0.17    **0.23**         0.22
  Recall@5         0.70    **0.95**        0.875
  MRR             0.425   **0.767**        0.688
  Hit Rate         0.75    **0.95**         0.90
  nDCG            0.477   **0.816**        0.714

**Observation:** BM25 achieved the strongest overall results on this
particular evaluation dataset. These results are preliminary and should
not be interpreted as a universal ranking of retrieval methods.

A Cross-Encoder reranking approach was also evaluated experimentally. It
is **not integrated into the current production retrieval pipeline**.

## Project Structure

The following is a representative structure; filenames may differ as the
project evolves.

``` text
EKIP/
├── backend/
│   ├── main.py
│   ├── document_intelligence_service.py
│   ├── evaluation_dataset.json
│   ├── evaluate_retrieval.py
│   └── compare_retrieval_methods.py
├── frontend/
├── chroma_db/
├── .venv/
└── README.md
```

## Getting Started

### Prerequisites

-   Python 3.10 or later
-   Node.js and npm
-   PostgreSQL
-   Git
-   Groq API key

### 1. Clone the Repository

``` bash
git clone https://github.com/Dharshansai-k/Enterprise-Knowledge-Intelligence-Platform.git
cd Enterprise-Knowledge-Intelligence-Platform
```

### 2. Create and Activate a Python Virtual Environment

``` bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Backend Dependencies

If the requirements file is at `backend/requirements.txt`:

``` bash
pip install -r backend/requirements.txt
```

### 4. Configure Environment Variables

Configure the Groq API key and PostgreSQL connection settings using the
variable names expected by the backend.

Never commit API keys, database passwords, or other secrets to GitHub.

### 5. Start PostgreSQL

Ensure PostgreSQL is running and the database/user configured for EKIP
are available.

On Ubuntu:

``` bash
sudo systemctl start postgresql
```

### 6. Start the Backend

``` bash
cd backend
uvicorn main:app --reload
```

Health endpoint:

``` text
http://127.0.0.1:8000/health
```

### 7. Start the Frontend

Open another terminal:

``` bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by the frontend development server.

> **Note:** Confirm the dependency-file path, environment-variable
> names, database configuration, and frontend scripts against the
> current repository before following these commands. Additional
> environment-specific setup may be required.

## Future Enhancements

-   Improve query understanding and query expansion.
-   Evaluate retrieval on larger and more diverse document collections.
-   Explore advanced retrieval and reranking strategies.
-   Improve retrieval performance and scalability.
-   Add support for more document formats.
-   Enhance conversational exploration and intelligent follow-up
    questions.
-   Improve source traceability and evaluation coverage.

## Project Objectives

-   Make information discovery across documents easier.
-   Reduce manual searching through lengthy PDFs.
-   Enable natural-language interaction with document collections.
-   Apply RAG to document question answering.
-   Evaluate different information retrieval approaches.

## Author

**Kalavakunta Dharshan Sai**\
B.Tech --- Computer Science and Engineering

-   GitHub: [Dharshansai-k](https://github.com/Dharshansai-k)
-   Project: [Enterprise Knowledge Intelligence
    Platform](https://github.com/Dharshansai-k/Enterprise-Knowledge-Intelligence-Platform)

------------------------------------------------------------------------

If you find this project interesting, consider giving the repository a
star!
