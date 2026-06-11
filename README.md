# Resume Intelligence Assistant (RAG-based GenAI System)# rag-resume-ai-assistant

## Overview
A Retrieval-Augmented Generation (RAG) system that enables semantic querying of resumes, job descriptions, and career documents using LLMs and vector search.

The system converts unstructured resumes into a searchable knowledge base and generates contextual insights such as skill gaps, job-fit analysis, and career recommendations.

---

## Key Features
- Semantic search over resumes using embeddings
- RAG-based LLM response generation
- Skill gap analysis and job-fit evaluation
- Context-aware resume summarization
- FastAPI backend for inference
- Dockerized deployment for portability

---

## System Architecture

User Query  
→ FastAPI Backend  
→ LangChain Orchestrator  
→ Vector Database (Embeddings)  
→ Top-K Retrieval  
→ Context Augmentation  
→ LLM Response Generation

---

## Tech Stack
- Python
- LangChain
- OpenAI / LLM APIs
- FAISS / Vector DB
- FastAPI
- Docker
- NLP Embeddings

---

## Core Modules

### 1. Data Ingestion
- Extracts text from resumes and documents
- Cleans and chunks text for embedding

### 2. Embedding Pipeline
- Converts text into dense vector representations
- Stores embeddings for semantic retrieval

### 3. Retrieval System
- Uses cosine similarity to fetch top-K relevant chunks

### 4. LLM Generation
- Injects retrieved context into prompts
- Generates grounded and factual responses

---

## Evaluation Metrics
- Retrieval Accuracy (Top-K relevance)
- Response Relevance Score
- Latency per query
- Hallucination reduction via grounding

---

## Deployment
- Built using FastAPI REST APIs
- Containerized using Docker
- Supports modular and scalable inference

---

## Example Use Cases
- Resume optimization
- Job matching
- Skill gap analysis
- Candidate evaluation support system

---

## How to Run

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
