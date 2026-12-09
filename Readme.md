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

Built with Python, FastAPI, FastEmbed, PostgreSQL, pgvector, and Groq.

</div>

---

## 📌 Table of Contents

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

### Main Objective

Make lengthy procurement contracts searchable and easier to understand by helping users identify information such as:

- Termination conditions.
- Liability limitations.
- Payment obligations.
- Contract duration.
- Renewal conditions.
- Confidentiality clauses.
- Vendor responsibilities.
- Indemnification provisions.
- Potential contractual risks.

**The goal is to reduce manual contract-review effort by combining semantic search with AI-powered analysis.**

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

### Architecture Diagram

```text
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
      |                      |       |                        |
      | Contract Metadata    |       | Context-Based Answers  |
      | Document Chunks      |       | Risk Observations      |
      | Vector Embeddings    |       |                        |
      +----------------------+       +------------------------+
