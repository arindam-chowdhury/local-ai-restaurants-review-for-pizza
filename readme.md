# Local Pizza Restaurant RAG Chatbot 🍕

*A practice project for building a local Retrieval-Augmented Generation (RAG) application.*

This repository contains a local RAG chatbot designed to act as an expert on pizza restaurants. It was built as a follow-along practice project (based on community AI tutorials) to learn how to integrate LangChain, local Ollama models, and a Chroma vector database.

Everything runs entirely locally, ensuring complete privacy and offline capability.

## Features
* **Local Embeddings & LLM**: Uses Ollama to run `mxbai-embed-large` for text embeddings and `llama3.1` for generating responses.
* **Vector Storage**: Automatically builds and persists a local ChromaDB vector store from a CSV of reviews.
* **Context-Aware Responses**: Retrieves the top 5 most relevant reviews to ground the LLM's answers in the provided dataset.

## Prerequisites
* **Python 3.8+**
* **[Ollama](https://ollama.com/)** installed and running on your system.

## Setup & Installation

**1. Clone the repository**
```bash
git clone <your-repository-url>
cd <your-repository-directory>
```
**2. Install required Python packages**
```bash
pip install pandas langchain langchain-ollama langchain-chroma chromadb
```
**3. Pull the required Ollama models**

Make sure Ollama is running in the background, then open your terminal and pull the necessary models:
```bash
ollama pull llama3.1
ollama pull mxbai-embed-large
```
**4. Add your data**

Ensure you have the tutorial's CSV file named `realistic_restaurant_reviews.csv` in the root directory.

## Project Structure
* **vector.py**: Handles reading the CSV dataset, generating embeddings, storing them in a local Chroma database (`./chroma_langchain_db`), and setting up the retriever.

* **main.py**: The interactive chat script. It takes user input, retrieves relevant reviews from the database, and feeds them into the `llama3.1` model.

## Usage
Run the main script to start the interactive chat:
```bash
python main.py
```
Type your question about pizza places when prompted. Type `q` to quit the application.

Note: If you are following the tutorial closely, make sure your `main.py` passes the dynamic `question` variable to the invoke chain, rather than a hardcoded string, so the chatbot responds accurately to your specific inputs!