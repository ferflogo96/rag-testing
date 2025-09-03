# Local Multimodal RAG — Ollama + ChromaDB + Docling/Fitz

## Description

A fully local, modular RAG that supports multimodal (text + images), swappable free models, simple and RAPTOR retrieval, and rich config controls.


## Features

* LLM via Ollama (free & local) with adjustable temperature, max tokens, time-to-live, system prompts and predefined behavior profiles.

* Multimodal: routes image questions to a VLM in Ollama (e.g., llava, moondream, llava-phi3).

* Free embeddings:

    * Text: nomic-ai/nomic-embed-text-v1.5 or BAAI/bge-m3 (configurable)

    * Image: clip-ViT-B-32 (SentenceTransformers)

* Retrievers: Simple (vector similarity) or RAPTOR (recursive summaries).

* Local Vector DB: ChromaDB (persistent on disk).

* Ingestion: Docling for smart parsing + PyMuPDF (fitz) to extract page images/coords when needed.

* Configurable retrieval: chunk size/overlap, prompt builder, contextualized chunk summaries via LLM.

* Upload files (PDF, PPTX, DOCX, MD, TXT, images). Extract text + images, chunk & embed.

* Chatbot over your ChromaDB (text + images). Shows metadata (source doc, page, chunk id, coords).

* Modular: swap LLMs, embedders, and vector DBs via a clean interface.

## Folder Structure

```bash
multimodal_rag/
├─ app.py                   # Streamlit UI
├─ requirements.txt
├─ .env.sample
├─ config.py                # Global config & profiles
├─ core/
│ ├─ types.py               # Typed dicts & dataclasses
│ ├─ utils.py               # Helpers (hashing, chunking, images)
│ ├─ prompts.py             # Prompt builder templates
│ └─ router.py              # LLM/VLM routing
├─ llm/
│ └─ ollama_client.py       # Ollama text & vision client
├─ embeddings/
│ ├─ text_embeddings.py     # SentenceTransformers text
│ └─ image_embeddings.py    # SentenceTransformers image
├─ ingest/
│ ├─ docling_ingestor.py    # Docling pipeline
│ └─ fitz_ingestor.py       # PyMuPDF fallback & images
├─ vectordb/
│ └─ chroma_store.py        # ChromaDB wrapper
├─ retrievers/
│ ├─ simple_retriever.py    # Vanilla vector search
│ └─ raptor_retriever.py    # RAPTOR (hierarchical summaries)
└─ rag/
└─ pipeline.py              # Orchestration & QA combineV
```
# Local Multimodal RAG — Ollama + ChromaDB + Docling/Fitz

A fully local, modular RAG that supports **multimodal (text + images)**, swappable **free** models, **simple** and **RAPTOR** retrieval, and rich **config controls**.

---

## Features

* **LLM via Ollama (free & local)** with adjustable **temperature**, **max tokens**, **time-to-live**, **system prompts** and **predefined behavior profiles**.
* **Multimodal**: routes image questions to a VLM in Ollama (e.g., `llava`, `moondream`, `llava-phi3`).
* **Free embeddings**:

  * Text: `nomic-ai/nomic-embed-text-v1.5` or `BAAI/bge-m3` (configurable)
  * Image: `clip-ViT-B-32` (SentenceTransformers)
* **Retrievers**: Simple (vector similarity) or **RAPTOR** (recursive summaries).
* **Local Vector DB**: **ChromaDB** (persistent on disk).
* **Ingestion**: **Docling** for smart parsing + **PyMuPDF (fitz)** to extract page images/coords when needed.
* **Configurable retrieval**: chunk size/overlap, prompt builder, contextualized chunk summaries via LLM.
* **Upload files** (PDF, PPTX, DOCX, MD, TXT, images). Extract text + images, chunk & embed.
* **Chatbot** over your ChromaDB (text + images). Shows **metadata** (source doc, page, chunk id, coords).
* **Modular**: swap LLMs, embedders, and vector DBs via a clean interface.

---

## Repo Layout

```
multimodal_rag/
├─ app.py                      # Streamlit UI
├─ requirements.txt
├─ .env.sample
├─ config.py                   # Global config & profiles
├─ core/
│  ├─ types.py                 # Typed dicts & dataclasses
│  ├─ utils.py                 # Helpers (hashing, chunking, images)
│  ├─ prompts.py               # Prompt builder templates
│  └─ router.py                # LLM/VLM routing
├─ llm/
│  └─ ollama_client.py         # Ollama text & vision client
├─ embeddings/
│  ├─ text_embeddings.py       # SentenceTransformers text
│  └─ image_embeddings.py      # SentenceTransformers image
├─ ingest/
│  ├─ docling_ingestor.py      # Docling pipeline
│  └─ fitz_ingestor.py         # PyMuPDF fallback & images
├─ vectordb/
│  └─ chroma_store.py          # ChromaDB wrapper
├─ retrievers/
│  ├─ simple_retriever.py      # Vanilla vector search
│  └─ raptor_retriever.py      # RAPTOR (hierarchical summaries)
└─ rag/
   └─ pipeline.py              # Orchestration & QA combine
```

---

## Quickstart

1. **Install & run Ollama** then pull a text LLM and a VLM:

```bash
ollama pull llama3:8b     # or llama3.1:latest (text)
ollama pull llava:13b     # or moondream, llava-phi3 (vision)
```

2. **Create and activate venv**, then install Python deps:

```bash
python -m venv .venv
source .venv/bin/activate  # (Windows: .venv\Scripts\activate)
pip install -r requirements.txt
```

3. **Configure** (optional): copy `.env.sample` to `.env` and tweak defaults.

4. **Run UI**:

```bash
streamlit run app.py
```

> The app opens with tabs to **Upload & Index**, **Chat**, **Settings**, and **DB Browser**.

---

## requirements.txt

```txt
streamlit==1.37.1
pydantic==2.8.2
python-dotenv==1.0.1
ollama==0.3.2
sentence-transformers==3.0.1
chromadb==0.5.5
numpy==1.26.4
scikit-learn==1.5.1
pillow==10.4.0
pymupdf==1.24.9
docling==2.5.0
regex==2024.7.24
rapidfuzz==3.9.6
```
