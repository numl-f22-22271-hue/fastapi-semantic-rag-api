# Semantic RAG API

A FastAPI RAG service that loads PDF and text documents, creates embeddings, stores vectors in Supabase, retrieves relevant context, and generates grounded answers with Ollama.

Copy `.env.example` to `.env`, set the Supabase values, install the requirements, and run `uvicorn main:app --reload --port 8000`.
