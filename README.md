# RAG from Scratch: Regulatory Guidance Q&A

A retrieval-augmented generation (RAG) pipeline built step by step, without a framework,
to answer questions over public FDA and ICH regulatory guidance documents with cited sources.
The goal is to learn how each stage works, and to measure what each change does.

## What it does

Ask a question such as *"What factors should sponsors consider when determining the extent
of monitoring under ICH E6(R3)?"* and get an answer where every claim cites a numbered
source passage, with document, version status and page.

## Pipeline

1. **Corpus.** 27 public guidance PDFs (ICH E6, E8, E9, Q9; FDA guidance on informed consent,
   decentralized trials, data integrity, software validation, AI and more), downloaded from a
   manifest that records each document's status (final, draft, superseded) and issue date.
2. **Ingestion.** PyMuPDF text extraction, removal of repeated FDA boilerplate, overlapping
   chunks with page numbers. Duplicate publications of the same guideline are excluded.
3. **Embedding.** OpenAI `text-embedding-3-small`, stored in ChromaDB.
4. **Query decomposition.** An LLM splits broad questions into focused sub-queries; narrow
   ones are left as they are. The original question is always searched too.
5. **Retrieval and selection.** One vector search per query, merged round-robin so every
   sub-topic is represented, with near-duplicate passages removed.
6. **Grounded answer.** `gpt-4.1-mini` answers only from the numbered passages, cites `[n]`
   after each claim, and prefers final over draft or superseded documents.
   Citations to non-existent sources are flagged.

## Evaluation

- **Golden set.** 33 questions (28 answerable, 5 deliberately outside the corpus), generated
  from specific passages and reviewed by hand against the source text.
- **Metrics.** Retrieval hit rate (a text-based check of whether the evidence was retrieved),
  RAGAS faithfulness and context recall, and correct "not in the documents" answers.
- Every run is logged, so configurations can be compared side by side.

## Roadmap

- [ ] Hybrid search (BM25 + vector)
- [ ] Cross-encoder reranking
- [ ] Chunk size and top-k experiments, with recorded score changes

## Quick start

    python -m venv .venv && source .venv/bin/activate
    pip install chromadb openai pymupdf python-dotenv "ragas==0.4.4"
    echo "OPENAI_API_KEY=sk-..." > .env

    python download_corpus.py --out corpus   # fetch the PDFs listed in manifest.csv
    python ingest.py                         # extract and chunk
    python embed.py                          # embed into ChromaDB
    python rag.py "your question" --trace    # ask, showing each pipeline stage
    python evaluate.py --label baseline      # score on the golden set

## Notes

Source documents are not included in this repository; `download_corpus.py` fetches them
from FDA, ICH, EMA and PMDA. This is a learning project, not regulatory advice.
