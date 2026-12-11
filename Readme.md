# ⚖️ Contract Audit & Legal Risk Analysis Engine

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![RAG](https://img.shields.io/badge/AI-RAG-8A2BE2?style=for-the-badge)
![FastEmbed](https://img.shields.io/badge/Embeddings-FastEmbed-FF8C00?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Groq](https://img.shields.io/badge/LLM-Groq-000000?style=for-the-badge)
![Status](https://img.shields.io/badge/Project-In%20Development-blue?style=for-the-badge)

### AI-Powered Contract Intelligence and Legal Risk Analysis

An AI-powered contract intelligence backend that helps organizations search procurement contracts, retrieve relevant clauses, ask natural-language questions, and identify potential contractual risks using Retrieval-Augmented Generation (RAG).

**Built with Python, FastAPI, FastEmbed, PostgreSQL, pgvector, and Groq.**

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Project Objectives](#-project-objectives)
- [Core Features](#-core-features)
- [System Architecture](#-system-architecture)
- [End-to-End Workflow](#-end-to-end-workflow)
- [RAG Pipeline](#-rag-pipeline)
- [Technology Stack](#-technology-stack)
- [Database and Vector Storage](#-database-and-vector-storage)
- [API Documentation](#-api-documentation)
- [Security and Multi-Tenant Isolation](#-security-and-multi-tenant-isolation)
- [Installation and Setup](#-installation-and-setup)
- [Running the Application](#-running-the-application)
- [Example Use Cases](#-example-use-cases)
- [Project Structure](#-project-structure)
- [Technical Concepts Demonstrated](#-technical-concepts-demonstrated)
- [Future Enhancements](#-future-enhancements)
- [Important Disclaimer](#-important-disclaimer)
- [About the Project](#-about-the-project)

---

## 📖 Overview

The **Contract Audit & Legal Risk Analysis Engine** is an AI-powered backend designed to make procurement contracts easier to search, review, and understand.

Important information in a contract is often distributed across multiple pages and sections. Manually locating obligations, payment conditions, termination clauses, and potential risks can be time-consuming.

This system addresses that problem by allowing users to upload PDF contracts and ask questions about their contents using natural language.

The application uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant contract information before generating an AI-powered response.

Instead of sending an entire contract to an LLM, the system searches for relevant sections and uses the retrieved content as context for answering questions.

### How It Works

The system follows an end-to-end document intelligence pipeline:

1. Accepts procurement contracts in PDF format.
2. Extracts text from uploaded documents.
3. Divides extracted text into smaller, overlapping chunks.
4. Generates vector embeddings using FastEmbed.
5. Stores document chunks, metadata, and embeddings in PostgreSQL with pgvector.
6. Converts user questions into vector embeddings.
7. Retrieves relevant contract sections through semantic search.
8. Sends the retrieved context to an LLM through the Groq API.
9. Generates context-based answers and potential risk observations.

### Information the System Helps Identify

- Termination conditions.
- Liability limitations.
- Payment obligations.
- Contract duration.
- Renewal conditions.
- Confidentiality clauses.
- Vendor responsibilities.
- Indemnification provisions.
- Potential contractual risks.

**Main Goal:** Reduce manual contract-review effort by combining semantic search with AI-powered analysis.

---

## ⚠️ Problem Statement

Reviewing lengthy procurement contracts manually can be difficult and time-consuming.

Important contractual information may be spread across different sections, making it challenging to identify specific obligations and conditions quickly.

For example, a procurement officer reviewing a software services agreement may need to find:

- What happens if the vendor fails to deliver?
- Can either party terminate the agreement?
- What is the maximum liability of the vendor?
- Are there any automatic renewal conditions?
- What happens if confidential information is disclosed?

Traditional keyword searches may fail when the contract uses different terminology from the user's question.

### Traditional Search vs. RAG-Based Contract Analysis

| Traditional Document Search | RAG-Based Contract Analysis |
|---|---|
| Primarily depends on matching keywords. | Searches based on semantic meaning. |
| Users may need to know exact terminology. | Users can ask questions in natural language. |
| Often requires manually opening relevant sections. | Automatically retrieves relevant contract passages. |
| Does not inherently generate contextual answers. | Uses an LLM to generate context-based responses. |
| Manual interpretation is required. | Helps explain relevant clauses and potential risks. |

### 💡 Proposed Solution

The project uses a Retrieval-Augmented Generation architecture to connect contract documents with natural-language question answering.

It combines three major components:

**1. Document Processing**

- Extracts text from uploaded PDF contracts.
- Divides lengthy documents into manageable chunks.
- Preserves document information and metadata.

**2. Semantic Retrieval**

- Generates embeddings using FastEmbed.
- Stores vectors using PostgreSQL and pgvector.
- Retrieves relevant contract sections based on query similarity.

**3. AI-Powered Analysis**

- Sends retrieved contract sections to the Groq API.
- Generates answers based on available contract evidence.
- Identifies potential contractual risks.
- Provides supporting references when available.

> **Important:** The system assists with contract review and information retrieval. It does not independently determine legal compliance or replace qualified legal professionals.

---

## 🎯 Project Objectives

The main objectives of the Contract Audit & Legal Risk Analysis Engine are:

- Build an AI-powered contract intelligence backend.
- Process procurement contracts in PDF format.
- Extract and organize contractual information.
- Implement intelligent document chunking.
- Generate vector embeddings using FastEmbed.
- Implement semantic search using pgvector.
- Build a Retrieval-Augmented Generation pipeline.
- Integrate an LLM through the Groq API.
- Answer natural-language questions about contracts.
- Identify potential contractual risks from retrieved evidence.
- Support tenant-based document retrieval.
- Expose document processing and querying through REST APIs.

---

## 🚀 Core Features

### 1. Contract Document Ingestion

The application accepts procurement contracts in PDF format through the backend API.

**Capabilities:**

- Accept PDF documents.
- Extract text from uploaded contracts.
- Process document content page by page.
- Capture metadata such as contract title, vendor, contract value, and tenant ID.
- Prepare extracted content for semantic retrieval.

### 2. Intelligent Text Chunking

Long contract documents are divided into smaller text segments to make retrieval more effective.

**Capabilities:**

- Split extracted text into manageable chunks.
- Use overlapping chunks to preserve context between neighboring sections.
- Prepare document content for embedding generation.
- Improve retrieval of relevant contractual information.

**Why Chunking Matters**

Sending an entire contract to an LLM can be inefficient and may exceed context limitations.

Chunking allows the system to retrieve only the sections relevant to a user's question.

### 3. Local Vector Embedding Generation

The system uses **FastEmbed** to generate dense vector representations of contract text.

**Capabilities:**

- Generate embeddings locally.
- Convert document chunks into numerical vector representations.
- Generate embeddings for user queries.
- Support similarity-based document retrieval.

Embeddings represent the semantic meaning of text as numerical vectors, allowing the system to compare documents and questions based on meaning rather than exact wording.

### 4. Semantic Search

The system retrieves relevant contract sections based on the meaning of a question instead of relying only on exact keyword matches.

**Example Question:**

> What happens if the vendor fails to deliver the services?

The retrieval process can identify relevant sections about:

- Service obligations.
- Breach conditions.
- Penalties.
- Vendor responsibilities.
- Termination provisions.

This is useful even when the contract uses different terminology from the user's question.

### 5. AI-Powered Contract Analysis

The system uses the Groq API to generate responses from retrieved contract information.

**Capabilities:**

- Analyze retrieved contract sections.
- Answer natural-language questions.
- Identify potential contractual risks.
- Explain relevant obligations and conditions.
- Include supporting contract references or citations when available in the retrieved context.

### 6. Multi-Tenant Data Isolation

The query endpoint accepts a tenant identifier to scope document retrieval.

**Capabilities:**

- Associate contract records with tenant metadata.
- Include tenant information during semantic retrieval.
- Scope query results to the requested tenant's contract data.
- Support separation of contract information between different tenants.

### 7. RESTful API Backend

FastAPI provides endpoints for document ingestion and semantic querying.

**Capabilities:**

- PDF upload endpoint.
- Contract query endpoint.
- Pydantic request validation.
- Interactive Swagger API documentation.
- JSON-based communication with a frontend.

---

## 🏗️ System Architecture

The application follows a modular architecture that separates document ingestion, vector retrieval, database storage, and LLM-based analysis.

### High-Level Architecture

```text
                  NEXT.JS FRONTEND
                         |
                  HTTP / JSON / File
                         |
                         v
+------------------------------------------------------+
|                   FASTAPI BACKEND                    |
|                                                      |
|  +------------------------+  +---------------------+ |
|  | INGESTION PIPELINE     |  | SEMANTIC QUERY      | |
|  |                        |  | ENGINE              | |
|  | 1. PDF Text Extraction |  |                     | |
|  | 2. Text Chunking       |  | 1. Query Embedding  | |
|  | 3. Embedding Generation|  | 2. Vector Search    | |
|  |                        |  | 3. Context Retrieval| |
|  +------------+-----------+  | 4. Context Building | |
|               |              +----------+----------+ |
+---------------|-------------------------|------------+
                |                         |
                v                         v
     +----------------------+   +----------------------+
     | VECTOR STORAGE       |   | GROQ API             |
     |                      |   |                      |
     | PostgreSQL           |   | LLM Response         |
     | + pgvector           |   | Generation           |
     |                      |   |                      |
     | Contract Metadata    |   | Context-Based Answers|
     | Document Chunks      |   | Risk Observations    |
     | Vector Embeddings    |   |                      |
     +----------------------+   +----------------------+
```

### Architecture Explanation

| Component | Responsibility |
|---|---|
| Next.js Frontend | Provides the user interface for contract uploads and queries. |
| FastAPI | Handles API requests and coordinates backend operations. |
| Document Ingestion | Extracts and prepares PDF contract content. |
| Text Chunking | Divides documents into smaller overlapping sections. |
| FastEmbed | Generates vector embeddings from text. |
| PostgreSQL | Stores document information and metadata. |
| pgvector | Stores and searches vector embeddings. |
| Semantic Retrieval | Finds contract sections relevant to user questions. |
| Groq API | Generates AI responses using retrieved context. |

---

## 🔄 End-to-End Workflow

The application follows two major workflows: document ingestion and contract querying.

### 1. Document Ingestion Workflow

When a user uploads a contract, the system processes it and prepares it for semantic search.

```text
       User Uploads PDF
              |
              v
        FastAPI Endpoint
              |
              v
       PDF Text Extraction
              |
              v
        Text Processing
              |
              v
        Text Chunking
              |
              v
     Generate Embeddings
          (FastEmbed)
              |
              v
       PostgreSQL Database
              |
              v
         pgvector Storage
              |
              v
      Contract Ready for Search
```

### 2. Contract Query Workflow

When a user asks a question, the system retrieves relevant contract sections before generating an answer.

```text
        User Question
              |
              v
        FastAPI Endpoint
              |
              v
       Query Embedding
          (FastEmbed)
              |
              v
       Semantic Vector Search
              |
              v
      Retrieve Relevant Chunks
              |
              v
       Build Context
              |
              v
           Groq API
              |
              v
      Generate AI Response
              |
              v
       Return Answer to User
```

### Complete Workflow Summary

| Stage | Operation |
|---|---|
| 1 | Upload PDF contract |
| 2 | Extract document text |
| 3 | Divide text into chunks |
| 4 | Generate embeddings |
| 5 | Store vectors and metadata |
| 6 | Receive a natural-language question |
| 7 | Generate query embedding |
| 8 | Retrieve relevant contract sections |
| 9 | Send context to Groq |
| 10 | Generate and return an answer |

---

## 🧠 RAG Pipeline

Retrieval-Augmented Generation (RAG) is the central AI technique used in this project.

It combines information retrieval with language generation to produce answers grounded in retrieved contract content.

### What Is RAG?

RAG is an approach in which an AI system first retrieves relevant information from an external knowledge source and then uses that information to generate a response.

In this project:

- The knowledge source consists of uploaded procurement contracts.
- FastEmbed generates vector representations.
- PostgreSQL and pgvector store and retrieve relevant information.
- Groq generates responses using the retrieved contract context.

### RAG Pipeline Components

**1. Document Loading**

PDF contracts are uploaded and their text is extracted.

**2. Text Splitting**

The extracted text is divided into smaller overlapping chunks.

**3. Embedding Generation**

FastEmbed converts document chunks into numerical vectors.

**4. Vector Storage**

PostgreSQL with pgvector stores embeddings alongside document chunks and metadata.

**5. Query Processing**

The user's question is converted into an embedding using the same embedding model.

**6. Semantic Retrieval**

The system searches for document chunks with similar semantic meaning.

**7. Context Construction**

Retrieved chunks are combined into relevant context for the language model.

**8. Response Generation**

The Groq API uses the retrieved context to generate a natural-language answer.

### RAG vs. Traditional LLM Querying

| Traditional LLM Querying | Retrieval-Augmented Generation |
|---|---|
| Uses the model's existing knowledge. | Retrieves information from uploaded contracts. |
| May not know private contract contents. | Can use private document content as context. |
| May produce unsupported answers. | Grounds responses in retrieved evidence when available. |
| Does not automatically search uploaded documents. | Searches relevant document chunks before generation. |

**Key Idea:** The LLM does not need to receive the entire contract. It receives the relevant retrieved sections needed to answer the user's question.

---

## 🛠️ Technology Stack

The project combines backend development, vector search, document processing, and AI-powered language generation.

| Technology | Category | Purpose |
|---|---|---|
| Python 3.10+ | Programming Language | Backend and AI development |
| FastAPI | Backend Framework | REST API development |
| FastEmbed | Embedding Framework | Local vector embedding generation |
| PostgreSQL | Database | Persistent document and metadata storage |
| pgvector | Vector Extension | Vector storage and similarity search |
| Groq | LLM API | Context-based response generation |
| Next.js | Frontend Framework | User interface |

### Core Technical Concepts

- Retrieval-Augmented Generation (RAG)
- Large Language Models (LLMs)
- Vector Embeddings
- Semantic Search
- Document Processing
- Text Chunking
- Vector Similarity Search
- PostgreSQL Database Management
- Multi-Tenant Data Isolation
- REST API Development

---

## 🗄️ Database and Vector Storage

The application uses **PostgreSQL with pgvector** as its database and vector storage layer.

PostgreSQL stores contract information, document chunks, and associated metadata, while pgvector supports similarity-based searches using vector embeddings.

### Database Responsibilities

| Data Category | Purpose |
|---|---|
| Contract Metadata | Stores information about uploaded contracts. |
| Document Chunks | Stores extracted and divided contract text. |
| Vector Embeddings | Stores numerical representations of document chunks. |
| Tenant Information | Associates contract data with tenant identifiers. |
| Contract Attributes | Maintains available details such as title, vendor, and contract value. |

### Why pgvector?

Traditional database searches primarily rely on exact values and keyword matching.

pgvector allows the application to search for similar vector representations, making it possible to retrieve contract passages based on semantic meaning.

### Database Workflow

```text
       Extracted Contract Text
                |
                v
          Text Chunking
                |
                v
       FastEmbed Embeddings
                |
                v
       PostgreSQL + pgvector
                |
                v
       Store Chunks and Vectors
                |
                v
        Semantic Similarity Search
```

---

## 🔌 API Documentation

FastAPI provides REST endpoints for interacting with the contract intelligence backend.

### Main API Operations

| Operation | Purpose |
|---|---|
| PDF Upload | Accepts and processes procurement contracts. |
| Contract Query | Accepts natural-language questions and retrieves relevant contract information. |

### API Documentation Interface

FastAPI provides interactive Swagger documentation for testing and exploring available endpoints.

Once the backend is running, open:

```text
http://127.0.0.1:8000/docs
```

*Note: Exact endpoint paths, HTTP methods, and request fields depend on the implemented API routes.*

---

## 🔐 Security and Multi-Tenant Isolation

The application includes tenant-aware document retrieval to help separate contract information belonging to different organizations.

### Multi-Tenant Approach

- Associate uploaded contract records with tenant metadata.
- Include tenant identifiers during document retrieval.
- Restrict semantic search to the requested tenant's contract data.
- Prevent unrelated tenant documents from being included in query context.

**Important:** Tenant filtering must be enforced on the backend and database query path. A tenant identifier supplied by a client should not be treated as proof of authorization. Production deployment should also implement authentication and authorization controls.

---

## 🚀 Installation and Setup

Follow these steps to prepare the application for local development.

### Prerequisites

Make sure the following tools are installed:

- Python 3.10 or later
- PostgreSQL
- pgvector PostgreSQL extension
- Git
- Node.js and npm (for the Next.js frontend)

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

Navigate to the project directory:

```bash
cd Contract-Audit-Legal-Risk-Analysis-Engine
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

### 3. Database Setup

1. Install and start PostgreSQL.
2. Create the application database.
3. Enable the pgvector extension.
4. Configure the database connection used by the backend.
5. Ensure the required tables and vector columns are available.

To enable pgvector in the database, run:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

### 4. Configure Groq

Obtain an API key from Groq and configure it according to the backend's configuration requirements.

Do not expose API keys in frontend code or commit credentials to version control.

### 5. Frontend Setup

If the frontend is maintained in a separate directory, navigate to it:

```bash
cd frontend
```

Install the frontend dependencies:

```bash
npm install
```

---

## ▶️ Running the Application

The backend and frontend can be started separately during local development.

### 1. Start the FastAPI Backend

Navigate to the backend directory and activate the virtual environment.

Run:

```bash
uvicorn main:app --reload
```

The backend will be available at:

```text
http://127.0.0.1:8000
```

Swagger API documentation:

```text
http://127.0.0.1:8000/docs
```

*Note: This command assumes the FastAPI application entry point is `main.py`. Adjust it according to your actual project structure.*

### 2. Start the Next.js Frontend

Open another terminal and navigate to the frontend directory.

Run:

```bash
npm run dev
```

Open the local URL displayed in the terminal to access the frontend.

*Note: Actual commands and directory names depend on your repository configuration.*

---

## 💼 Example Use Cases

The Contract Audit & Legal Risk Analysis Engine can assist with reviewing different sections of procurement contracts.

### 1. Vendor Delivery Obligations

**Question:**

"What happens if the vendor fails to deliver the services?"

**Relevant Information to Retrieve:**

- Delivery obligations.
- Service-level requirements.
- Breach conditions.
- Penalty provisions.
- Termination conditions.

### 2. Contract Termination

**Question:**

"Under what conditions can the agreement be terminated?"

**Relevant Information to Retrieve:**

- Termination clauses.
- Notice periods.
- Breach-related termination conditions.
- Rights of both parties.

### 3. Liability Analysis

**Question:**

"What is the maximum liability of the vendor?"

**Relevant Information to Retrieve:**

- Limitation of liability.
- Liability caps.
- Exceptions to liability limitations.
- Indemnification provisions.

### 4. Payment Obligations

**Question:**

"What are the payment terms mentioned in the contract?"

**Relevant Information to Retrieve:**

- Payment schedules.
- Invoice requirements.
- Payment deadlines.
- Late payment conditions.

### 5. Contract Renewal

**Question:**

"Does this contract include automatic renewal?"

**Relevant Information to Retrieve:**

- Contract duration.
- Renewal conditions.
- Notice requirements.
- Expiration provisions.

---

## 📂 Project Structure

The following is an illustrative structure showing how the application components can be organized.

```text
Contract-Audit-Legal-Risk-Analysis-Engine/
│
├── backend/
│   │
│   ├── main.py
│   │
│   ├── api/
│   │   └── ...
│   │
│   ├── services/
│   │   ├── document_processor.py
│   │   ├── text_chunker.py
│   │   ├── embedding_service.py
│   │   ├── retrieval_service.py
│   │   └── rag_service.py
│   │
│   ├── database/
│   │   └── ...
│   │
│   ├── models/
│   │   └── ...
│   │
│   ├── requirements.txt
│   └── ...
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── services/
│   ├── package.json
│   └── ...
│
├── README.md
└── ...
```

*Note: This structure is illustrative. Replace it with the actual directory and file names used in your repository.*

---

## 🧪 Technical Concepts Demonstrated

This project demonstrates several important concepts in AI engineering and software development.

### 1. Retrieval-Augmented Generation

RAG combines document retrieval with language generation to provide responses based on external information.

### 2. Vector Embeddings

Embeddings convert text into numerical representations that capture semantic meaning.

### 3. Semantic Search

Semantic search retrieves information based on meaning rather than relying only on exact keyword matches.

### 4. Text Chunking

Chunking divides lengthy documents into smaller sections to improve retrieval and context management.

### 5. Vector Database

pgvector enables similarity searches over numerical vector representations stored in PostgreSQL.

### 6. Large Language Models

LLMs generate natural-language responses using the contract information retrieved by the RAG pipeline.

### 7. Multi-Tenant Architecture

Tenant-based filtering helps separate document retrieval between different organizations.

### 8. REST API Development

FastAPI provides endpoints that allow the frontend and backend to communicate through HTTP requests and JSON responses.

---

## 🔮 Future Enhancements

The project can be extended with additional functionality, including:

- Support for DOCX and additional document formats.
- Advanced clause classification.
- Automated risk scoring and severity categorization.
- Contract comparison between different versions.
- Clause-level highlighting and references.
- More advanced document metadata extraction.
- Hybrid search combining keyword and vector retrieval.
- RAG evaluation and retrieval quality measurement.
- Improved tenant authentication and authorization.
- Contract summaries and executive reports.
- Document version management.
- Exportable contract audit reports.

---

## ⚖️ Important Disclaimer

The Contract Audit & Legal Risk Analysis Engine is designed as an AI-assisted document search and contract review tool.

Its responses and risk observations are generated using retrieved document content and an external language model.

AI-generated results may be incomplete or inaccurate. They should not be treated as definitive legal advice, legal compliance decisions, or a substitute for professional legal review.

Users should verify important findings against the original contract and consult qualified legal professionals before making legal or business decisions.

---

## 👨‍💻 About the Project

**Contract Audit & Legal Risk Analysis Engine** is an AI-powered application focused on making lengthy procurement contracts easier to search, understand, and review.

The project combines document processing, vector embeddings, semantic retrieval, and large language models into a Retrieval-Augmented Generation pipeline.

It demonstrates practical AI engineering concepts by connecting uploaded contract documents with natural-language question answering and potential legal risk identification.

### Project Information

| Detail | Description |
|---|---|
| Project Name | Contract Audit & Legal Risk Analysis Engine |
| Category | AI Engineering / LegalTech |
| Programming Language | Python 3.10+ |
| Backend | FastAPI |
| Frontend | Next.js |
| Embedding Framework | FastEmbed |
| Vector Storage | PostgreSQL + pgvector |
| LLM Provider | Groq |
| Core Architecture | Retrieval-Augmented Generation |
| Project Status | In Development |

---

<div align="center">

**Built with Python, FastAPI, FastEmbed, PostgreSQL, pgvector, and Groq.**

</div>
