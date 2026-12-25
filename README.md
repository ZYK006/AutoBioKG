# AutoBioKG: Automating Biomedical Knowledge Graph Construction for Context-Aware Scientific Inference

**AutoBioKG** is an end-to-end framework for constructing **context-aware biomedical knowledge graphs (KGs)** from unstructured literature. Unlike traditional methods that extract static binary triplets, AutoBioKG uses a **Composite Triplet** schema to preserve biological conditions and entity attributes.

Powered by a **self-training model**, AutoBioKG improves biomedical relation extraction and supports context-aware inference for downstream question answering.

------

## Key Features

- **Composite Triplet Representation:** Moves beyond flat `(Head, Relation, Tail)` to `(Subject: [Attribute], Relation: [Condition], Object: [Attribute])`, preserving cell lines, mutations (e.g., *EGFR [L858R]*), and experimental conditions (e.g., *under hypoxia*).
- **Self-Training:** Processes unlabeled biomedical documents with two model configurations, merges their verified composite triples, and uses the resulting pseudo-labels to retrain the final extraction model.
- **Biomedical Knowledge Fusion:** Supports entity normalization using UMLS, preferred names, aliases, semantic types, and SapBERT representations, together with relation alignment.
- **Queryable Knowledge Graphs:** Stores composite relations in Neo4j for context-aware retrieval and BioASQ question answering.

------

## Performance

### 1. Biomedical Relation Extraction

We evaluated zero-shot extraction directly against the reference triples in each document, before knowledge fusion. The revised evaluation uses BioLORD-2023 to align entities and compare complete triples. The cosine similarity thresholds were 0.75 for entity alignment and 0.60 for complete triples.

| Model                   |          DDI (P / R / F1) |     ChemProt (P / R / F1) |       BioRED (P / R / F1) |
| ----------------------- | ------------------------: | ------------------------: | ------------------------: |
| Llama 3.1-8B            |     0.294 / 0.592 / 0.393 |     0.167 / 0.308 / 0.217 |     0.200 / 0.314 / 0.244 |
| Qwen3-8B (non-thinking) |     0.306 / 0.564 / 0.397 |     0.176 / 0.291 / 0.220 |     0.217 / 0.309 / 0.255 |
| Qwen3-8B (thinking)     |     0.372 / 0.536 / 0.439 |     0.204 / 0.255 / 0.227 |     0.264 / 0.249 / 0.256 |
| GPT-4o                  |     0.344 / 0.585 / 0.433 |     0.199 / 0.308 / 0.242 |     0.185 / 0.281 / 0.224 |
| GPT-4.1                 |     0.336 / 0.634 / 0.440 |     0.199 / 0.386 / 0.262 |     0.208 / 0.323 / 0.253 |
| **AutoBioKG**           | 0.415 / 0.511 / **0.458** | 0.297 / 0.317 / **0.306** | 0.393 / 0.309 / **0.346** |

P and R denote precision and recall. AutoBioKG achieved the highest F1 on all three benchmarks.

### 2. Biomedical Question Answering (BioASQ)

Each method built one shared graph from the same BioASQ snippets pooled across 784 evaluation questions.

All four graphs were queried with the same question entities and KG-RAG settings. GPT-4o-mini extracted the question entities and generated answers using only the retrieved graph context. 

#### Yes/No

| Graph         |   Accuracy |   Macro-F1 |     F1 Yes |      F1 No |
| ------------- | ---------: | ---------: | ---------: | ---------: |
| AutoKG        |     0.3450 |     0.3067 |     0.4696 |     0.1438 |
| EDC           |     0.7950 |     0.7444 |     0.8581 |     0.6306 |
| iText2KG      |     0.5150 |     0.4721 |     0.6226 |     0.3217 |
| **AutoBioKG** | **0.8600** | **0.8053** | **0.9085** | **0.7021** |

#### Factoid

| Graph         | Strict accuracy | Lenient accuracy |
| ------------- | --------------: | ---------------: |
| AutoKG        |          0.0550 |           0.0550 |
| EDC           |          0.3400 |           0.3600 |
| iText2KG      |          0.1600 |           0.1700 |
| **AutoBioKG** |      **0.3800** |       **0.4550** |

#### List

| Graph         | Mean precision | Mean recall |    Mean F1 |
| ------------- | -------------: | ----------: | ---------: |
| AutoKG        |         0.1706 |      0.1402 |     0.1460 |
| EDC           |     **0.3797** |      0.2485 |     0.2804 |
| iText2KG      |         0.2672 |      0.2149 |     0.2199 |
| **AutoBioKG** |         0.3781 |  **0.3074** | **0.3149** |

#### Summary

| Graph         | ROUGE-2 recall | ROUGE-2 F1 | ROUGE-SU4 recall | ROUGE-SU4 F1 |
| ------------- | -------------: | ---------: | ---------------: | -----------: |
| AutoKG        |         0.0762 |     0.0552 |           0.0680 |       0.0509 |
| EDC           |     **0.1611** | **0.1339** |       **0.1594** |   **0.1325** |
| iText2KG      |         0.0679 |     0.0575 |           0.0700 |       0.0604 |
| **AutoBioKG** |         0.1518 |     0.1235 |           0.1532 |       0.1249 |

------

## Methodology

### The Composite Triplet Schema

Biological interactions are dynamic. AutoBioKG captures this by structuring extractions as:

> **Text:** *"Under hypoxic conditions, PTPMeg2 dephosphorylates its downstream target STAT3 at the Tyr705 site."*

- **Traditional OIE:** `(PTPMeg2, dephosphorylates, STAT3)`
- **AutoBioKG:** `(PTPMeg2, dephosphorylates [Condition: hypoxic conditions], STAT3 [Attribute: Tyr705])`

### Pipeline Architecture

1. **Data Preparation:** Automated annotation and composite-triplet extraction.
2. **Self-Training:** Seed model inference, verified pseudo-label generation under two model configurations, and final retraining with the merged pseudo-labels.
3. **Fusion:** Entity normalization and relation alignment.
4. **Storage:** Automatic instantiation in Neo4j.
5. **Inference:** Context-aware retrieval and BioASQ question answering with KG-RAG.

------

## Installation

```bash
git clone https://github.com/ZYK006/AutoBioKG.git
cd AutoBioKG
pip install -r requirements/kg-rag.txt -r requirements/graph-construction.txt
```

The original AutoKG, EDC, and iText2KG repositories should be obtained from their official sources and placed under `external/`.

Set the required environment variables:

```bash
export OPENAI_API_KEY=...
export OPENAI_BASE_URL=https://your-openai-compatible-endpoint/v1
export OPENAI_MODEL=gpt-4o-mini
export NEO4J_URI=bolt://localhost:7687
export NEO4J_USERNAME=neo4j
export NEO4J_PASSWORD=...
export ENTITY_EMBEDDING_MODEL_PATH=/path/to/SapBERT-from-PubMedBERT-fulltext
export RELATION_EMBEDDING_MODEL_PATH=/path/to/bge-m3
```

## Quick Start

### 1. Constructing the Graph

```bash
export AUTOBIOKG_DETAILS_FILE=/path/to/autobiokg_details.json
bash scripts/run_autobiokg_graph.sh audit10
bash scripts/run_autobiokg_graph.sh build
```

The graph-construction protocol is described in
[`docs/graph_construction.md`](docs/graph_construction.md).

### 2. Baseline Construction

```bash
bash scripts/run_autokg_build.sh validate
bash scripts/run_edc_build.sh validate
bash scripts/run_itext2kg_build.sh build
```

The shared comparison protocol is described in
[`docs/benchmark_protocol.md`](docs/benchmark_protocol.md).

## Data Availability

The BioOpenIE dataset, self-training scripts, trained checkpoints, and generated graph artifacts are being prepared for release.
