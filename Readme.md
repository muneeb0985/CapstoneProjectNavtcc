# Contract Audit & Legal Risk Analysis Engine

An AI-powered contract intelligence backend that helps users search
procurement contracts, retrieve relevant clauses, ask natural-language
questions, and identify potential contractual risks using
Retrieval-Augmented Generation (RAG).

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![RAG](https://img.shields.io/badge/AI-RAG-8A2BE2?style=for-the-badge)
![FastEmbed](https://img.shields.io/badge/Embeddings-FastEmbed-FF8C00?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Groq](https://img.shields.io/badge/LLM-Groq-000000?style=for-the-badge)
![Status](https://img.shields.io/badge/Project-In%20Development-blue?style=for-the-badge)

------------------------------------------------------------------------

## Table of Contents

-   [Overview](#overview)
-   [Key Features](#key-features)
-   [System Architecture](#system-architecture)
-   [End-to-End Workflow](#end-to-end-workflow)
-   [RAG Pipeline](#rag-pipeline)
-   [Technology Stack](#technology-stack)
-   [Project Setup](#project-setup)
-   [API Documentation](#api-documentation)
-   [Database and Vector Storage](#database-and-vector-storage)
-   [Security and Multi-Tenant
    Isolation](#security-and-multi-tenant-isolation)
-   [Example Use Cases](#example-use-cases)
-   [Future Improvements](#future-improvements)
-   [Important Disclaimer](#important-disclaimer)

------------------------------------------------------------------------

## Overview

The **Contract Audit & Legal Risk Analysis Engine** is an AI-powered
backend designed to make procurement contracts easier to review and
understand.

Important information in a contract is often spread across many pages
and sections. Manually locating specific obligations, conditions, and
risk-related clauses can take time. This system allows users to upload
PDF contracts and ask questions about their contents in natural
language.

It uses a **Retrieval-Augmented Generation (RAG)** architecture:

1.  Extract text from an uploaded PDF.
2.  Divide the extracted text into smaller, overlapping chunks.
3.  Generate vector embeddings for the chunks.
4.  Store the chunks, metadata, and embeddings in the configured
    database.
5.  Convert a user's question into an embedding.
6.  Retrieve relevant contract sections through semantic search.
7.  Send the retrieved context to an LLM through the Groq API.
8.  Return a context-based answer and potential risk observations.

### Main Objective

Make lengthy procurement contracts searchable so users can locate and
understand information such as:

-   Termination conditions
-   Liability limitations
-   Payment obligations
-   Contract duration
-   Renewal conditions
-   Confidentiality clauses
-   Vendor responsibilities
-   Indemnification provisions
-   Potential contractual risks

The system is intended to support contract review by finding relevant
information. It does not replace review by a qualified legal
professional.

## Key Features

### 1. Contract Document Ingestion

Upload procurement contracts in PDF format through the backend API.

-   Accept PDF documents.
-   Extract text from uploaded contracts.
-   Process document content page by page.
-   Capture metadata such as contract title, vendor, contract value, and
    tenant ID.
-   Prepare extracted content for semantic retrieval.

### 2. Intelligent Text Chunking

Long contract documents are divided into smaller text segments.

-   Split extracted text into manageable chunks.
-   Use overlapping chunks to help preserve context between neighboring
    sections.
-   Prepare document content for embedding generation.
-   Improve retrieval of relevant contractual information.

### 3. Local Vector Embedding Generation

The system uses **FastEmbed** to generate dense vector representations
of contract text.

-   Generate embeddings locally.
-   Convert document chunks into numerical vector representations.
-   Generate embeddings for user queries.
-   Support similarity-based document retrieval.

### 4. Semantic Search

Retrieve relevant contract sections based on the meaning of a question,
rather than relying only on exact keyword matches.

For example, a user might ask:

> What happens if the vendor fails to deliver the services?

The search process can retrieve relevant sections about service
obligations, breach conditions, penalties, or termination provisions,
even if the contract uses different wording.

### 5. AI-Powered Contract Analysis

The system uses the Groq API to generate responses from retrieved
contract information.

-   Analyze retrieved contract sections.
-   Answer natural-language questions.
-   Identify potential contractual risks.
-   Explain relevant obligations and conditions.
-   Include supporting contract references or citations when they are
    available in the retrieved context.

### 6. Multi-Tenant Data Isolation

The query endpoint accepts a tenant identifier to scope document
retrieval.

-   Associate contract records with tenant metadata.
-   Include tenant information during semantic retrieval.
-   Scope query results to the requested tenant's contract data.

### 7. RESTful API Backend

FastAPI provides endpoints for document ingestion and semantic querying.

-   PDF upload endpoint.
-   Contract query endpoint.
-   Pydantic request validation.
-   Interactive Swagger API documentation.
-   JSON-based communication with a frontend.

------------------------------------------------------------------------

## System Architecture

The system uses a modular architecture that separates document
ingestion, vector retrieval, database storage, and LLM-based analysis.

``` text
                         NEXT.JS FRONTEND
                                |
                         HTTP / JSON / File
                                |
                                v
+--------------------------------------------------------------+
|                       FASTAPI BACKEND                        |
|                                                              |
|  +---------------------------+  +--------------------------+ |
|  | INGESTION PIPELINE        |  | SEMANTIC QUERY ENGINE    | |
|  |                           |  |                          | |
|  | 1. PDF Text Extraction    |  | 1. Query Embedding       | |
|  | 2. Text Chunking          |  | 2. Vector Search         | |
|  | 3. Embedding Generation   |  | 3. Context Retrieval     | |
|  |                           |  | 4. Context Construction | |
|  +-------------+-------------+  +------------+-------------+ |
|                |                             |               |
+----------------|-----------------------------|---------------+
                 |                             |
                 v                             v
      +----------------------+       +------------------------+
      | VECTOR STORAGE       |       | GROQ API               |
      |                      |       |                        |
      | PostgreSQL           |       | LLM Response           |
      | + pgvector           |       | Generation             |
      +----------------------+       +------------------------+
```

### Architecture Components

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  Next.js Frontend                    Provides the interface for contract
                                      uploads and queries.

  FastAPI Backend                     Handles API requests and
                                      coordinates application operations.

  Ingestion Pipeline                  Extracts, chunks, and processes
                                      contract documents.

  FastEmbed                           Generates vector embeddings from
                                      document chunks and user queries.

  PostgreSQL with pgvector            Stores contract information,
                                      document chunks, and vector
                                      embeddings.

  Semantic Query Engine               Retrieves relevant contract
                                      sections using vector similarity.

  Groq API                            Generates natural-language
                                      responses using retrieved context.
  -----------------------------------------------------------------------

**Database note:** The primary vector-storage design described in this
project uses PostgreSQL with pgvector. SQL Server is mentioned only as a
possible alternative if its database configuration and vector operations
are separately implemented.

------------------------------------------------------------------------

## End-to-End Workflow

The application has two main workflows: document ingestion and semantic
contract querying.

### 1. Document Ingestion

**Endpoint:** `POST /contracts/upload`

``` text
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

The ingestion pipeline performs these operations:

1.  **Document Upload:** Accepts a PDF document with metadata such as
    title, vendor, contract value, and tenant ID.
2.  **Text Extraction:** Extracts raw text page by page using PyPDF or
    pdfplumber.
3.  **Text Chunking:** Divides the extracted text into smaller,
    overlapping chunks.
4.  **Embedding Generation:** Uses FastEmbed to convert each chunk into
    a dense vector representation.
5.  **Database Storage:** Stores contract metadata, document chunks, and
    embeddings in the configured database.
6.  **Document Indexing:** Makes the processed contract content
    available for semantic retrieval.

### 2. Semantic Contract Querying

**Endpoint:** `POST /contracts/query`

``` text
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

The querying pipeline performs these operations:

1.  **User Query:** Accepts a natural-language question and tenant ID.
2.  **Query Embedding:** Converts the question into a vector using
    FastEmbed.
3.  **Similarity Search:** Compares the query vector with stored
    contract chunk embeddings.
4.  **Context Retrieval:** Retrieves the most relevant contract
    sections.
5.  **Context Construction:** Prepares the retrieved content as context
    for the LLM.
6.  **AI Analysis:** Sends the question and retrieved context to the
    Groq API.
7.  **Response Generation:** Returns a context-based answer and
    potential risk observations.

------------------------------------------------------------------------

## RAG Pipeline

The project uses **Retrieval-Augmented Generation (RAG)** to combine
semantic document retrieval with LLM-based response generation.

Instead of sending an entire contract to the LLM, the system first
retrieves relevant sections and uses those sections as context.

### RAG Stages

  -----------------------------------------------------------------------
  Stage                               Description
  ----------------------------------- -----------------------------------
  Document Loading                    Extract text from uploaded PDF
                                      contracts.

  Chunking                            Divide lengthy contract text into
                                      smaller overlapping sections.

  Embedding                           Convert document chunks into
                                      numerical vectors using FastEmbed.

  Vector Storage                      Store embeddings and associated
                                      document information.

  Query Processing                    Convert the user's question into a
                                      vector embedding.

  Retrieval                           Find relevant document chunks using
                                      cosine similarity.

  Context Building                    Prepare retrieved text for the LLM.

  Generation                          Use Groq to generate a response
                                      based on the retrieved context.
  -----------------------------------------------------------------------

### Example Query

**User question:**

``` text
What are the termination conditions and liability caps
mentioned in this contract?
```

**System processing:**

1.  Convert the question into a vector embedding.
2.  Search the vector database for relevant contract sections.
3.  Retrieve matching termination and liability clauses.
4.  Pass the retrieved sections to the Groq LLM.
5.  Generate an answer based on the available contract context.

**Expected result:** The system should explain the termination
conditions and liability limitations found in the retrieved sections,
with supporting references where available.

*The actual response depends on the uploaded contract and the context
retrieved by the system.*

------------------------------------------------------------------------

## Technology Stack

  Technology           Purpose
  -------------------- --------------------------------------
  Python 3.10+         Primary programming language
  FastAPI              Backend API framework
  Uvicorn              ASGI development server
  FastEmbed            Local vector embedding generation
  PostgreSQL           Relational database
  pgvector             Vector storage and similarity search
  Groq Cloud API       LLM-based response generation
  PyPDF / pdfplumber   PDF text extraction
  Pydantic v2          Request validation and data schemas
  Next.js              Frontend integration

### Key Libraries and Tools

-   **FastAPI:** Handles document uploads, query requests, and backend
    processing.
-   **FastEmbed:** Generates embeddings locally using optimized
    ONNX-based models.
-   **pgvector:** Enables vector storage and similarity search within
    PostgreSQL.
-   **Groq:** Provides access to the LLM used for generating
    contract-analysis responses.
-   **PyPDF / pdfplumber:** Extracts text from uploaded PDF documents.
-   **Pydantic:** Validates incoming request data and structures API
    requests.
-   **Uvicorn:** Runs the FastAPI application.

------------------------------------------------------------------------

## Project Setup

Follow these steps to run the backend locally.

### 1. Prerequisites

Make sure the following tools and services are available:

-   Python 3.10 or later
-   PostgreSQL
-   pgvector extension enabled
-   Groq API account and API key
-   Git
-   A code editor such as Visual Studio Code

### 2. Clone the Repository

Replace the placeholder repository URL with the actual repository URL.

``` bash
git clone https://github.com/your-username/contract-audit-backend.git
cd contract-audit-backend
```

### 3. Create a Virtual Environment

``` bash
python -m venv venv
```

Activate the environment:

``` bash
# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate
```

### 4. Install Dependencies

``` bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project root directory:

``` env
DATABASE_URL=postgresql://user:password@localhost:5432/contract_audit
GROQ_API_KEY=your_groq_api_key
PORT=8000
```

Replace the example database credentials and API key with your actual
configuration.

> **Security note:** Do not commit your `.env` file or expose your Groq
> API key in a public repository.

### 6. Run the Development Server

``` bash
uvicorn main:app --reload --port 8000
```

The backend will be available at:

``` text
http://localhost:8000
```

### 7. Open the API Documentation

FastAPI provides interactive API documentation:

  Interface    URL
  ------------ -------------------------------
  Swagger UI   `http://localhost:8000/docs`
  ReDoc        `http://localhost:8000/redoc`

------------------------------------------------------------------------

## API Documentation

The backend currently describes two main endpoints for contract
ingestion and semantic querying.

### 1. Upload Contract

`POST /contracts/upload`

Uploads a PDF contract, extracts its content, generates embeddings, and
stores the processed information.

**Content type:** `multipart/form-data`

#### Request Parameters

  -----------------------------------------------------------------------
  Parameter               Type                    Description
  ----------------------- ----------------------- -----------------------
  `file`                  PDF file                Contract document to
                                                  upload.

  `title`                 String                  Contract title.

  `vendor`                String                  Vendor or supplier
                                                  name.

  `value`                 Float                   Contract value.

  `tenant_id`             UUID / String           Identifier used for
                                                  tenant-level data
                                                  isolation.
  -----------------------------------------------------------------------

#### Example Request

``` bash
curl -X POST "http://localhost:8000/contracts/upload" \
  -F "file=@contract.pdf" \
  -F "title=Software Services Agreement" \
  -F "vendor=Acme Corp" \
  -F "value=50000" \
  -F "tenant_id=a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d"
```

#### Processing

-   Extract PDF text.
-   Generate overlapping text chunks.
-   Create vector embeddings.
-   Store contract metadata and embeddings.

### 2. Query Contract

`POST /contracts/query`

Performs semantic retrieval and generates an AI-powered response using
retrieved contract information.

**Content type:** `application/json`

#### Request Body

``` json
{
  "prompt": "What are the termination conditions and liability caps?",
  "tenant_id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d"
}
```

#### Request Parameters

  -----------------------------------------------------------------------
  Parameter               Type                    Description
  ----------------------- ----------------------- -----------------------
  `prompt`                String                  Natural-language
                                                  question about the
                                                  contract.

  `tenant_id`             UUID / String           Tenant identifier used
                                                  to scope document
                                                  retrieval.
  -----------------------------------------------------------------------

#### Example Request

``` bash
curl -X POST "http://localhost:8000/contracts/query" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "What are the termination conditions and liability caps?",
    "tenant_id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d"
  }'
```

#### Processing

-   Generate a query embedding.
-   Retrieve semantically relevant contract chunks.
-   Construct context for the LLM.
-   Generate an answer through Groq.
-   Return the generated analysis.

*The exact response schema depends on the backend implementation.*

------------------------------------------------------------------------

## Database and Vector Storage

The system uses a relational database with vector-storage capabilities
to manage contract information and support semantic retrieval.

### PostgreSQL with pgvector

PostgreSQL combined with pgvector provides:

-   Storage for contract metadata.
-   Storage for extracted document chunks.
-   Storage for numerical vector embeddings.
-   Similarity-based vector retrieval.
-   Tenant-based filtering during document queries.

### Vector Similarity Search

The system uses cosine similarity to compare the user's query embedding
with stored contract embeddings.

\[ `\text{Similarity}`{=tex}(A,B) =
`\frac{A \cdot B}{\|A\| \, \|B\|}`{=tex} \]

A higher cosine similarity score generally indicates that two vectors
point in a more similar direction. This helps retrieve contract sections
that are semantically related to the user's question.

------------------------------------------------------------------------

## Security and Multi-Tenant Isolation

Procurement contracts may contain confidential business information, so
data isolation and secure API configuration are important.

The system incorporates tenant identifiers into its ingestion and query
workflows. Important security considerations include:

-   Associate uploaded contracts with their respective tenant IDs.
-   Filter retrieved contract chunks by tenant ID.
-   Prevent one tenant from retrieving another tenant's documents.
-   Keep API credentials in environment variables.
-   Validate uploaded document types and request data.
-   Avoid exposing sensitive contract content in application logs.

> **Important:** Passing a tenant ID in a request does not, by itself,
> provide authentication or authorization. A production deployment
> should verify tenant identity using authenticated user credentials and
> enforce access control at the application and database levels.

------------------------------------------------------------------------

## Example Use Cases

The engine can help users search and understand different types of
contractual information.

  -----------------------------------------------------------------------
  Use Case                            Example Question
  ----------------------------------- -----------------------------------
  Termination Review                  What conditions allow either party
                                      to terminate the agreement?

  Liability Analysis                  What is the maximum liability of
                                      the vendor?

  Payment Review                      What are the payment terms and
                                      deadlines?

  Contract Duration                   When does the agreement expire?

  Renewal Conditions                  Does the agreement include
                                      automatic renewal?

  Confidentiality Review              What confidentiality obligations
                                      are included?

  Vendor Obligations                  What responsibilities must the
                                      vendor fulfill?

  Risk Identification                 Which clauses may create potential
                                      risks for the organization?
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Future Improvements

The project can be extended with additional capabilities:

-   **Contract Clause Classification:** Automatically categorize clauses
    such as termination, confidentiality, liability, payment, and
    indemnification.
-   **Risk Severity Assessment:** Classify potential risks into Low,
    Medium, and High categories using clearly defined criteria.
-   **Clause-Level Citations:** Provide page numbers and exact
    supporting contract excerpts with generated answers.
-   **Contract Comparison:** Compare multiple contracts and identify
    differences in important clauses.
-   **Automated Contract Summaries:** Generate structured summaries
    containing important obligations, dates, and conditions.
-   **OCR Support:** Process scanned PDF documents using an OCR
    pipeline.
-   **Advanced Retrieval:** Experiment with hybrid search combining
    keyword-based retrieval and vector similarity.
-   **Improved Tenant Authorization:** Add authenticated tenant access
    and stronger document-level permissions.
-   **Audit History:** Record user queries, retrieved evidence, and
    generated analysis.
-   **Frontend Integration:** Build a complete Next.js interface for
    document management, contract search, and risk analysis.
-   **Document Export:** Allow users to export contract summaries and
    risk reports.

------------------------------------------------------------------------

## Important Disclaimer

This project is an AI-assisted contract search and analysis tool. Its
outputs may be incomplete, inaccurate, or missing important legal
context. It should not be treated as legal advice or as a substitute for
review by a qualified legal professional. Users should verify important
findings against the original contract and consult an appropriate legal
expert before making legal or business decisions.

------------------------------------------------------------------------

```{=html}
<p align="center">
```
`<strong>`{=html}Built with Python, FastAPI, Vector Search, and
RAG`</strong>`{=html} `<br />`{=html} `<em>`{=html}Making complex
procurement contracts easier to search, understand, and
review.`</em>`{=html}
```{=html}
</p>
```
