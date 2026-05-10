# RAG-Customer-Support-Assistant

## Project Overview

This project implements a **Retrieval-Augmented Generation (RAG)** based Customer Support Assistant capable of answering user queries using information retrieved from a PDF knowledge base. The system uses semantic search, vector embeddings, and Large Language Models (LLMs) to generate contextual and accurate responses.

The project also supports **Human-in-the-Loop (HITL)** escalation for handling complex or unknown queries.

---

# Features

✅ PDF Knowledge Base Processing.
✅ Document Chunking.
✅ Semantic Embeddings using Sentence Transformers.
✅ ChromaDB Vector Database Integration.
✅ Semantic Similarity Search.
✅ Retrieval-Augmented Generation (RAG).
✅ Groq LLM Integration.
✅ Human-in-the-Loop (HITL) Escalation.
✅ Context-Aware Response Generation.
✅ Console-Based Chatbot Interface.

---

# Technologies Used

* Python.
* LangChain.
* LangGraph.
* ChromaDB.
* HuggingFace Embeddings.
* Groq LLM.
* PyPDF.
* Sentence Transformers.
* Python Dotenv.

---

# Project Structure

```text
RAG-Customer-Support/
│
├── Data/
│   └── support_manual.pdf
├── Docs/
│   └── High Level Design.pdf
│   └── Low Level Design.pdf
│   └── Technical Document.pdf
│
├── chroma_db/
│
├── env/
│
├── main.py
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

---

# Workflow

## 1. PDF Loading

The system loads the support manual PDF using PyPDFLoader.

## 2. Document Chunking

The extracted text is divided into smaller chunks using RecursiveCharacterTextSplitter.

## 3. Embedding Generation

Each chunk is converted into vector embeddings using the sentence-transformers/all-MiniLM-L6-v2 model.

## 4. Vector Storage

Embeddings are stored in ChromaDB for semantic retrieval.

## 5. Semantic Retrieval

When the user asks a question, the system retrieves the most relevant chunks using similarity search.

## 6. Response Generation

Retrieved context is passed to the Groq LLM to generate contextual answers.

## 7. HITL Escalation

If the model cannot answer confidently, the query is escalated to human support.

---

# Installation

# Create Virtual Environment

## Windows

```bash
python -m venv env
env\Scripts\activate
```

# Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Environment Variables

Create a `.env` file in the project root directory and add your Groq API key:

```env
GROQ_API_KEY=your_api_key_here
```

---

# Run the Project

```bash
python main.py
```

---

# Sample Queries

```text
What is the refund policy?

How can I reset my password?

How do I cancel my subscription?

What should I do if my payment fails?
```

---

# HITL Escalation Example

If the model cannot answer a query using the provided context, the system automatically triggers Human-in-the-Loop escalation.

Example:

```text
User Query:
I need legal support regarding account suspension.
```

System Response:

```text
Escalated to Human Support
```

---

# Requirements

```text
langchain
langchain-community
langchain-core
langchain-groq
langchain-text-splitters
langgraph
chromadb
sentence-transformers
pypdf
python-dotenv
```

---

# Future Enhancements

* Multi-document support.
* Web-based UI.
* Conversational memory.
* Feedback learning loop.
* Authentication system.
* Cloud deployment.
* Admin dashboard.
* Advanced routing logic.

---

# Learning Outcomes

Through this project, I gained practical knowledge in:

* Retrieval-Augmented Generation (RAG).
* Semantic Search.
* Vector Databases.
* Embedding Models.
* Prompt Engineering.
* LangChain.
* LangGraph.
* Human-in-the-Loop Systems.
* AI Workflow Design.

---

# Conclusion

This project demonstrates how RAG architecture, semantic retrieval, and Human-in-the-Loop escalation can be combined to build an intelligent and scalable customer support assistant. The system improves contextual response quality while reducing hallucinations through grounded retrieval mechanisms.
