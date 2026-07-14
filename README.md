# AI-Agent-RAG-Built-in-n8n
An AI agent that answers questions about uploaded documents (starting with a resume) using Retrieval-Augmented Generation. Ask it something covered in the source document and it answers accurately with context; ask it something outside that scope and it says so instead of guessing.

Demo: https://youtu.be/OyE6EcST6QE?si=4N6GVANBQOF04CY4

Stack: n8n · Supabase (Postgres + pgvector) · Google Gemini (chat + embeddings)

## Why RAG instead of just prompting an LLM directly

An LLM on its own only knows what it was trained on — it has no access to a specific person's resume, a company's internal docs, or anything private/current. RAG solves this by retrieving the most relevant pieces of a document at question time and handing them to the LLM as context, so the model answers from real source material instead of guessing from memory.

## Architecture

The system is two independent n8n workflows sharing one Supabase database:

### 1. Ingestion pipeline (run once per document)

```
Form Trigger (file upload)
  → Switch (route by file type: pdf / txt / md)
  → Extract from File (per type)
  → Recursive Character Text Splitter (800 chars, 100 overlap)
  → Supabase Vector Store — Add documents
       ↳ Embeddings (Gemini, 768-dim)
```

Each document is split into overlapping chunks (so no idea gets cut in half across a boundary), each chunk is converted into a 768-dimensional embedding vector, and stored in a Postgres table with `pgvector` alongside the raw text and metadata.

### 2. Query pipeline (the live agent)

```
Chat Trigger
  → AI Agent (Gemini)
       ↳ Chat Model: Gemini
       ↳ Memory: buffer (multi-turn conversation)
       ↳ Tool: Supabase Vector Store — Retrieve documents
            ↳ Embeddings (Gemini, 768-dim)
```

The Agent decides on its own when to call the retrieval tool based on the question. The tool embeds the question, runs a cosine-similarity search (`match_documents` SQL function) against the stored chunks, and returns the top matches. The Agent answers using only that retrieved context — the system prompt explicitly instructs it to say "I don't know" rather than fabricate an answer when the context doesn't cover the question.

## What this demonstrates

- Vector embeddings and similarity search (pgvector, cosine distance)
- Chunking strategy and why naive fixed-length splitting hurts retrieval quality
- Agentic tool use (the LLM decides when to retrieve, not a fixed pipeline)
- Grounded generation with an explicit hallucination guardrail
- A real, runnable system — not just a diagram

## What I'd improve with more time

- **Re-ranking**: currently returns the top-N by raw cosine similarity; a re-ranking step (e.g. cross-encoder) would improve precision when documents are longer or more numerous.
- **Hybrid search**: combining vector similarity with keyword/full-text search would catch exact-term queries (e.g. specific tool names) that embeddings alone sometimes miss.
- **Evaluation set**: a small fixed set of question/answer pairs to measure retrieval accuracy over time as documents are added, instead of spot-checking manually.

## Running it yourself

1. Set up a Supabase project, enable the `pgvector` extension, and run the SQL in `/sql/setup.sql` (table + `match_documents` function).
2. Import `ingestion-workflow.json` and `query-workflow.json` into n8n.
3. Add your Supabase and Google Gemini credentials.
4. Run the ingestion workflow against a test document, then open the query workflow's chat to ask questions.
