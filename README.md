# Dynamic Knowledge Base Chatbot (Retrieval)

A local question-answering bot that answers only from sources you give it: a text file, PDFs and web pages. It embeds the content, stores it in a FAISS vector index and returns the passage that best matches each question, with its source and a similarity score. If nothing is similar enough, it says it doesn't know.

This is the **retrieval half of a RAG system**: there is no LLM generation step yet, so answers are passages from the sources, not newly written text. Everything runs locally with open-source models and needs no API key.

## Problem

General chatbots can't answer from a private or newly added set of documents, and they may produce answers with no traceable source. The goal here was a question-answering tool whose every answer points back to a specific source, and whose knowledge base can be extended by dropping in new files or URLs without training anything.

## Architecture

```mermaid
flowchart LR
    subgraph Ingestion [ingest.py]
        T[data/sample.txt] --> C[Sentence chunking<br/>3 sentences per chunk]
        P[PDFs in sources/] --> C
        U[URLs in data/urls.txt] --> L[url_loader.py<br/>fetch, clean, cache]
        L --> C
        C --> E[all-MiniLM-L6-v2<br/>384-d embeddings, L2-normalised]
        E --> F[(FAISS IndexFlatIP<br/>+ chunks.pkl)]
    end
    subgraph Query [chatbot.py]
        Q[Question] --> QE[Embed question]
        QE --> S[Top-3 search]
        F --> S
        S --> D{Best score >= 0.45?}
        D -- yes --> A[Best passage + source + score]
        D -- no --> N["I don't know (not in my sources)"]
    end
    SCH[scheduler.py<br/>every 24 h] -. re-runs .-> Ingestion
```

## Features (as implemented)

- Ingests a text file, every PDF in `sources/` (via `pypdf`) and every URL listed in `data/urls.txt`.
- Web pages are cleaned with BeautifulSoup. Wikipedia pages get a dedicated parser that removes citation markers, maths markup and everything from the References section onward.
- Fetched pages are cached in `data/url_cache/`, so rebuilding works offline.
- Cosine-similarity search (normalised vectors with an inner-product FAISS index).
- Each answer shows its source and similarity score, plus other matching chunks above the threshold.
- Questions scoring below `0.45` get "I don't know (not in my sources)" instead of a weak match.
- `scheduler.py` rebuilds the index every 24 hours and logs each run to `last_updated.txt`.

## Tech stack

Python 3.10+, sentence-transformers (`all-MiniLM-L6-v2`), FAISS, NumPy, pypdf, requests, BeautifulSoup4 + lxml, schedule.

## Project structure

```text
dynamic-rag-chatbot-knowledge-base/
├── ingest.py        # load sources, chunk, embed, build and save the FAISS index
├── chatbot.py       # interactive question loop over the saved index
├── url_loader.py    # fetch, clean and cache web pages
├── scheduler.py     # re-run ingest.py every 24 hours
├── data/
│   ├── sample.txt   # local knowledge file
│   └── urls.txt     # one URL per line (# for comments)
├── sources/         # put PDF files here
├── docs/            # architecture, setup, usage, evaluation, limitations
├── screenshots/
└── requirements.txt
```

`vector_db/` and `data/url_cache/` are generated at run time and git-ignored.

## Setup

```bash
git clone https://github.com/aabhachaudhari/dynamic-rag-chatbot-knowledge-base.git
cd dynamic-rag-chatbot-knowledge-base
python -m venv venv
# Windows: venv\Scripts\activate    macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

No environment variables or API keys are needed. The first run downloads the embedding model (about 90 MB) from Hugging Face.

## Run

```bash
python ingest.py      # build the index from your sources
python chatbot.py     # ask questions; type quit to exit
python scheduler.py   # optional: keep running to rebuild every 24 hours
```

To add knowledge, edit `data/sample.txt`, drop PDFs into `sources/` or add URLs to `data/urls.txt`, then run `python ingest.py` again.

## Sample session

```text
  You: What is Python?
  Q: What is Python?
  A: Python is a high-level, general-purpose programming language...
  📄 Source : en.wikipedia.org
  📊 Confidence : 0.84

  You: What is the recipe for pizza?
  A: I don't know (not in my sources).
```

Scores depend on your sources. A manual test log is in [docs/evaluation.md](docs/evaluation.md).

## Screenshots

![Screenshot 1](screenshots/screenshot1.png)
![Screenshot 2](screenshots/screenshot2.png)

## Limitations

- No generation step: answers are stored passages, so the bot can't summarise or combine information from several sources.
- Chunking splits on `". "`, which breaks on abbreviations and decimals, and chunks don't overlap.
- Every rebuild re-embeds everything; there is no incremental update.
- A scheduled rebuild reuses cached web pages, so changed pages are only picked up after `data/url_cache/` is deleted.
- No conversation memory and no automated tests. The `0.45` threshold was set by hand.

More detail in [docs/limitations.md](docs/limitations.md).

## Future improvements

- Add an LLM that writes an answer from the top chunks and cites them (completing the RAG loop).
- Cache expiry for URLs and incremental indexing.
- An automated evaluation script with a fixed question set.
- Unit tests for chunking and HTML cleaning.
