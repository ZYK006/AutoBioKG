# AutoBioKG: Automating Biomedical Knowledge Graph Construction For Context-aware Scientific Inference

**AutoBioKG** is an end-to-end framework designed to construct **context-aware biomedical knowledge graphs (KGs)** from unstructured literature. Unlike traditional methods that extract static binary triplets, AutoBioKG utilizes a novel **Composite Triplet** schema to capture dynamic biological mechanisms, including environmental conditions and entity attributes.

Powered by a **self-evolving Open Information Extraction (OIE) model**, AutoBioKG surpasses state-of-the-art LLMs in zero-shot biomedical relation extraction and enables precise mechanistic inference for downstream tasks like Question Answering.

------

## 🚀 Key Features

- **🧬 Composite Triplet Representation:** Moves beyond flat `(Head, Relation, Tail)` to `(Subject: [Attribute], Relation: [Condition], Object: [Attribute])`, preserving critical context like cell lines, mutations (e.g., *EGFR [L858R]*), and experimental conditions (e.g., *under hypoxia*).
- **🔄 Self-Evolving Learning:** Implements a confidence-entropy synergistic filtering mechanism. The model iteratively refines itself using high-quality pseudo-labels generated from unlabeled text, improving generalization without human annotation.
- **📊 BioOpenIE Dataset:** The first open-domain biomedical IE dataset containing **5,129 composite triples** from 500 high-quality research papers, constructed via a multi-agent LLM pipeline.
- **🔗 Automated Knowledge Fusion:** Features a complete pipeline for entity normalization (UMLS/SapBERT) and dynamic relation alignment to construct queryable Neo4j graphs.
- **🤖 AutoBioKGAgent:** An agentic interface supporting the Model Context Protocol (MCP), allowing non-technical users to build and query KGs using natural language.

------

## 📈 Performance

AutoBioKG demonstrates robust generalization and reasoning capabilities across multiple benchmarks.

### 1. Zero-Shot Relation Extraction

Our self-evolved model significantly outperforms general-purpose LLMs on unseen relation schemas (DDI, ChemProt, BioRED).

| **Model**            | **DDI (F1)** | **ChemProt (F1)** | **BioRED (F1)** |
| -------------------- | ------------ | ----------------- | --------------- |
| GPT-4o               | 32.78%       | 30.90%            | 15.39%          |
| GPT-4o mini          | 26.65%       | 26.82%            | 13.99%          |
| LLaMA3.1-8B          | 32.74%       | 32.64%            | 18.11%          |
| Qwen3-8B (Thinking)  | 31.58%       | 28.38%            | 18.39%          |
| Qwen3-8B (Standard)  | 28.96%       | 30.22%            | 20.79%          |
| **AutoBioKG (Ours)** | **53.49%**   | **52.37%**        | **39.24%**      |

### 2. Biomedical Question Answering (BioASQ)

When used for Retrieval Augmented Generation (KG-RAG), AutoBioKG graphs provide superior context for answering complex questions compared to other automated KG construction methods (AutoKG, EDC).

- **Factoid Questions (Strict Accuracy):** **44.5%** (vs 36.5% for AutoKG)
- **Yes/No Questions (Macro F1):** **75.9%** (vs 60.9% for AutoKG)

------

## 🛠️ Methodology

### The Composite Triplet Schema

Biological interactions are dynamic. AutoBioKG captures this by structuring extractions as:

> **Text:** *"Under hypoxic conditions, PTPMeg2 dephosphorylates its downstream target STAT3 at the Tyr705 site."*

- **Traditional OIE:** `(PTPMeg2, dephosphorylates, STAT3)` ❌ *Loses context*
- **AutoBioKG:** `(PTPMeg2, dephosphorylates [Condition: hypoxic conditions], STAT3 [Attribute: Tyr705])` ✅ *Preserves mechanism*

### Pipeline Architecture

1. **Data Prep:** Multi-stage automated annotation to create BioOpenIE.
2. **Training:** Seed model training $\rightarrow$ Unlabeled text inference $\rightarrow$ Confidence & Entropy Filtering $\rightarrow$ Re-training (Self-evolution).
3. **Fusion:** Entity Normalization (UMLS) and Relation Alignment.
4. **Storage:** Automatic instantiation in Neo4j.

------

## Installation

*[Coming Soon: The code will be uploaded shortly]*

```
# Clone the repository
git clone https://github.com/ZYK006/AutoBioKG.git
cd AutoBioKG

# Install dependencies
pip install -r requirements.txt
```

## ⚡ Quick Start

### 1. Inference with Pre-trained Model

*[Coming Soon: The code will be uploaded shortly]*

### 2. Constructing the Graph

*(Instructions for running the Neo4j pipeline)*

------

## Data Availability

The **BioOpenIE** dataset and experimental data are available in the `data/` directory of this repository.

- `data/BioOpenIE_train.json`
- `data/BioOpenIE_test.json`

------

## Citation

If you find our work helpful, please cite our paper:

```
@article{zheng2026autobiokg,
  title={Automating Biomedical Knowledge Graph Construction For Context-aware Scientific Inference},
  author={Zheng, Yikai and Liu, Wanquan and Zeng, Bi and Feng, Yichun and Du, Xiawei and Zhou, Lu and Li, Yixue},
  journal={bioRxiv},
  year={2026},
  doi={https://doi.org/10.64898/2026.01.14.699420},
  url={https://www.biorxiv.org/content/10.64898/2026.01.14.699420v1}
}
```

