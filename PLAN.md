# OpenLex — Project Plan

## Overview

OpenLex is an open, reproducible toolkit for Italian legal NLP:

1. A **database of Italian laws**
2. A **knowledge graph** of the legislation (Neo4j)
3. **ItalianLegalBench**, a benchmark for evaluating models on Italian legal reasoning
4. An optional **RAG pipeline**, evaluated on the benchmark
5. A **technical report** describing the method and results

## Components

### 1. Law database
- Sources: Normattiva (Akoma Ntoso XML) and existing open corpora.
- Clean and normalise articles, with metadata (law, article, date, status).
- Publish the dataset on **Hugging Face**.

### 2. Knowledge graph (Neo4j)
- Nodes: laws, articles, annexes (later: case law).
- Relations: `cites`, `modifies`, `repeals`, (later) `interprets`.
- Queried with Cypher (e.g. follow citations N hops out from an article).
- Graph visualisations for the README and demo.
- If needed, prototype with NetworkX or a Postgres relations table first; Neo4j is the intended target.

### 3. ItalianLegalBench
- Questions on Italian legal reasoning, with a documented construction and validation process.
- Compare several models on Italian legal text.
- Naming check: no standard benchmark called "ItalianLegalBench" was found, but **LegalITA** exists and covers evaluation on Italian case law. Review it and differentiate.

### 4. RAG (optional)
- Retrieval-augmented generation over the law corpus / graph.
- Evaluated on the benchmark.
- Pipeline code on **GitHub**.

### 5. Technical report
- Write it alongside development, not at the end.
- Structure: problem, related work, benchmark construction, model experiments, limitations.
- Possible venues: arXiv (first-time authors usually need an endorsement), NLLP workshop, CLiC-it (check deadlines).

## Related work

To re-verify before citing.

- **Italian Legislation Knowledge Graph** (Politecnico di Milano, DEIB; Colombo, Invernici, Ceri et al.)
  - Built from Normattiva Akoma Ntoso into Neo4j: laws, articles, annexes; relations such as cites / modifies / repeals; BERT and Mistral 7B used for topic classification and title completion.
  - Dataset on **Zenodo**, CC BY: a small version (~850 MB) and a full Cypher dump (~26 GB), frozen at 31 Dec 2024.
  - The paper is open access, no-derivatives licence.
  - No public pipeline code found (GitHub not searched exhaustively).
- **LegisRatio**: commercial platform (legislation and case law, GraphRAG). Reference only.
- **LegalITA**: open benchmark on Italian case-law reasoning.
- Other resources: Normattiva Markdown corpus, Italian legal corpora on Hugging Face, a semi-synthetic Civil Code retrieval dataset, ProLiFIC (Italian legislative process).
- International references: LegalBench, LexGLUE, MultiLegalPile.

## Positioning

- Do not rebuild the legislation graph from scratch: reuse the open Zenodo graph and cite the authors.
- Differentiate on the **Italian benchmark**, the **evaluated RAG**, and possibly **case law / citation graph**.
- State clearly in the README what is original and what comes from existing work.

## Suggested phases

1. **Setup**: repo, README, licences, load the Zenodo graph into Neo4j.
2. **Explore**: Cypher queries, first visualisations, data quality checks.
3. **Benchmark v0**: small validated question set, first model comparison.
4. **RAG v0**: simple retrieval over laws, evaluation on the benchmark.
5. **Release**: dataset on Hugging Face, code on GitHub, demo video.
6. **Write-up**: technical report.

## Metrics to track

- Laws / articles processed
- Nodes and relations in the graph
- Benchmark size and validation method
- RAG results on the benchmark

## Open questions

- Licence implications of reusing the Zenodo graph (CC BY: attribution required).
- Whether the Polimi pipeline code is public.
- Final benchmark name, given LegalITA.
- arXiv endorsement path.