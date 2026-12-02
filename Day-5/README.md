# Day 5 Task: PDF RAG (Retrieval-Augmented Generation) Question-Answering System

A complete end-to-end Retrieval-Augmented Generation (RAG) pipeline built in Google Colab that extracts text from both digital and scanned PDFs, generates dense vector embeddings, indexes them in FAISS, and answers user questions strictly grounded in the document context.

## Overview
The notebook begins by comparing sentence embedding dimensions (`all-MiniLM-L6-v2` with 384 dimensions vs. `all-mpnet-base-v2` with 768 dimensions) and then implements an interactive CLI-style PDF Q&A assistant using Groq.

## Pipeline Architecture
1. **PDF Text Extraction & OCR Fallback:**
   - Extracts native text using PyMuPDF (`fitz`).
   - Automatically falls back to **Tesseract OCR** (`pytesseract` + `Pillow`) at 2x resolution if a page contains scanned images with no selectable text.
2. **Text Chunking:**
   - Splits extracted text into overlapping chunks (`chunk_size=500`, `overlap=100`) to preserve semantic continuity across boundaries.
3. **Embedding & Vector Indexing:**
   - Encodes text chunks using `all-MiniLM-L6-v2` (`SentenceTransformer`) with L2 normalization.
   - Stores normalized vectors in a **FAISS** inner-product index (`IndexFlatIP`) for fast cosine-similarity retrieval.
4. **Grounded Generation:**
   - Retrieves the top-$k$ ($k=3$) relevant chunks and passes them to Groq (`openai/gpt-oss-20b`) with strict system instructions to prevent hallucinations.

## Tech Stack
- **PDF & OCR:** PyMuPDF (`fitz`), Tesseract OCR (`pytesseract`), `pdf2image`, `Pillow`
- **Embeddings:** `sentence-transformers` (`all-MiniLM-L6-v2`, `all-mpnet-base-v2`)
- **Vector Store:** FAISS (`faiss-cpu`)
- **LLM:** Groq Python SDK (`openai/gpt-oss-20b`)