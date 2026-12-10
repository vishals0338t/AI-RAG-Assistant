# 🤖 AI RAG Assistant

An AI-powered PDF Question Answering Assistant built using **Retrieval-Augmented Generation (RAG)**, **Google Gemini**, **Qdrant**, and **n8n**.

Upload PDF documents and ask questions about their content. The assistant retrieves relevant information from uploaded documents and uses AI to generate context-aware answers.

## 🚀 Features

- 📄 Upload PDF documents through a form.
- ✂️ Extract and split PDF content into smaller chunks.
- 🧠 Generate embeddings using Google Gemini.
- 🗄️ Store document embeddings in Qdrant Vector Database.
- 💬 Ask questions through an AI chat interface.
- 🔍 Retrieve relevant document chunks using vector similarity search.
- 🤖 Generate context-aware answers using Google Gemini.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini | LLM and text embeddings |
| Qdrant | Vector database |
| Docker | Local deployment |
| RAG | Retrieval-Augmented Generation |

## 🏗️ System Architecture

### 1. PDF Ingestion Pipeline

1. User uploads a PDF document.
2. n8n receives the uploaded file.
3. Default Data Loader extracts and splits the document text.
4. Google Gemini generates vector embeddings.
5. Qdrant stores the document embeddings.

### 2. RAG Chat Pipeline

1. User asks a question through the chat interface.
2. The AI Agent receives the question.
3. Qdrant searches for relevant document chunks.
4. Retrieved context is provided to the AI Agent.
5. Google Gemini generates an answer based on the retrieved information.

## 🔄 Workflow

```text
PDF Upload

If you find this helpful,consider giving it a ⭐️
