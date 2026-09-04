# KambaNexus_Project

AI-Assisted Integration of Language and Cultural Knowledge for Under-Resourced Languages

# KambaNexus_Project

## AI-Assisted Integration of Language and Cultural Knowledge for Under-Resourced Languages

**KambaNexus — Connecting Language, Culture, and Evidence with AI**

### Research Title

**AI-Assisted Integration of Language and Cultural Knowledge for Under-Resourced Languages: A Kambaatissa Case Study**

---

## 1. Project Overview

KambaNexus is an AI-assisted research project focused on integrating **Kambaatissa language and cultural knowledge** from multiple textual resources.

The project investigates how structured knowledge representation, semantic retrieval, relationships between resources, and evidence-aware retrieval can improve access to information for an under-resourced language.

The current MVP focuses on **text-based resources** such as:

- Kambaatissa lexical/word resources
- Cultural stories and folktales
- Proverbs and traditional knowledge
- English and Amharic meanings/translations where available

---

## 2. Problem

Kambaatissa language and cultural information exists across different resources, including dictionaries, cultural texts, proverbs, stories, and linguistic materials.

However, these resources are not necessarily integrated into a unified knowledge structure that allows users to retrieve information across resource types while maintaining evidence and provenance.

KambaNexus addresses this **integration and evidence-access gap** rather than claiming that previous Kambaatissa research or AI work does not exist.

---

## 3. Proposed Solution

KambaNexus organizes information into a **Nexus Knowledge Layer** and combines:

```text
Kambaatissa Resources
        ↓
Data Preparation
        ↓
Nexus Knowledge Layer
        ↓
Semantic Retrieval
        ↓
Resource / Relationship / Evidence Awareness
        ↓
Cross-Resource Nexus Retrieval
        ↓
Evidence-Grounded RAG
        ↓
User Answer
```

The system is designed to connect language information with cultural information and supporting evidence.

---

## 4. Nexus Knowledge Layer

The current Knowledge Layer contains **42 records**:

| Resource Type  | Records |
| -------------- | ------: |
| Word           |      15 |
| Cultural Story |       3 |
| Proverb        |      24 |
| **Total**      |  **42** |

The Knowledge Layer currently contains fields including:

- Knowledge_ID
- Resource_ID
- Entity
- Relation
- Content
- Amharic_Content
- English_Content
- Language
- Resource_Type
- Source
- Provenance
- Permission_Status
- Evidence_Location

Current relationship types include:

- `HAS_MEANING`
- `DESCRIBES`

A verified cross-resource relationship has also been created:

```text
ciila
   │
   └── USED_IN ──→ Lamita Amaakkataa Lamessa Ciillataa
```

This relationship is supported by an occurrence of `ciila` in the story text.

---

## 5. Retrieval Experiments

Several retrieval approaches have been implemented and compared.

| Method                       | Mean Precision@5 |
| ---------------------------- | ---------------: |
| Keyword Baseline             |           16.67% |
| Semantic Retrieval           |           12.00% |
| Resource-Aware Retrieval     |           20.00% |
| Relationship-Aware Retrieval |           20.00% |
| Evidence-Aware Retrieval     |           20.00% |
| Nexus Hybrid Retrieval       |           20.00% |

These are **initial experimental results on a small evaluation set** and should not be interpreted as general performance claims.

### Important Finding

Resource-aware retrieval improved Mean Precision@5 from **12.00% to 20.00%** on the current five-query comparison.

In a proof-of-concept Nexus Hybrid test for:

> "What cultural story contains ciila?"

semantic retrieval did not return `STORY_003` in the Top-5, while Nexus Hybrid retrieval ranked `STORY_003` first using the verified relationship.

---

## 6. Current Research Status

### Completed

- [x] Initial data inspection
- [x] Data preparation
- [x] Nexus Knowledge Layer construction
- [x] Keyword retrieval baseline
- [x] Semantic retrieval baseline
- [x] Resource-aware retrieval
- [x] Relationship-aware retrieval
- [x] Evidence-aware retrieval
- [x] Cross-resource relationship discovery
- [x] Relationship verification
- [x] NetworkX Nexus graph
- [x] Nexus Hybrid retrieval proof of concept
- [x] Retrieval experiment summary
- [x] Research documentation
- [x] Research log update

### Next Development Stage

- [ ] Retrieval-Augmented Generation (RAG)
- [ ] Evidence-grounded answer generation
- [ ] End-to-end KambaNexus pipeline
- [ ] Simple user interface
- [ ] Final evaluation
- [ ] Final documentation
- [ ] Research presentation

---

## 7. Repository Structure

```text
KambaNexus_Project/
│
├── data/
│   ├── kaamboo story2.xlsx
│   ├── kambaatissa proverb.xlsx
│   ├── words2.xlsx
│   ├── KambaNexus_Knowledge_Layer.csv
│   ├── KambaNexus_Knowledge_Layer.xlsx
│   ├── KambaNexus_Verified_Relationships.csv
│   ├── KambaNexus_Retrieval_Experiment_Summary.csv
│   └── KambaNexus_Notebook05_Results.json
│
├── documentation/
│   ├── 03_Keyword_Baseline.md
│   ├── 04_Semantic_Retrieval_Baseline.md
│   ├── 05_Relationship_Evidence_Retrieval.md
│   └── Research_Log.md
│
├── notebooks/
│   ├── 01_data_inspection.ipynb
│   ├── 02_knowledge_layer.ipynb
│   ├── 03_keyword_baseline.ipynb
│   ├── 04_semantic_retrieval.ipynb
│   └── 05_relationship_and_evidence_retrieval.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

> Note: Some source and generated data files may be excluded from Git tracking until their permissions and redistribution status are verified.

---

## 8. Research Principle

The project follows the workflow:

**Do → Test → Document → Commit → Next**

Each major development stage is tested, documented, and preserved before moving to the next stage.

---

## 9. Project Direction

The long-term goal is to develop a reusable approach for integrating **language, cultural knowledge, and evidence** for Kambaatissa and potentially other under-resourced Ethiopian and African languages.

The current MVP is intentionally limited to a manageable text-centered scope so that the core retrieval and knowledge-integration approach can be evaluated rigorously.
