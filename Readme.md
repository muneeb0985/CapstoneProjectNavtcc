# ⚖️ AI-Powered Contract Audit & Legal Risk Analysis System

### Intelligent Contract Analysis | Retrieval-Augmented Generation (RAG) | Semantic Search | AI-Powered Risk Assessment

An AI-powered contract analysis system designed to simplify the review, understanding, and comparison of legal and business contracts using **Natural Language Processing (NLP)**, **Retrieval-Augmented Generation (RAG)**, and **Large Language Models (LLMs)**.

The system allows users to upload PDF contracts, extract and process document content, identify potential risks, ask questions in natural language, and compare contractual information through AI-generated analysis.

Built with **Python, FastAPI, PostgreSQL, pgvector, Sentence Transformers, and Groq**, the application combines document processing, vector embeddings, semantic retrieval, and generative AI in a unified backend solution.

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" alt="Python"/>   \<img src="[https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge\&logo=fastapi\&logoColor=white)" alt="FastAPI"/>   \<img src="[https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge\&logo=postgresql\&logoColor=white)" alt="PostgreSQL"/>   \<img src="[https://img.shields.io/badge/pgvector-Vector_Search-336791?style=for-the-badge](https://img.shields.io/badge/pgvector-Vector_Search-336791?style=for-the-badge)" alt="pgvector"/>   \<img src="[https://img.shields.io/badge/Sentence_Transformers-Embeddings-7952B3?style=for-the-badge](https://img.shields.io/badge/Sentence_Transformers-Embeddings-7952B3?style=for-the-badge)" alt="Sentence Transformers"/>   \<img src="[https://img.shields.io/badge/Groq-LLM_Integration-F55036?style=for-the-badge](https://img.shields.io/badge/Groq-LLM_Integration-F55036?style=for-the-badge)" alt="Groq"/>   \<img src="[https://img.shields.io/badge/LangChain-Integration-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white](https://img.shields.io/badge/LangChain-Integration-1C3C3C?style=for-the-badge\&logo=langchain\&logoColor=white)" alt="LangChain"/> \</p>

\<p align="center">   \<strong>Contract Intelligence • Semantic Retrieval • Legal Risk Analysis • Generative AI\</strong> \</p>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Project Objectives](#-project-objectives)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [System Architecture](#-system-architecture)
- [RAG Pipeline](#-rag-pipeline)
- [Database Design](#-database-design)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Environment Configuration](#-environment-configuration)
- [Running the Application](#-running-the-application)
- [API Documentation](#-api-documentation)
- [API Endpoints](#-api-endpoints)
- [Contract Risk Assessment](#-contract-risk-assessment)
- [Security Considerations](#-security-considerations)
- [Future Improvements](#-future-improvements)
- [Learning Outcomes](#-learning-outcomes)
- [Disclaimer](#-disclaimer)

---

## 📖 Overview

Legal and business contracts often contain lengthy clauses, financial obligations, liability conditions, penalties, and termination requirements. Reviewing these documents manually can be time-consuming, especially when organizations need to analyze or compare multiple agreements.

The **AI-Powered Contract Audit & Legal Risk Analysis System** addresses this challenge through intelligent document processing, semantic search, and generative AI.

Users can upload PDF contracts, which are processed through the following workflow:

1. Extract text from PDF pages using `pypdf`.
2. Divide the extracted content into smaller text chunks.
3. Generate numerical embeddings using Sentence Transformers.
4. Store contract information, chunks, and embeddings in PostgreSQL with pgvector.
5. Retrieve relevant contract sections through vector similarity search.
6. Send the retrieved context to a Groq-hosted LLM.
7. Generate contextual answers and preliminary risk assessments.

The application also supports AI-assisted comparison of two contracts, helping users understand important financial, liability, and contractual differences.

### Project Highlights

| Component                 | Implementation           |
| ------------------------- | ------------------------ |
| Programming Language      | Python                   |
| Backend Framework         | FastAPI                  |
| Database                  | PostgreSQL               |
| Vector Database Extension | pgvector                 |
| Database Connectivity     | asyncpg                  |
| PDF Processing            | pypdf                    |
| Embedding Framework       | Sentence Transformers    |
| Embedding Model           | all-MiniLM-L6-v2         |
| Embedding Dimensions      | 384                      |
| LLM Provider              | Groq                     |
| LLM Integration           | LangChain Groq           |
| Configured LLM            | openai/gpt-oss-120b      |
| Retrieval Method          | Vector Similarity Search |
| Retrieved Context         | Top 3 Relevant Chunks    |
| Supported Document Format | PDF                      |

---

## 🎯 Problem Statement

Businesses regularly work with contracts containing important information about financial responsibilities, vendor agreements, liability, penalties, expiration dates, and termination conditions.

Manually reviewing these documents creates several challenges:

- Finding specific information in lengthy contracts.
- Identifying potentially risky clauses.
- Understanding complicated contractual language.
- Comparing agreements from different vendors.
- Locating important contractual conditions.
- Spending significant time reviewing repetitive documents.

### Proposed Solution

This project provides an AI-assisted contract analysis workflow that:

1. Accepts PDF contract uploads.
2. Extracts text from individual document pages.
3. Divides extracted content into smaller chunks.
4. Generates vector embeddings for semantic retrieval.
5. Retrieves relevant contract sections based on user questions.
6. Uses an LLM to generate contextual answers.
7. Produces preliminary safety scores and risk explanations.
8. Compares two contracts and highlights important differences.

---

## 🎯 Project Objectives

The main objectives of this project are:

- Automate the initial processing of PDF contracts.
- Make contract information easier to search and understand.
- Implement semantic search using vector embeddings.
- Apply RAG to generate answers based on retrieved contract content.
- Identify potentially risky contractual information.
- Compare two contracts using AI-generated analysis.
- Organize contract information using a relational database.
- Support tenant-based contract data retrieval.

---

## 🚀 Key Features

### 1. PDF Contract Upload

Users can upload PDF contracts along with their associated information.

The upload process supports:

- Contract title.
- Vendor name.
- Contract value.
- PDF document.
- Tenant identifier.

After receiving the document, the application extracts its content, generates embeddings, performs preliminary AI analysis when available, and stores the processed information in PostgreSQL.

### 2. PDF Text Extraction

The system processes PDF documents page by page using `pypdf`.

Extracted text is associated with its original page number, helping preserve page-level information for subsequent retrieval and citation.

**Technology:** `pypdf`

### 3. Intelligent Text Chunking

Long documents are divided into smaller sections to support embedding generation and semantic retrieval.

The main API uses character-based chunking:

| Parameter     |            Value |
| ------------- | ---------------: |
| Chunk Size    | 1,000 characters |
| Chunk Overlap |   200 characters |
| Page Tracking |          Enabled |

The separate PDF utility module provides another chunking implementation:

| Parameter     |      Value |
| ------------- | ---------: |
| Chunk Size    |  500 words |
| Chunk Overlap |   50 words |
| Chunk Index   | Maintained |
| Page Tracking | Maintained |

Each generated chunk can be processed independently to create its own vector embedding.

### 4. Text Embedding Generation

The application uses the pretrained Sentence Transformer model:

**Model:** `all-MiniLM-L6-v2`

This model converts document chunks and user queries into 384-dimensional numerical vectors.

These embeddings represent semantic information and allow the application to retrieve relevant content based on meaning rather than relying only on exact keyword matching.

### 5. Semantic Contract Search

The application uses PostgreSQL and pgvector to perform vector similarity searches.

When a user submits a question:

1. The question is converted into an embedding.
2. The embedding is compared with stored contract chunk embeddings.
3. Relevant chunks are ranked using cosine distance.
4. The three closest matching chunks are retrieved.
5. Retrieved content is prepared for AI analysis.

### 6. AI-Powered Question Answering

Users can ask natural-language questions about uploaded contracts.

Example questions:

- What are the termination conditions?
- What are the financial obligations?
- Are there any liability-related risks?
- What penalties are mentioned?
- What is the expiration date?
- What are the important contractual responsibilities?

The application retrieves relevant document sections and sends them to the Groq LLM to generate a contextual response.

### 7. Contract Safety Scoring

The system provides a preliminary safety score between 0 and 100, together with an explanation.

The current implementation supports:

- LLM-generated safety scores during contract upload when Groq is available.
- A default score when AI analysis is unavailable.
- Basic keyword-based risk detection when retrieving contracts without an existing safety score.

### 8. AI-Powered Contract Comparison

The comparison endpoint accepts contract IDs and retrieves contract information for analysis.

The Groq LLM is instructed to compare the selected contracts across several areas:

- Executive Summary.
- Key Financial Differences.
- Risk and Liability Variance.
- Bottom-line Recommendation.

The result is an AI-generated comparison highlighting important differences between the two contracts.

The current implementation compares the first two retrieved contract records.

### 9. Tenant-Based Data Retrieval

The application includes tenant identifiers in its contract storage and retrieval workflow.

Tenant information is used by contract listing, upload, and semantic query operations to identify the relevant tenant's data.

---

## 🛠️ Technology Stack

### Backend Technologies

| Technology    | Purpose                              |
| ------------- | ------------------------------------ |
| Python        | Main programming language            |
| FastAPI       | REST API development                 |
| Pydantic      | Request validation and data models   |
| asyncpg       | Asynchronous PostgreSQL connectivity |
| PostgreSQL    | Relational data storage              |
| pgvector      | Vector storage and similarity search |
| python-dotenv | Environment variable management      |
| Uvicorn       | ASGI development server              |

### AI and Document Processing

| Technology            | Purpose                      |
| --------------------- | ---------------------------- |
| Sentence Transformers | Text embedding generation    |
| all-MiniLM-L6-v2      | Pretrained embedding model   |
| Groq                  | Hosted LLM inference         |
| LangChain Groq        | Integration with Groq models |
| pypdf                 | PDF text extraction          |

### Core Concepts

- Natural Language Processing (NLP)
- Retrieval-Augmented Generation (RAG)
- Semantic Search
- Vector Embeddings
- Cosine Similarity
- Document Chunking
- Large Language Models (LLMs)
- Prompt Engineering
- Context-Based Question Answering
- Asynchronous API Development
- Tenant-Based Data Retrieval

---

## 🏗️ System Architecture

The application follows a document ingestion, vector retrieval, and AI generation architecture.

### High-Level Architecture

```text
                     USER / CLIENT
                           |
                           v
                    FASTAPI BACKEND
                           |
           +---------------+---------------+
           |               |               |
           v               v               v
       PDF UPLOAD       QUERY API      COMPARE API
           |               |               |
           v               v               v
     TEXT EXTRACTION   QUERY TEXT     CONTRACT DATA
           |               |               |
           v               v               |
      TEXT CHUNKING   QUERY EMBEDDING       |
           |               |               |
           v               v               |
      EMBEDDING       VECTOR SEARCH         |
      GENERATION           |                |
           |               v                |
           |          TOP 3 CHUNKS          |
           |               |                |
           +---------------+----------------+
                           |
                           v
                      POSTGRESQL
                           |
                         pgvector
                           |
                           v
                     RETRIEVED DATA
                           |
                           v
                        GROQ LLM
                           |
                           v
                   AI-GENERATED OUTPUT
```

### Architecture Components

| Component            | Responsibility                                     |
| -------------------- | -------------------------------------------------- |
| FastAPI              | Handles API requests and application logic         |
| PDF Processor        | Extracts text from uploaded PDF documents          |
| Text Chunker         | Divides documents into smaller sections            |
| Sentence Transformer | Generates 384-dimensional embeddings               |
| PostgreSQL           | Stores contract records and document chunks        |
| pgvector             | Performs vector similarity searches                |
| Groq LLM             | Generates contextual answers and contract analysis |
| asyncpg              | Handles asynchronous database operations           |

---

## 🧠 RAG Pipeline

The project implements a Retrieval-Augmented Generation workflow using document embeddings, semantic retrieval, and a generative AI model.

### 1. Document Ingestion

When a user uploads a PDF contract:

1. FastAPI receives the uploaded document.
2. `pypdf` extracts text from each page.
3. The extracted page content is collected.
4. The document is divided into smaller chunks.
5. Sentence Transformers generates document embeddings.
6. Contract details are saved in PostgreSQL.
7. Individual chunks and their embeddings are stored in the `contract_chunks` table.

### 2. Embedding Generation

The application uses:

**Model:** `all-MiniLM-L6-v2`

The model converts text into a 384-dimensional vector representation.

Example:

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")

text = "What are the contract termination conditions?"

embedding = model.encode(text).tolist()

print(len(embedding))
```

The output contains 384 numerical values representing the semantic information of the input text.

### 3. Semantic Retrieval

When a user asks a question, the application:

1. Converts the question into a vector embedding.
2. Compares the query vector with stored chunk embeddings.
3. Calculates cosine distance.
4. Retrieves the three closest matching chunks.
5. Collects the relevant text and page information.

The main API uses the pgvector cosine distance operator:

```sql
SELECT
    c.title,
    c.vendor,
    c.value,
    chk.page_number,
    chk.chunk_text,
    (chk.embedding <=> $1::vector) AS distance
FROM contract_chunks chk
JOIN contracts c
    ON chk.contract_id = c.id
WHERE chk.tenant_id = $2
ORDER BY distance ASC
LIMIT 3;
```

The `<=>` operator calculates cosine distance between vectors. A smaller distance indicates a closer match.

### 4. Context Preparation

The retrieved chunks are combined into a context containing:

- Contract text.
- Original page numbers.
- Relevant document sections.

This context is passed to the LLM along with the user's question.

### 5. AI Response Generation

The Groq LLM receives the question and retrieved contract context.

Its instructions include:

- Answer the user's question.
- Analyze the provided contract information.
- Identify potential legal risks.
- Identify financial risks.
- Identify operational risks.

The model generates a response using the supplied context.

### RAG Workflow

```text
                PDF CONTRACT
                      |
                      v
                PDF EXTRACTION
                      |
                      v
                 TEXT CHUNKING
                      |
                      v
              EMBEDDING GENERATION
                      |
                      v
                 VECTOR STORAGE
                      |
                      |
                 USER QUESTION
                      |
                      v
                QUERY EMBEDDING
                      |
                      v
                SEMANTIC RETRIEVAL
                      |
                      v
              TOP 3 RELEVANT CHUNKS
                      |
                      v
                CONTEXT PREPARATION
                      |
                      v
                    GROQ
                      |
                      v
               AI-GENERATED ANSWER
                      |
                      v
                  CITATIONS
```

---

## 🗄️ Database Design

The application uses PostgreSQL with the pgvector extension.

Two main tables are automatically initialized when the FastAPI application starts.

### 1. Contracts Table

Stores the primary information associated with each uploaded contract.

| Column            | Description                        |
| ----------------- | ---------------------------------- |
| `id`              | Unique contract identifier         |
| `tenant_id`       | Tenant identifier                  |
| `title`           | Contract title                     |
| `vendor`          | Vendor name                        |
| `value`           | Contract value                     |
| `content`         | Complete extracted contract text   |
| `safety_score`    | Contract safety score              |
| `rationale`       | Explanation of the safety score    |
| `expiration_date` | Contract expiration date           |
| `embedding`       | 384-dimensional document embedding |
| `created_at`      | Contract creation timestamp        |

### 2. Contract Chunks Table

Stores individual text sections extracted from uploaded contracts.

| Column        | Description                     |
| ------------- | ------------------------------- |
| `id`          | Unique chunk identifier         |
| `contract_id` | Associated contract ID          |
| `tenant_id`   | Tenant identifier               |
| `page_number` | Original PDF page number        |
| `chunk_text`  | Extracted text section          |
| `embedding`   | 384-dimensional chunk embedding |

### Database Relationship

```text
              CONTRACTS
                  |
                  | 1
                  |
                  | N
                  |
                  v
            CONTRACT_CHUNKS
```

A single contract can contain multiple document chunks.

The relationship is maintained through `contract_id`, which references the primary key of the `contracts` table.

The foreign key uses `ON DELETE CASCADE`, meaning dependent chunks are deleted when their associated contract is deleted.

---

## 📂 Project Structure

The following structure represents the modules described in the implementation. Adjust filenames if your repository uses a different structure.

```text
contract-audit-system/
│
├── main.py
│   └── FastAPI application and API endpoints
│
├── pdf_processor.py
│   └── PDF extraction, chunking, and embeddings
│
├── reset_db.py
│   └── Database reset utility
│
├── requirements.txt
│   └── Python dependencies
│
├── .env
│   └── Environment configuration
│
└── README.md
    └── Project documentation
```

### Module Responsibilities

| File               | Description                                                                                                              |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `main.py`          | Application startup, database initialization, PDF uploads, contract listing, semantic querying, and contract comparison. |
| `pdf_processor.py` | Provides separate PDF extraction, word-based chunking, and embedding generation utilities.                               |
| `reset_db.py`      | Development utility that drops the contracts table and its dependent data.                                               |
| `requirements.txt` | Contains the Python dependencies.                                                                                        |
| `.env`             | Stores database connection details and the Groq API key.                                                                 |
| `README.md`        | Project documentation.                                                                                                   |

---

## ⚙️ Getting Started

Follow these steps to set up and run the backend locally.

### Prerequisites

Install the following software:

- Python 3.10 or later.
- PostgreSQL.
- PostgreSQL pgvector extension.
- pip package manager.
- Git.
- Groq API key.

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/contract-audit-system.git
```

### 2. Navigate to the Project Directory

```bash
cd contract-audit-system
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment.

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

Install the required Python packages:

```bash
pip install fastapi uvicorn asyncpg pypdf sentence-transformers langchain-groq python-dotenv python-multipart
```

Alternatively, create a `requirements.txt` file:

```text
fastapi
uvicorn
asyncpg
pypdf
sentence-transformers
langchain-groq
python-dotenv
python-multipart
```

Install dependencies using:

```bash
pip install -r requirements.txt
```

### 5. Configure PostgreSQL

Create a database named `Contract`:

```sql
CREATE DATABASE Contract;
```

Make sure pgvector is installed on your PostgreSQL server.

Connect to the `Contract` database and enable the extension:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

The application also attempts to enable the extension automatically during startup.

---

## 🔑 Environment Configuration

Create a `.env` file in the project root:

```env
DATABASE_URL=postgresql://postgres:your_password@localhost:5432/Contract

GROQ_API_KEY=your_groq_api_key
```

Replace the example values with your actual PostgreSQL credentials and Groq API key.

**Important:**

- Never commit your `.env` file to GitHub.
- Do not expose API keys or database credentials in a public repository.
- Use secure configuration when deploying the application.

---

## ▶️ Running the Application

Start the FastAPI development server:

```bash
uvicorn main:app --reload
```

The application will run at:

```text
http://127.0.0.1:8000
```

During startup, the application:

1. Loads the Sentence Transformer model.
2. Initializes the Groq LLM if an API key is available.
3. Establishes a PostgreSQL connection pool.
4. Enables the pgvector extension.
5. Creates the required database tables if they do not exist.

The embedding model is downloaded or loaded from its local cache when initialized for the first time.

---

## 🔌 API Documentation

FastAPI automatically generates interactive API documentation.

After starting the application, open:

| Documentation | URL                           |
| ------------- | ----------------------------- |
| Swagger UI    | `http://127.0.0.1:8000/docs`  |
| ReDoc         | `http://127.0.0.1:8000/redoc` |

Swagger UI allows you to:

- Inspect available API endpoints.
- Upload PDF contracts.
- Provide request parameters.
- Submit natural-language questions.
- Compare contracts.
- View API responses.

---

## 📡 API Endpoints

The backend provides endpoints for contract management, PDF uploading, semantic search, and contract comparison.

| Method | Endpoint            | Description                                         |
| ------ | ------------------- | --------------------------------------------------- |
| GET    | `/contracts`        | Retrieves contracts for a tenant.                   |
| GET    | `/api/contracts`    | Alternative contract retrieval route.               |
| POST   | `/contracts/upload` | Uploads and processes a PDF contract.               |
| POST   | `/api/upload`       | Alternative upload route.                           |
| POST   | `/query`            | Performs semantic search and AI question answering. |
| POST   | `/api/query`        | Alternative query route.                            |
| POST   | `/compare`          | Compares two selected contracts.                    |
| POST   | `/api/compare`      | Alternative comparison route.                       |

### 1. Retrieve Contracts

**Request**

```http
GET /contracts?tenant=tenant-1
```

Returns contract information such as:

- Contract ID.
- Contract name.
- Vendor.
- Contract value.
- Safety score.
- Risk score.
- Risk category.
- Risk explanation.
- Expiration date.

### 2. Upload a Contract

**Request**

```http
POST /contracts/upload
```

**Query Parameters**

| Parameter | Description    |
| --------- | -------------- |
| `title`   | Contract title |
| `vendor`  | Vendor name    |
| `value`   | Contract value |

**Request Header**

```http
X-Tenant-ID: tenant-1
```

**Request Body**

Upload a PDF document using the `file` form-data field.

The endpoint extracts the PDF content, generates embeddings, performs preliminary AI analysis when available, and stores the contract and its chunks.

### 3. Query a Contract

**Request**

```http
POST /query
```

**Request Body**

```json
{
  "query": "What are the termination conditions?",
  "tenant": "tenant-1"
}
```

**Example Response**

```json
{
  "found": true,
  "answer": "AI-generated contract analysis...",
  "citations": [
    {
      "page": 2,
      "excerpt": "Contract termination information...",
      "similarity_score": 0.85
    }
  ]
}
```

The response contains an answer and citation information associated with the retrieved document chunks.

*The example is illustrative. Actual answers, page numbers, and similarity scores depend on the uploaded contracts.*

### 4. Compare Contracts

**Request**

```http
POST /compare
```

**Request Body**

```json
{
  "contract_ids": [1, 2],
  "tenant": "tenant-1"
}
```

The endpoint retrieves contract records and generates an AI-based comparison when the Groq LLM is available.

The current implementation compares the first two retrieved contract records.

---

## 📊 Contract Risk Assessment

The application provides a preliminary mechanism for evaluating contract safety.

### Safety Score

The safety score ranges from 0 to 100.

A higher score represents a lower estimated risk according to the application's current scoring logic.

The risk score is calculated using:

```python
risk_score = 100 - safety_score
```

### Risk Classification

The application currently uses the following classification:

| Safety Score | Risk Category |
| ------------ | ------------- |
| 70–100       | Low           |
| 0–69         | High          |

### Risk Detection Methods

**1. LLM-Based Analysis**

When the Groq LLM is available, the application sends extracted contract content for analysis and requests:

- A safety score.
- A short explanation.
- An expiration date.

**2. Keyword-Based Fallback**

When a contract does not already have a safety score, the contract listing endpoint checks for certain risk-related phrases:

- Unlimited liability.
- Severe penalty.
- Indemnify without limit.
- Forfeiture.

If one or more of these phrases are detected, the fallback assigns a lower safety score.

Otherwise, it assigns a default score.

**Important:** These scoring methods are preliminary. They do not constitute a complete legal risk assessment or verified legal advice.

---

## 🔐 Security and Reliability Considerations

The current implementation provides basic tenant-based data retrieval. Additional controls should be implemented before production deployment.

Recommended improvements include:

- Implement authentication and authorization.
- Enforce tenant ownership checks across all endpoints.
- Apply tenant filtering to the contract comparison endpoint.
- Remove hardcoded database credentials and use secure configuration.
- Restrict CORS to trusted frontend origins.
- Validate uploaded PDF files.
- Add file-size limits.
- Handle scanned PDFs that require OCR.
- Improve error handling and application logging.
- Validate LLM-generated JSON and response content.
- Add database indexes and optimize vector retrieval.
- Protect sensitive contract information.

---

## 🔮 Future Improvements

The project can be extended with additional functionality to improve its capabilities and reliability.

- [ ] **User Authentication:** Implement secure login and role-based access control.
- [ ] **Frontend Integration:** Develop a React or Next.js interface for contract management.
- [ ] **Advanced Risk Detection:** Identify liability, indemnity, termination, and penalty clauses more accurately.
- [ ] **Contract Summarization:** Generate structured summaries of lengthy agreements.
- [ ] **Improved Semantic Retrieval:** Experiment with different chunking strategies and retrieval configurations.
- [ ] **Better Citations:** Provide more precise references to contract sections and original PDF pages.
- [ ] **Advanced Comparison:** Support clause-level comparison across multiple contracts.
- [ ] **Expiration Notifications:** Add reminders for upcoming contract expiration dates.
- [ ] **OCR Support:** Process scanned PDF documents.
- [ ] **Evaluation Pipeline:** Measure retrieval relevance and answer quality.
- [ ] **Audit History:** Maintain records of contract uploads and analysis activities.
- [ ] **Production Deployment:** Deploy the backend and database with appropriate security and monitoring.

---

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Developing REST APIs using FastAPI.
- Processing PDF documents using Python.
- Implementing document chunking strategies.
- Generating text embeddings with Sentence Transformers.
- Understanding Retrieval-Augmented Generation (RAG).
- Implementing semantic search with PostgreSQL and pgvector.
- Integrating LLMs using LangChain and Groq.
- Working with asynchronous database operations using asyncpg.
- Designing relational database structures for document processing.
- Applying prompt engineering to contract analysis.
- Building contextual question-answering workflows.
- Understanding tenant-based data retrieval.

---

## ⚖️ Disclaimer

This project is intended for educational and development purposes.

AI-generated contract analysis and risk scores are preliminary assessments and may contain inaccuracies, incomplete interpretations, or missing contractual context.

The results should not be considered legal advice or a replacement for review by a qualified legal professional. Always have important contractual decisions reviewed by an appropriate legal expert.

---

\<p align="center">
&#x20; \<strong>AI • RAG • NLP • Semantic Search • Contract Intelligence\</strong>
\</p>

\<p align="center">
&#x20; \<em>Making Contract Analysis More Intelligent Through AI. ⚖️\</em>
\</p>

\<p align="center">
&#x20; ⭐ If you find this project interesting, consider giving the repository a star!
\</p>
