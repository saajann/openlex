# OpenLex

An open, reproducible toolkit for Italian legal NLP.

> Status: early planning. Nothing is released yet. See [`PLAN.md`](PLAN.md) for the roadmap.

## What it will include

1. **Law database**: Italian laws from Normattiva (Akoma Ntoso XML) and existing open corpora, cleaned and normalised with metadata, published on Hugging Face.
2. **Knowledge graph**: laws, articles and annexes in Neo4j, linked by relations such as `cites`, `modifies` and `repeals`.
3. **ItalianLegalBench**: a benchmark for Italian legal reasoning, with a documented construction and validation process (working name).
4. **RAG pipeline** (optional): retrieval over the law corpus and graph, evaluated on the benchmark.
5. **Technical report**: method and results, written alongside the code.

## Original work vs reused work

OpenLex does not rebuild the legislation graph from scratch.

- **Reused**: the open Italian Legislation Knowledge Graph by Politecnico di Milano (DEIB), published on Zenodo under CC BY. It will be credited to its authors wherever it is used.
- **Original**: the Italian legal benchmark, the evaluated RAG pipeline, and possible extensions such as case law and a citation graph.

## Licence

Not chosen yet.
