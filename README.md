# AutoBioKG: Automating Biomedical Knowledge Graph Construction For Context-aware Scientific Inference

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

| **Model**              |      **DDI (P / R / F1)** | **ChemProt (P / R / F1)** |   **BioRED (P / R / F1)** |
| ---------------------- | ------------------------: | ------------------------: | ------------------------: |
| Llama3.1-8B            |     0.294 / 0.619 / 0.398 |     0.291 / 0.505 / 0.369 |     0.181 / 0.304 / 0.227 |
| Qwen3-8B (no thinking) |     0.283 / 0.529 / 0.369 |     0.291 / 0.451 / 0.354 |     0.216 / 0.318 / 0.257 |
| Qwen3-8B (thinking)    |     0.360 / 0.503 / 0.420 |     0.323 / 0.370 / 0.345 |     0.256 / 0.248 / 0.252 |
| GPT-4o                 |     0.334 / 0.560 / 0.418 |     0.315 / 0.433 / 0.364 |     0.166 / 0.263 / 0.204 |
| GPT-4.1                |     0.298 / 0.585 / 0.395 |     0.287 / 0.489 / 0.362 |     0.142 / 0.230 / 0.176 |
| GPT-5 mini             |     0.234 / 0.520 / 0.323 |     0.229 / 0.400 / 0.292 |     0.116 / 0.198 / 0.146 |
| **AutoBioKG**          | 0.395 / 0.541 / **0.456** | 0.483 / 0.632 / **0.547** | 0.304 / 0.335 / **0.319** |

These are zero-shot relation-extraction results on the public evaluation datasets. The paper reports BioOpenIE performance in the self-training figure rather than in this numeric comparison table.

### 2. Biomedical Question Answering (BioASQ)

All graph variants use the same downstream KG-RAG protocol. The values below are from the complete 784-question evaluation used to generate the quantitative comparison figure.

#### Yes/No

| **Graph**     | **Accuracy** | **Macro-F1** | **F1 Yes** | **F1 No** |
| ------------- | -----------: | -----------: | ---------: | --------: |
| AutoKG        |        0.385 |        0.384 |      0.363 |     0.406 |
| EDC           |        0.765 |        0.733 |      0.825 |     0.641 |
| iText2KG      |        0.540 |        0.533 |      0.589 |     0.477 |
| **AutoBioKG** |    **0.870** |    **0.827** |  **0.913** | **0.740** |

#### Factoid

| **Graph**     | **Strict Accuracy** | **Lenient Accuracy** |
| ------------- | ------------------: | -------------------: |
| AutoKG        |               0.250 |                0.250 |
| EDC           |               0.290 |                0.300 |
| iText2KG      |               0.220 |                0.240 |
| **AutoBioKG** |           **0.330** |            **0.380** |

#### List

| **Graph**     | **Mean Precision** | **Recall** | **F-measure** |
| ------------- | -----------------: | ---------: | ------------: |
| AutoKG        |              0.120 |      0.116 |         0.111 |
| EDC           |              0.260 |      0.175 |         0.184 |
| iText2KG      |              0.216 |      0.159 |         0.165 |
| **AutoBioKG** |          **0.427** |  **0.331** |     **0.341** |


The evaluation contains 784 BioASQ questions: 184 list, 200 yes/no, 200 factoid, and 200 summary questions. Values are shown as fractions rather than percentages.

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
pip install -r requirements/kg-rag.txt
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

### 1. Inference with Pre-trained Model

*[Coming Soon: The code will be uploaded shortly]*

### 2. Constructing the Graph

```bash
export AUTOBIOKG_DETAILS_FILE=/path/to/autobiokg_details.json
bash scripts/run_autobiokg_graph.sh audit10
bash scripts/run_autobiokg_graph.sh build
```

The graph-construction protocol is described in
[`docs/graph_construction.md`](docs/graph_construction.md).

### 3. Baseline Construction

```bash
bash scripts/run_autokg_build.sh validate
bash scripts/run_edc_build.sh validate
bash scripts/run_itext2kg_build.sh build
```

The shared comparison protocol is described in
[`docs/benchmark_protocol.md`](docs/benchmark_protocol.md).

## Data Availability

The BioOpenIE dataset, self-training scripts, trained checkpoints, and generated graph artifacts are being prepared for release.

*[Coming Soon: The code will be uploaded shortly]*

## Citation

If you find our work helpful, please cite our paper:

```bibtex
@article{zheng2026autobiokg,
  title={Automating Biomedical Knowledge Graph Construction For Context-aware Scientific Inference},
  author={Zheng, Yikai and Liu, Wanquan and Zeng, Bi and Feng, Yichun and Du, Xiawei and Zhou, Lu and Li, Yixue},
  journal={bioRxiv},
  year={2026},
  doi={https://doi.org/10.64898/2026.01.14.699420},
  url={https://www.biorxiv.org/content/10.64898/2026.01.14.699420v1}
}
```
