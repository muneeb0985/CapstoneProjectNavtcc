# ⚖️ AI-Powered Contract Audit & Legal Risk Analysis System

### Intelligent Contract Analysis | Semantic Search | Retrieval-Augmented Generation (RAG)

An AI-powered contract analysis system designed to help users review, understand, and compare legal contracts using **Natural Language Processing (NLP)**, **Semantic Search**, and **Large Language Models (LLMs)**.

The application allows users to upload PDF contracts, extract their content, identify potential risks, ask natural-language questions, and compare contracts through AI-generated analysis.

It combines **FastAPI**, **PostgreSQL**, **pgvector**, **Sentence Transformers**, and **Groq LLM** to provide an intelligent contract analysis workflow.

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" alt="Python"/>
&#x20; \<img src="[https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge\&logo=fastapi\&logoColor=white)" alt="FastAPI"/>
&#x20; \<img src="[https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge\&logo=postgresql\&logoColor=white)" alt="PostgreSQL"/>
&#x20; \<img src="[https://img.shields.io/badge/pgvector-Vector%20Search-336791?style=for-the-badge](https://img.shields.io/badge/pgvector-Vector%20Search-336791?style=for-the-badge)" alt="pgvector"/>
&#x20; \<img src="[https://img.shields.io/badge/LangChain-Groq-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white](https://img.shields.io/badge/LangChain-Groq-1C3C3C?style=for-the-badge\&logo=langchain\&logoColor=white)" alt="LangChain"/>
&#x20; \<img src="[https://img.shields.io/badge/AI-RAG%20Pipeline-7952B3?style=for-the-badge](https://img.shields.io/badge/AI-RAG%20Pipeline-7952B3?style=for-the-badge)" alt="RAG"/>
\</p>

\<p align="center">
&#x20; \<strong>Contract Intelligence • Legal Risk Analysis • Semantic Retrieval • AI-Powered Comparison\</strong>
\</p>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Project Objectives](#-project-objectives)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [System Architecture](#-system-architecture)
- [AI and RAG Workflow](#-ai-and-rag-workflow)
- [Database Design](#-database-design)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [API Documentation](#-api-documentation)
- [API Endpoints](#-api-endpoints)
- [Risk Analysis](#-risk-analysis)
- [Security Considerations](#-security-considerations)
- [Future Improvements](#-future-improvements)
- [Learning Outcomes](#-learning-outcomes)
- [License](#-license)

---

## 📖 Overview

Contract analysis is an important part of business operations, procurement, and legal management. Reviewing lengthy contracts manually can be time-consuming, particularly when organizations need to identify risky clauses, understand contractual obligations, or compare agreements from different vendors.

The **AI-Powered Contract Audit & Legal Risk Analysis System** addresses this problem by combining document processing, semantic retrieval, and generative AI.

Users can upload PDF contracts containing contractual terms and conditions. The application extracts the document text, divides it into smaller chunks, generates vector embeddings, and stores the extracted information in PostgreSQL.

When a user asks a question, the system searches the stored contract chunks using semantic similarity and provides relevant context to the Groq LLM for generating an answer.

The system also provides contract comparison and risk assessment capabilities.

### Project Highlights

| Component                 | Implementation              |
| ------------------------- | --------------------------- |
| Backend Framework         | FastAPI                     |
| Programming Language      | Python                      |
| Database                  | PostgreSQL                  |
| Vector Database Extension | pgvector                    |
| Document Processing       | pypdf                       |
| Embedding Model           | all-MiniLM-L6-v2            |
| Embedding Dimensions      | 384                         |
| LLM Integration           | Groq                        |
| LLM Integration Library   | LangChain Groq              |
| Semantic Search           | Vector Similarity           |
| Document Format           | PDF                         |
| Retrieval Strategy        | Top-3 Relevant Chunks       |
| Tenant Support            | Tenant-based data retrieval |

---

## 🎯 Problem Statement

Organizations frequently deal with lengthy legal and business contracts containing financial obligations, liability clauses, termination conditions, penalties, and other important terms.

Manually reviewing these documents creates several challenges:

- Identifying potentially risky contractual clauses.
- Finding specific information in lengthy documents.
- Understanding complicated contract language.
- Comparing terms across multiple agreements.
- Tracking contract expiration information.
- Spending excessive time on repetitive document reviews.

### Proposed Solution

This project provides an AI-assisted contract analysis platform that:

1. Extracts text from uploaded PDF contracts.
2. Processes documents into smaller text chunks.
3. Generates vector embeddings for semantic retrieval.
4. Identifies relevant contract sections based on user questions.
5. Uses an LLM to generate contextual answers.
6. Produces preliminary contract safety scores and explanations.
7. Compares contractual information and highlights differences.

---

## 🚀 Key Features

### 1. PDF Contract Upload and Processing

Users can upload PDF contracts and provide important contract information, including:

- Contract title
- Vendor name
- Contract value
- PDF document

The system extracts text from each PDF page using `pypdf` and stores the extracted content in PostgreSQL.

### 2. Document Chunking

Long contract documents are divided into smaller text sections to make semantic retrieval more manageable.

The main API uses:

| Parameter         |                                     Value |
| ----------------- | ----------------------------------------: |
| Chunk Size        |                          1,000 characters |
| Chunk Overlap     |                            200 characters |
| Chunk Information | Contract ID, tenant ID, page number, text |

Each chunk is processed independently to generate its own embedding.

### 3. Semantic Search

The system uses Sentence Transformers to convert contract text and user questions into numerical vector representations.

It then uses PostgreSQL with pgvector to find the most relevant contract sections.

**Key capabilities:**

- Natural-language queries.
- Meaning-based document retrieval.
- Vector similarity comparison.
- Retrieval of the three most relevant chunks.
- Page-level citation information.

### 4. AI-Powered Contract Question Answering

Users can ask questions about uploaded contracts using natural language.

For example:

- What are the termination conditions?
- What are the financial obligations?
- Are there any liability-related risks?
- What is the expiration date?
- What penalties are mentioned in this agreement?

The application retrieves relevant contract sections and sends them to the Groq LLM to generate a contextual response.

### 5. Contract Safety Scoring

The application provides a preliminary safety score between 0 and 100.

The score is accompanied by a short explanation describing the identified findings.

The current implementation includes:

- AI-generated safety scoring when the Groq LLM is available.
- A default score when AI analysis is unavailable.
- Basic keyword-based risk detection when previously unscored contracts are retrieved.

### 6. Contract Comparison

The system allows users to select contract IDs and compare two contracts.

The comparison prompt instructs the LLM to examine:

- Executive Summary
- Key Financial Differences
- Risk and Liability Variance
- Bottom-line Recommendation

The generated response highlights differences between the selected contract documents.

### 7. Tenant-Based Data Retrieval

The application includes tenant identifiers to separate contract retrieval and semantic search results.

The main contract listing, upload, and query operations use tenant information to identify the active tenant.

---

## 🛠️ Technology Stack

### Backend and AI Technologies

| Technology            | Purpose                              |
| --------------------- | ------------------------------------ |
| Python                | Main programming language            |
| FastAPI               | REST API development                 |
| PostgreSQL            | Relational database                  |
| asyncpg               | Asynchronous PostgreSQL connectivity |
| pgvector              | Vector storage and similarity search |
| Sentence Transformers | Text embedding generation            |
| all-MiniLM-L6-v2      | Pretrained sentence embedding model  |
| Groq                  | LLM inference                        |
| LangChain Groq        | Groq model integration               |
| pypdf                 | PDF text extraction                  |
| Pydantic              | Request data validation              |
| python-dotenv         | Environment variable management      |

### Core Concepts

- Natural Language Processing (NLP)
- Retrieval-Augmented Generation (RAG)
- Semantic Search
- Text Embeddings
- Vector Similarity
- Document Chunking
- Large Language Models (LLMs)
- Prompt Engineering
- Asynchronous API Development
- Multi-Tenant Data Retrieval

---

## 🏗️ System Architecture

The application follows a document-processing and retrieval-based architecture.

### High-Level Architecture

```text
              USER / CLIENT
                    |
                    v
              FASTAPI BACKEND
                    |
          +---------+---------+
          |         |         |
          v         v         v
       UPLOAD     QUERY    COMPARISON
       CONTRACT   CONTRACT  CONTRACTS
          |         |         |
          v         v         v
       PDF TEXT  QUERY     CONTRACT
       EXTRACTION EMBEDDING RETRIEVAL
          |         |         |
          v         v         v
       TEXT      VECTOR    CONTRACT
       CHUNKING  SEARCH    CONTENT
          |         |         |
          v         v         v
       SENTENCE TRANSFORMERS  |
          |         |         |
          v         v         v
       VECTOR EMBEDDINGS      |
          |         |         |
          +---------+---------+
                    |
                    v
             POSTGRESQL
               + pgvector
                    |
                    v
              RELEVANT DATA
                    |
                    v
                GROQ LLM
                    |
                    v
             AI-GENERATED
                RESPONSE
```

### Architecture Components

| Component            | Responsibility                               |
| -------------------- | -------------------------------------------- |
| FastAPI              | Handles API requests and application logic   |
| PDF Processor        | Extracts text from uploaded PDF documents    |
| Text Chunker         | Divides extracted text into smaller sections |
| Sentence Transformer | Generates 384-dimensional embeddings         |
| PostgreSQL           | Stores contracts and document chunks         |
| pgvector             | Supports vector similarity searches          |
| Groq LLM             | Generates contract analysis and answers      |
| asyncpg              | Manages asynchronous database operations     |

---

## 🧠 AI and RAG Workflow

The application uses a retrieval-based workflow to answer questions about uploaded contracts.

### 1. Document Ingestion

When a PDF contract is uploaded:

1. The PDF file is received through the FastAPI upload endpoint.
2. `pypdf` extracts text from individual pages.
3. Extracted text is combined into the complete contract content.
4. The document is divided into smaller chunks.
5. Sentence Transformers generates embeddings.
6. Contract information, chunks, and vectors are stored in PostgreSQL.

### 2. Embedding Generation

The project uses the pretrained model:

`all-MiniLM-L6-v2`

This model converts text into a 384-dimensional numerical vector.

Example:

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")

embedding = model.encode(
    "What are the contract termination conditions?"
)

print(embedding.shape)
```

The resulting embedding represents the semantic information of the input text.

### 3. Semantic Retrieval

When a user submits a question:

1. The question is converted into an embedding.
2. PostgreSQL compares the question vector with stored chunk embeddings.
3. The closest matching chunks are retrieved.
4. The three most relevant chunks are selected.
5. Retrieved content is prepared as context for the LLM.

The application uses the pgvector cosine distance operator:

```sql
SELECT
    chunk_text,
    page_number,
    (embedding <=> $1::vector) AS distance
FROM contract_chunks
WHERE tenant_id = $2
ORDER BY distance ASC
LIMIT 3;
```

The `<=>` operator calculates cosine distance between vectors.

### 4. Context-Based Answer Generation

The retrieved contract sections are combined and provided to the Groq LLM.

The prompt includes:

- The user's question.
- Retrieved contract content.
- Page information.
- Current reference date.
- Instructions to identify legal, financial, and operational risks.

The LLM then generates a contextual response based on the retrieved information.

### RAG Workflow Diagram

```text
       UPLOADED PDF
             |
             v
       TEXT EXTRACTION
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
          GROQ LLM
             |
             v
      CONTEXTUAL ANSWER
             |
             v
          CITATIONS
```

---

## 🗄️ Database Design

The application uses PostgreSQL with the pgvector extension to store contract information and vector embeddings.

Two main tables are created automatically during application startup.

### 1. Contracts Table

Stores the main information associated with each contract.

| Column            | Description                        |
| ----------------- | ---------------------------------- |
| `id`              | Unique contract identifier         |
| `tenant_id`       | Tenant identifier                  |
| `title`           | Contract title                     |
| `vendor`          | Vendor name                        |
| `value`           | Contract value                     |
| `content`         | Complete extracted contract text   |
| `safety_score`    | Contract safety score              |
| `rationale`       | Explanation of the score           |
| `expiration_date` | Contract expiration date           |
| `embedding`       | 384-dimensional document embedding |
| `created_at`      | Contract creation timestamp        |

### 2. Contract Chunks Table

Stores individual document sections and their embeddings.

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
                 | 
                 | Many
                 v
          CONTRACT_CHUNKS
```

A single contract can contain multiple document chunks.

The relationship uses `contract_id` as a foreign key with `ON DELETE CASCADE`.

---

## 📂 Project Structure

Based on the provided implementation, the project contains the following main modules:

```text
contract-audit-system/
│
├── main.py
│
├── pdf_processor.py
│
├── reset_db.py
│
├── requirements.txt
│
├── .env
│
└── README.md
```

### File Responsibilities

| File               | Description                                                                                                             |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| `main.py`          | FastAPI application, database initialization, PDF upload, contract analysis, semantic search, and comparison endpoints. |
| `pdf_processor.py` | Separate PDF extraction, text chunking, and embedding utility functions.                                                |
| `reset_db.py`      | Development utility for dropping the contracts table and its dependent data.                                            |
| `requirements.txt` | Python package dependencies.                                                                                            |
| `.env`             | Stores database connection and Groq API configuration.                                                                  |
| `README.md`        | Project documentation.                                                                                                  |

*Adjust the filenames if your actual repository uses different names.*

---

## ⚙️ Getting Started

Follow these steps to configure and run the backend locally.

### Prerequisites

Make sure you have installed:

- Python 3.10 or later.
- PostgreSQL.
- PostgreSQL pgvector extension.
- pip package manager.
- Groq API key.
- Git.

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

Install the required libraries:

```bash
pip install fastapi uvicorn asyncpg pypdf sentence-transformers langchain-groq python-dotenv python-multipart
```

You can also maintain these dependencies in `requirements.txt`:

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

### 5. Configure PostgreSQL

Create a PostgreSQL database named:

```sql
CREATE DATABASE Contract;
```

Make sure the pgvector extension is installed on your PostgreSQL server.

Then enable it inside the `Contract` database:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

The application also attempts to enable this extension during startup.

### 6. Configure Environment Variables

Create a `.env` file in the project root:

```env
DATABASE_URL=postgresql://postgres:your_password@localhost:5432/Contract

GROQ_API_KEY=your_groq_api_key
```

Replace the example database password and API key with your own credentials.

**Important:** Never upload your `.env` file or expose your Groq API key in a public repository.

### 7. Run the FastAPI Server

```bash
uvicorn main:app --reload
```

The backend will be available at:

```text
http://127.0.0.1:8000
```

---

## 🔌 API Documentation

FastAPI automatically generates interactive API documentation.

Once the application is running, visit:

| Documentation | URL                           |
| ------------- | ----------------------------- |
| Swagger UI    | `http://127.0.0.1:8000/docs`  |
| ReDoc         | `http://127.0.0.1:8000/redoc` |

These interfaces allow developers to inspect endpoints, provide request parameters, upload documents, and test API responses.

---

## 📡 API Endpoints

The application provides endpoints for contract retrieval, document uploading, semantic querying, and contract comparison.

| Method | Endpoint            | Description                                                  |
| ------ | ------------------- | ------------------------------------------------------------ |
| GET    | `/contracts`        | Retrieves contracts for a tenant.                            |
| GET    | `/api/contracts`    | Alternative contract retrieval route.                        |
| POST   | `/contracts/upload` | Uploads and processes a PDF contract.                        |
| POST   | `/api/upload`       | Alternative PDF upload route.                                |
| POST   | `/query`            | Performs semantic contract search and AI question answering. |
| POST   | `/api/query`        | Alternative contract query route.                            |
| POST   | `/compare`          | Compares two selected contracts.                             |
| POST   | `/api/compare`      | Alternative contract comparison route.                       |

### 1. Retrieve Contracts

**Request**

```http
GET /contracts?tenant=tenant-1
```

Returns contract information, including:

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

**Header**

```http
X-Tenant-ID: tenant-1
```

**Body**

Upload a PDF document using the `file` form-data field.

The endpoint extracts document content, generates embeddings, performs preliminary analysis, and stores the contract.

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

**Response Structure**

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

The example illustrates the response structure; actual answers and citation values depend on the uploaded documents and retrieval results.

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

The endpoint retrieves the selected contracts and generates an AI-based comparison when the Groq LLM is available.

---

## 📊 Risk Analysis

The application includes a preliminary contract risk assessment mechanism.

### Safety Score

The safety score is represented on a scale from 0 to 100.

The application calculates the risk score using:

```python
risk_score = 100 - safety_score
```

### Risk Categories

The current contract listing logic classifies contracts as follows:

| Safety Score | Risk Category |
| ------------ | ------------- |
| 70 or above  | Low           |
| Below 70     | High          |

### Risk Detection

When Groq analysis is available, the upload endpoint requests a safety score and rationale from the LLM.

If no score has been stored, the contract retrieval endpoint also performs basic keyword checks for phrases such as:

- Unlimited liability.
- Severe penalty.
- Indemnify without limit.
- Forfeiture.

These keyword checks are a simple fallback mechanism, not a complete legal risk detection system.

**Important:** The generated scores and explanations are preliminary AI-assisted assessments. They should not be treated as verified legal advice or a substitute for professional legal review.

---

## 🔐 Security Considerations

The current implementation includes tenant identifiers for data retrieval, but additional security controls are needed before production deployment.

Recommended improvements include:

- Implement user authentication and authorization.
- Enforce tenant ownership checks across every endpoint.
- Apply tenant filtering to contract comparison.
- Replace development database credentials with secure credentials.
- Restrict CORS origins to trusted frontend domains.
- Validate uploaded PDF files and enforce upload size limits.
- Avoid exposing sensitive contract information in application logs.
- Protect API endpoints with appropriate access controls.
- Validate and sanitize LLM-generated output before using it.
- Avoid relying exclusively on AI-generated legal assessments.

---

## 🔮 Future Improvements

The project can be extended with additional features to improve its reliability, usability, and analytical capabilities.

- [ ] **User Authentication:** Add secure login and role-based access control.
- [ ] **Frontend Integration:** Build a React or Next.js interface for contract management.
- [ ] **Advanced Risk Detection:** Identify specific liability, termination, indemnity, and penalty clauses.
- [ ] **Improved Citation System:** Provide more precise references to original contract sections.
- [ ] **Contract Summarization:** Generate structured summaries of lengthy legal documents.
- [ ] **Advanced Contract Comparison:** Compare more than two contracts and identify clause-level differences.
- [ ] **Expiration Notifications:** Implement reminders for upcoming contract expiration dates.
- [ ] **Audit History:** Maintain records of contract uploads, queries, and analysis results.
- [ ] **Authentication and Tenant Isolation:** Strengthen multi-tenant security.
- [ ] **Automated Evaluation:** Evaluate retrieval quality and LLM answer accuracy.
- [ ] **Document Support:** Extend document processing beyond PDF.
- [ ] **Deployment:** Deploy the backend and database using production-ready infrastructure.

---

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Developing asynchronous REST APIs using FastAPI.
- Processing PDF documents with Python.
- Implementing document chunking strategies.
- Generating text embeddings using Sentence Transformers.
- Understanding Retrieval-Augmented Generation (RAG).
- Implementing semantic search with PostgreSQL and pgvector.
- Integrating Large Language Models using LangChain and Groq.
- Designing database relationships for document storage.
- Working with asynchronous PostgreSQL connections using asyncpg.
- Building AI-assisted document analysis workflows.
- Using prompt engineering for structured AI responses.
- Understanding tenant-based data retrieval.

---

## 📄 License

This project is intended for educational and development purposes.

---

\<p align="center">
&#x20; \<strong>AI-Powered Contract Intelligence | NLP | RAG | Legal Risk Analysis\</strong>
\</p>

\<p align="center">   \<em>Making Contract Review More Intelligent Through AI. ⚖️\</em> \</p>

\<p align="center">   ⭐ If you find this project interesting, consider giving the repository a star! \</p>
