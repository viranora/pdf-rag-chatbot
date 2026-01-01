# 📄 Local RAG PDF Assistant

> **Chat with your documents securely.** A local Retrieval-Augmented Generation (RAG) system that allows users to interact with PDF files using state-of-the-art Open Source LLMs.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![LangChain](https://img.shields.io/badge/LangChain-v0.2-green)
![HuggingFace](https://img.shields.io/badge/HuggingFace-Inference-yellow)
![Gradio](https://img.shields.io/badge/Frontend-Gradio-orange)

## 💡 Overview

This project implements a **RAG (Retrieval-Augmented Generation)** pipeline designed to process PDF documents and answer user queries based *only* on the document's content.

Unlike standard chatbots, this system minimizes hallucinations by grounding the LLM's responses in the provided vector context. It uses **Hugging Face's Zephyr-7b-beta** model for high-quality, chat-optimized responses without the cost of OpenAI APIs.

## 🏗️ Technical Architecture

The system follows a modular pipeline:

1.  **Ingestion:** Loads PDF documents using `pypdf`.
2.  **Chunking:** Splits text into manageable chunks (1000 characters) using `RecursiveCharacterTextSplitter` to preserve context.
3.  **Embedding:** Converts text chunks into vector representations using `sentence-transformers/all-MiniLM-L6-v2`.
4.  **Vector Storage:** Stores embeddings locally using **FAISS** (Facebook AI Similarity Search) for efficient similarity retrieval.
5.  **Retrieval & Generation:**
    * Retrieves top-k relevant chunks based on user query.
    * Generates a response using **Zephyr-7b-beta** via Hugging Face Inference API.
6.  **UI:** Provides a clean, interactive chat interface via **Gradio**.

## 🚀 Features

* **Zero Cost:** Uses open-source models via Hugging Face.
* **Secure:** API tokens are never hardcoded; they are requested securely at runtime.
* **Context-Aware:** Uses specific document context to answer questions, reducing AI hallucinations.
* **User-Friendly:** Simple web interface (Gradio) for non-technical users.

## 🛠️ Installation & Setup

### Prerequisites
* Python 3.10 or higher
* A Hugging Face Account & Access Token (Read permission)

### 1. Clone the Repository

git clone [https://github.com/viranora/local-rag-chatbot.git](https://github.com/viranora/local-rag-chatbot.git)
cd local-rag-chatbot

### 2. Install Dependencies

### 3. Add Your Document

Place the PDF file you want to analyze into the root directory of the project.

Note: The script automatically detects the first PDF file in the folder.

### Usage
Run the main script:

python main.py

The terminal will prompt you for your Hugging Face Token. Paste it (input will be hidden) and press Enter.

The system will process the PDF (Chunking & Vectorization).

A local URL (e.g., http://127.0.0.1:7860) will appear. Click it to open the chat interface.

Developed by sema
