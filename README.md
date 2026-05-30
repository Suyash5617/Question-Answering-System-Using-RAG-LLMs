# 📘 Intelligent Document Question Answering System using RAG

## 🧠 Project Overview
This project is a Retrieval-Augmented Generation (RAG) based AI system that allows users to upload PDF documents and ask questions based on their content. It extracts text from PDFs, converts it into embeddings, stores them in a FAISS vector database, retrieves relevant chunks using semantic search, and generates intelligent answers using a local LLM (Llama3 via Ollama).

---

## 🚀 Features
- 📄 Upload PDF documents  
- 🔍 Extract text from PDFs  
- ✂️ Smart text chunking with overlap  
- 🧠 Sentence Transformer embeddings  
- ⚡ FAISS vector database for fast similarity search  
- 🤖 Local LLM integration using Ollama (Llama3)  
- 💬 Ask questions from PDF content  
- 🎯 Context-aware AI answers  
- 🎨 Beautiful Streamlit UI  

---

## 🏗️ RAG Architecture Flow
PDF Upload → Text Extraction → Chunking → Embeddings → FAISS Index → User Question → Semantic Search → Context Retrieval → LLM (Llama3) → Final Answer

---

## 🛠️ Tech Stack
Python, Streamlit, PyPDF2, Sentence Transformers, FAISS, NumPy, Requests, Ollama, Llama3
