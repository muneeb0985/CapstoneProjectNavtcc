
# 📑 Contract Audit & Legal Risk Analysis Engine

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)
![RAG](https://img.shields.io/badge/AI-RAG-purple)
![FastEmbed](https://img.shields.io/badge/Embeddings-FastEmbed-orange)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Groq](https://img.shields.io/badge/LLM-Groq-black)
![Status](https://img.shields.io/badge/Project-Development-blue)

**An AI-Powered Contract Intelligence and Legal Risk Analysis Backend**

Upload procurement contracts, retrieve important clauses, identify potential risks, and ask natural-language questions using Retrieval-Augmented Generation (RAG).

</div>

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [End-to-End Workflow](#end-to-end-workflow)
- [RAG Pipeline](#rag-pipeline)
- [Technology Stack](#technology-stack)
- [Project Setup](#project-setup)
- [API Documentation](#api-documentation)
- [Database and Vector Storage](#database-and-vector-storage)
- [Security and Multi-Tenant Isolation](#security-and-multi-tenant-isolation)
- [Example Use Cases](#example-use-cases)
- [Future Improvements](#future-improvements)
- [Important Disclaimer](#important-disclaimer)

---

## Overview

The **Contract Audit & Legal Risk Analysis Engine** is an AI-powered backend designed to simplify the process of reviewing procurement contracts.

Traditional contract reviews can require significant time and effort because important information is often distributed across multiple pages and sections.

This system allows users to upload PDF contracts and interact with their contents through natural-language questions.

It uses a **Retrieval-Augmented Generation (RAG)** architecture to extract contract information, divide documents into smaller text chunks, generate vector embeddings, and retrieve relevant sections based on user queries.

The retrieved contract context is then passed to a Large Language Model (LLM) through the Groq API to generate context-based answers and potential risk observations.

### Main Objective

Transform lengthy procurement contracts into searchable and understandable information so users can quickly identify important contractual details, including:

- Termination conditions
- Liability limitations
- Payment obligations
- Contract duration
- Renewal conditions
- Confidentiality clauses
- Vendor responsibilities
- Indemnification provisions
- Potential contractual risks

Instead of manually searching through an entire document, users can ask questions and receive answers based on relevant contract content.

## Key Features

### 1. Contract Document Ingestion

Upload procurement contracts in PDF format through the backend API.

- Accept PDF documents.
- Extract text from uploaded contracts.
- Process documents page by page.
- Capture contract metadata such as title, vendor, contract value, and tenant ID.
- Prepare extracted content for semantic retrieval.

### 2. Intelligent Text Chunking

Long contract documents are divided into smaller, manageable text segments.

- Split extracted text into smaller chunks.
- Use overlapping chunks to preserve context between neighboring sections.
- Prepare document content for embedding generation.
- Improve retrieval of relevant contractual information.

### 3. Local Vector Embedding Generation

The system uses **FastEmbed** to generate dense vector representations of contract text.

- Generate embeddings locally.
- Convert document chunks into numerical vector representations.
- Generate query embeddings for semantic search.
- Support similarity-based document retrieval.

### 4. Semantic Search

Retrieve relevant contract sections based on the meaning of a user's question rather than relying only on exact keyword matching.

For example, a user can ask:

> What happens if the vendor fails to deliver the services?

The system can retrieve relevant contract sections discussing service obligations, breach conditions, penalties, or termination provisions, even when the wording differs from the question.

### 5. AI-Powered Contract Analysis

The system integrates with the Groq API to generate responses using retrieved contract information.

- Analyze retrieved contract sections.
- Answer natural-language questions.
- Identify potential contractual risks.
- Explain relevant obligations and conditions.
- Provide supporting contract references or citations when available in the retrieved context.

### 6. Multi-Tenant Data Isolation

The query endpoint accepts a tenant identifier to scope document retrieval.

- Associate contract records with tenant metadata.
- Include tenant information during semantic retrieval.
- Restrict query results to the requested tenant's contract data.

### 7. RESTful API Backend

Built using FastAPI to provide structured endpoints for document ingestion and semantic querying.

- PDF upload endpoint.
- Contract query endpoint.
- Pydantic request validation.
- Interactive Swagger API documentation.
- JSON-based communication with the frontend.

---

## System Architecture

The system follows a modular architecture that separates document ingestion, vector retrieval, database storage, and LLM-based analysis.

```text
                       NEXT.JS FRONTEND
                              |
                     HTTP / JSON / File
                              |
                              v
+--------------------------------------------------------------+
|                       FASTAPI BACKEND                        |
|                                                              |
|   +--------------------------+  +--------------------------+  |
|   |    INGESTION PIPELINE    |  |   SEMANTIC QUERY ENGINE  |  |
|   |                          |  |                          |  |
|   |  1. PDF Text Extraction  |  |  1. Prompt Embedding     |  |
|   |  2. Text Chunking        |  |  2. Vector Search        |  |
|   |  3. Embedding Generation |  |  3. Context Retrieval    |  |
|   |                          |  |  4. Context Construction |  |
|   +------------+-------------+  +------------+-------------+  |
|                |                             |                |
+----------------|-----------------------------|----------------+
                 |                             |
                 v                             v
       +--------------------+        +-------------------------+
       |   VECTOR DATABASE  |        |        GROQ API         |
       |                    |        |                         |
       | PostgreSQL         |        |   LLM Response          |
       | + pgvector         |        |   Generation             |
       |                    |        |                         |
       +--------------------+        +-------------------------+
```

### Architecture Components

| Component | Responsibility |
|---|---|
| Next.js Frontend | Provides the user interface for contract uploads and queries. |
| FastAPI Backend | Handles API requests and coordinates application operations. |
| Ingestion Pipeline | Extracts, chunks, and processes contract documents. |
| FastEmbed | Generates vector embeddings from document chunks and user queries. |
| Vector Database | Stores document information and vector representations. |
| Semantic Query Engine | Retrieves relevant contract sections using vector similarity. |
| Groq API | Generates natural-language responses using retrieved context. |

**Database configuration:** The primary vector storage design uses PostgreSQL with pgvector. SQL Server vector support is an alternative only when the corresponding database configuration and vector operations are implemented.

## End-to-End Workflow

The application has two major workflows: document ingestion and semantic contract querying.

### 1. Document Ingestion

Endpoint: `POST /contracts/upload`

```text
       PDF Contract Upload
               |
               v
       Receive Metadata
               |
               v
        Extract PDF Text
               |
               v
          Text Chunking
               |
               v
      Generate Embeddings
          (FastEmbed)
               |
               v
      Store Chunks and Vectors
               |
               v
        Contract Indexed
```

The ingestion pipeline performs the following operations:

1. **Document Upload:** Accepts a PDF document along with metadata such as title, vendor, contract value, and tenant ID.
2. **Text Extraction:** Extracts raw text page by page using PyPDF or pdfplumber.
3. **Text Chunking:** Divides long extracted text into smaller overlapping chunks.
4. **Embedding Generation:** Uses FastEmbed to convert each text chunk into a dense vector representation.
5. **Database Storage:** Stores contract metadata, document chunks, and their embeddings in the configured database.
6. **Document Indexing:** Makes the processed contract content available for semantic retrieval.

### 2. Semantic Contract Querying

Endpoint: `POST /contracts/query`

```text
         User Question
               |
               v
       Generate Query Embedding
               |
               v
        Vector Similarity Search
               |
               v
       Retrieve Relevant Chunks
               |
               v
        Construct LLM Context
               |
               v
           Groq API
               |
               v
       Generate AI Response
               |
               v
        Return Analysis to User
```

The querying pipeline performs the following operations:

1. **User Query:** Accepts a natural-language question and tenant ID.
2. **Query Embedding:** Converts the question into a vector using FastEmbed.
3. **Similarity Search:** Compares the query vector against stored contract chunk embeddings.
4. **Context Retrieval:** Retrieves the most relevant contract sections.
5. **Context Construction:** Prepares the retrieved content as context for the LLM.
6. **AI Analysis:** Sends the question and retrieved context to the Groq API.
7. **Response Generation:** Returns a context-based answer and potential risk observations.

---

## RAG Pipeline

The project uses **Retrieval-Augmented Generation (RAG)** to combine semantic document retrieval with LLM-based response generation.

Instead of sending an entire contract to the LLM, the system first retrieves relevant sections and uses those sections as context.

### How RAG Works in This Project

| Stage | Description |
|---|---|
| Document Loading | Extract text from uploaded PDF contracts. |
| Chunking | Divide lengthy contract text into smaller overlapping sections. |
| Embedding | Convert document chunks into numerical vectors using FastEmbed. |
| Vector Storage | Store embeddings and associated document information. |
| Query Processing | Convert the user's question into a vector embedding. |
| Retrieval | Find relevant document chunks using cosine similarity. |
| Context Building | Prepare the retrieved text for the LLM. |
| Generation | Use Groq to generate a response based on the retrieved context. |

### Example Query

**User Question:**

```text
What are the termination conditions and liability caps
mentioned in this contract?
```

**System Processing:**

1. Convert the question into a vector embedding.
2. Search the vector database for relevant contract sections.
3. Retrieve the matching termination and liability clauses.
4. Pass the retrieved sections to the Groq LLM.
5. Generate an answer based on the available contract context.

**Expected Response:**

The system should explain the termination conditions and liability limitations found in the retrieved contract sections, with supporting references where available.

*The actual response depends on the uploaded contract content and the retrieved context.*

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.10+ | Primary programming language |
| FastAPI | Backend API framework |
| Uvicorn | ASGI development server |
| FastEmbed | Local vector embedding generation |
| PostgreSQL | Relational database |
| pgvector | Vector storage and similarity search |
| Groq Cloud API | LLM-based response generation |
| PyPDF / pdfplumber | PDF text extraction |
| Pydantic v2 | Request validation and data schemas |
| Next.js | Frontend integration |

### Key Libraries and Tools

- **FastAPI:** Handles document uploads, query requests, and backend processing.
- **FastEmbed:** Generates embeddings locally using optimized ONNX-based models.
- **pgvector:** Enables vector storage and similarity search within PostgreSQL.
- **Groq:** Provides access to the LLM used for generating contract analysis responses.
- **PyPDF / pdfplumber:** Extracts text from uploaded PDF documents.
- **Pydantic:** Validates incoming request data and structures API responses.
- **Uvicorn:** Runs the FastAPI application.

---

## Project Setup

Follow these steps to run the backend locally.

### 1. Prerequisites

Make sure the following tools and services are available:

- Python 3.10 or later
- PostgreSQL database
- pgvector extension enabled
- Groq API account and API key
- Git
- A code editor such as VS Code

### 2. Clone the Repository

```bash
git clone https://github.com/your-username/contract-audit-backend.git
```

Navigate to the project directory:

```bash
cd contract-audit-backend
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project root directory.

```env
DATABASE_URL=postgresql://user:password@localhost:5432/contract_audit
GROQ_API_KEY=your_groq_api_key
PORT=8000
```

Replace the example database credentials and API key with your actual configuration.

**Important:** Never commit your `.env` file or expose your Groq API key in a public repository.

### 6. Run the Development Server

```bash
uvicorn main:app --reload --port 8000
```

The backend will be available at:

```text
http://localhost:8000
```

### 7. Access API Documentation

FastAPI automatically provides interactive API documentation.

**Swagger UI:**

```text
http://localhost:8000/docs
```

**ReDoc:**

```text
http://localhost:8000/redoc
```

---

## API Documentation

The backend currently provides two main endpoints for contract ingestion and semantic querying.

### 1. Upload Contract

`POST /contracts/upload`

Uploads a PDF contract, extracts its content, generates embeddings, and stores the processed information.

**Content-Type:**

```text
multipart/form-data
```

**Request Parameters:**

| Parameter | Type | Description |
|---|---|---|
| file | PDF File | Contract document to upload. |
| title | String | Contract title. |
| vendor | String | Vendor or supplier name. |
| value | Float | Contract value. |
| tenant_id | UUID / String | Identifier used for tenant-level data isolation. |

**Example Request:**

```text
POST /contracts/upload
```

Provide the PDF file and required metadata through the multipart form.

**Processing:**

- Extract PDF text.
- Generate overlapping text chunks.
- Create vector embeddings.
- Store contract metadata and embeddings.

### 2. Query Contract

`POST /contracts/query`

Executes semantic retrieval and generates an AI-powered response using the retrieved contract information.

**Content-Type:**

```text
application/json
```

**Request Body:**

```json
{
  "prompt": "What are the termination conditions and liability caps?",
  "tenant_id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d"
}
```

**Request Parameters:**

| Parameter | Type | Description |
|---|---|---|
| prompt | String | Natural-language question about the contract. |
| tenant_id | UUID / String | Tenant identifier used to scope document retrieval. |

**Processing:**

- Generate a query embedding.
- Retrieve semantically relevant contract chunks.
- Construct the context for the LLM.
- Generate an answer through Groq.
- Return the generated analysis.

*The exact response schema depends on the backend implementation.*

---

## Database and Vector Storage

The system uses a relational database with vector storage capabilities to manage contract information and support semantic retrieval.

### PostgreSQL with pgvector

PostgreSQL combined with pgvector provides:

- Storage for contract metadata.
- Storage for extracted document chunks.
- Storage for numerical vector embeddings.
- Similarity-based vector retrieval.
- Tenant-based filtering during document queries.

### Vector Similarity Search

The system uses cosine similarity to compare the user's query embedding with stored contract embeddings.

The cosine similarity formula is:

\[
\text{Similarity}(A,B)=
\frac{A \cdot B}{\|A\|\|B\|}
\]

A higher similarity score generally indicates that two vectors point in a more similar direction.

This allows the system to retrieve contract sections that are semantically related to the user's question.

---

## Security and Multi-Tenant Isolation

Since procurement contracts may contain confidential business information, data isolation and secure API configuration are important considerations.

The system incorporates tenant identifiers into its ingestion and query workflows.

Key considerations include:

- Associate uploaded contracts with their respective tenant IDs.
- Filter retrieved contract chunks by tenant ID.
- Prevent one tenant from retrieving another tenant's documents.
- Keep API credentials in environment variables.
- Validate uploaded document types and request data.
- Avoid exposing sensitive contract content in application logs.

**Important:** Passing a tenant ID in a request is not, by itself, authentication or authorization. Production deployments should verify tenant identity using authenticated user credentials and enforce access control at the database and application levels.

---

## Example Use Cases

The engine can help users search and understand different types of contractual information.

| Use Case | Example Question |
|---|---|
| Termination Review | What conditions allow either party to terminate the agreement? |
| Liability Analysis | What is the maximum liability of the vendor? |
| Payment Review | What are the payment terms and deadlines? |
| Contract Duration | When does the agreement expire? |
| Renewal Conditions | Does the agreement include automatic renewal? |
| Confidentiality Review | What confidentiality obligations are included? |
| Vendor Obligations | What responsibilities must the vendor fulfill? |
| Risk Identification | Which clauses may create potential risks for the organization? |

---

## Future Improvements

The project can be extended with additional capabilities to make contract analysis more comprehensive.

- **Contract Clause Classification:** Automatically categorize clauses such as termination, confidentiality, liability, payment, and indemnification.
- **Risk Severity Assessment:** Classify potential risks into Low, Medium, and High categories using clearly defined criteria.
- **Clause-Level Citations:** Provide page numbers and exact supporting contract excerpts with generated answers.
- **Contract Comparison:** Compare multiple contracts and identify differences in important clauses.
- **Automated Contract Summaries:** Generate structured summaries containing important obligations, dates, and conditions.
- **OCR Support:** Process scanned PDF documents using an OCR pipeline.
- **Advanced Retrieval:** Experiment with hybrid search combining keyword-based retrieval and vector similarity.
- **Improved Tenant Authorization:** Add authenticated tenant access and stronger document-level permissions.
- **Audit History:** Maintain a record of user queries, retrieved evidence, and generated analysis.
- **Frontend Integration:** Build a complete Next.js interface for document management, contract search, and risk analysis.
- **Document Export:** Allow users to export contract summaries and risk reports.

## Important Disclaimer

This project is designed to assist with contract information retrieval and preliminary risk analysis.

AI-generated responses may be incomplete or inaccurate and should not be treated as professional legal advice. Contract interpretations, legal obligations, and risk assessments should be reviewed by a qualified legal professional before making business or legal decisions.

---

<div align="center">

**Built with Python, FastAPI, Vector Search, and RAG**

*Making complex procurement contracts easier to search, understand, and review.*

</div>
