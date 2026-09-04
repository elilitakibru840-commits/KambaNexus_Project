# KambaNexus — Relationship, Evidence, and Nexus Retrieval

## 1. Overview

KambaNexus is an AI-assisted framework for integrating language and cultural knowledge for under-resourced languages, using Kambaatissa as the case study.

The purpose of this stage is to move beyond independent keyword and semantic retrieval by introducing:

- resource-aware retrieval,
- relationship-aware retrieval,
- evidence-aware retrieval,
- explicit cross-resource relationships,
- graph-based retrieval, and
- Nexus hybrid retrieval.

The central idea is that a cultural knowledge system should not only retrieve information that is semantically similar to a question. It should also be able to identify relationships between resources and preserve the evidence that supports those relationships.

---

## 2. Objective

The objective of Notebook 05 is to investigate whether explicit relationships and evidence metadata can improve information discovery across heterogeneous Kambaatissa resources.

The experiment focuses on the following research question:

> Can explicit relationships between language and cultural resources help retrieve source-supported evidence that semantic retrieval alone may miss?

---

## 3. Input Data

The experiments use the KambaNexus Knowledge Layer developed in Notebook 02.

The Knowledge Layer contains:

- 15 complete lexical records,
- 24 proverb records,
- 3 cultural story records.

Therefore, the current experimental Knowledge Layer contains:

**42 records**

The Knowledge Layer contains 13 fields:

| Field             | Purpose                                 |
| ----------------- | --------------------------------------- |
| Knowledge_ID      | Unique knowledge record identifier      |
| Resource_ID       | Source-resource identifier              |
| Entity            | Main entity or item                     |
| Relation          | Relationship associated with the record |
| Content           | Kambaatissa content                     |
| Amharic_Content   | Amharic representation where available  |
| English_Content   | English representation where available  |
| Language          | Language information                    |
| Resource_Type     | Word, Proverb, or Cultural Story        |
| Source            | Source information                      |
| Provenance        | Origin/provenance metadata              |
| Permission_Status | Permission/usage status                 |
| Evidence_Location | Location of supporting evidence         |

---

## 4. Existing Resource Types

The current Knowledge Layer contains three main resource types:

### 4.1 Word

Lexical information including:

- Kambaatissa word,
- Amharic meaning,
- English meaning,
- word type,
- example sentence,
- source.

### 4.2 Proverb

Traditional knowledge including:

- Kambaatissa proverb,
- English meaning,
- Amharic meaning,
- category,
- source.

### 4.3 Cultural Story

Cultural narrative information including:

- Kambaatissa title,
- English title,
- Amharic title,
- story content,
- summary,
- type,
- narrator,
- source.

These resources are heterogeneous because they represent different types of knowledge and have different structures and purposes.

---

## 5. Why Relationship-Aware Retrieval Is Needed

Keyword retrieval primarily depends on direct lexical overlap.

Semantic retrieval uses embedding similarity to identify conceptually related content.

However, neither approach explicitly represents relationships such as:

```text
Word → appears in → Cultural Story
```

or:

```text
Cultural concept → described by → Cultural text
```

KambaNexus therefore introduces an explicit relationship layer.

The goal is to allow the system to follow verified connections between resources instead of treating every resource as an isolated document.

---

## 6. Relationship Types

The Knowledge Layer currently contains two main relationship types:

| Relation    | Count | Meaning                                        |
| ----------- | ----: | ---------------------------------------------- |
| HAS_MEANING |    39 | A record provides meaning information          |
| DESCRIBES   |     3 | A cultural story describes its subject/content |

Additional relationship types were proposed for the broader KambaNexus architecture, including:

- `USED_IN`
- `TRANSLATED_AS`
- `HAS_CONTEXT`
- `SUPPORTED_BY`

These additional relationships should only be added when they can be supported by source evidence.

No relationship was added merely because it appeared logically possible.

---

## 7. Relationship Index

A relationship index was constructed from the Knowledge Layer.

The index organizes records by entity and preserves:

- Knowledge_ID,
- Resource_ID,
- Entity,
- Relation,
- Content,
- Amharic content,
- English content,
- Resource type,
- Source,
- Provenance,
- Permission status,
- Evidence location.

This allows the retrieval system to identify records associated with the same entity and preserve their metadata.

---

## 8. Relationship-Aware Retrieval

Relationship-aware retrieval begins with semantic retrieval.

The top semantic candidates are then examined using the relationship index.

Conceptually:

```text
User Query
     ↓
Semantic Retrieval
     ↓
Candidate Entity
     ↓
Relationship Index
     ↓
Related Evidence
```

This preserves relationship information while retrieving candidate evidence.

The initial implementation did not substantially change ranking because the existing relationships were mainly record-level relationships such as `HAS_MEANING` and `DESCRIBES`.

This result is important because it demonstrates that simply storing relationship metadata is not sufficient. Relationships need to be explicitly useful for retrieval.

---

## 9. Resource-Aware Retrieval

Resource-aware retrieval adds information about the type of resource requested by the user.

For example:

```text
"What cultural story discusses a hyena father?"
```

contains the concept of a cultural story.

The system therefore gives a small additional score to records whose resource type matches the detected target type.

The experimental resource-type bonus was:

**0.15**

This value is an experimental parameter and was not treated as an optimized value.

---

## 10. Evidence-Aware Retrieval

Evidence-aware retrieval adds a small score based on the completeness of evidence metadata.

The implementation considers:

- Source,
- Provenance,
- Evidence Location.

The experimental evidence components were:

- Source: 0.03
- Provenance: 0.03
- Evidence Location: 0.04

Therefore, a record with all three fields populated can receive:

**0.10**

The purpose of this mechanism is primarily to encourage traceability.

It should not be interpreted as proof that metadata completeness is equivalent to semantic relevance.

---

## 11. Cross-Resource Relationship Discovery

A major step in Notebook 05 was the search for relationships between word records and cultural story records.

The system searched for exact Kambaatissa word occurrences inside story content.

The search produced:

**1 candidate cross-resource relationship**

The candidate was:

```text
WORD_WD_004
ciila
        ↓
STORY_003
Lamita Amaakkataa Lamessa Ciillataa
```

---

## 12. Evidence Verification

The candidate relationship was not accepted automatically.

The occurrence of `ciila` was inspected directly in the story text.

The system found the word in the content of `STORY_003`.

Therefore, the relationship was recorded as:

```text
ciila
   --USED_IN-->
Lamita Amaakkataa Lamessa Ciillataa
```

with the evidence:

```text
ciila appears in the story text
```

and evidence location:

```text
STORY_003 story content
```

Verification status:

```text
Verified from source text
```

This establishes a source-supported relationship rather than an inferred relationship.

---

## 13. Verified Nexus Relationship

The current verified relationship is:

| Source                | Relation  | Target                                            | Evidence                        |
| --------------------- | --------- | ------------------------------------------------- | ------------------------------- |
| `WORD_WD_004` — ciila | `USED_IN` | `STORY_003` — Lamita Amaakkataa Lamessa Ciillataa | ciila appears in the story text |

This is currently a proof-of-concept relationship.

Only one cross-resource relationship has been verified at this stage.

---

## 14. NetworkX Graph

A directed NetworkX graph was constructed from the Knowledge Layer and verified Nexus relationships.

The graph contains:

- **42 nodes**
- **1 verified cross-resource edge**

The graph represents the Knowledge Layer records as nodes and the verified cross-resource relationship as a directed edge.

Conceptually:

```text
WORD_WD_004
     |
     | USED_IN
     ↓
STORY_003
```

This provides a foundation for graph-based evidence retrieval.

---

## 15. Graph-Based Retrieval

Graph-based retrieval follows verified relationships from semantically retrieved records.

The process is:

```text
Question
   ↓
Semantic Retrieval
   ↓
Candidate Record
   ↓
Nexus Graph
   ↓
Connected Record
   ↓
Evidence
```

For example:

```text
"What does the word ciila mean?"
```

can retrieve the word record.

The system can then follow the verified relationship associated with that word to discover the connected cultural story.

---

## 16. Graph Retrieval Proof of Concept

Two proof-of-concept queries were evaluated.

### Query 1

> What does the word ciila mean?

Expected:

`WORD_WD_004`

The expected record was retrieved within Top-5.

### Query 2

> What cultural story contains ciila?

Expected:

`STORY_003`

The expected story was retrieved within Top-5.

The graph-based proof-of-concept produced:

| Metric           |  Result |
| ---------------- | ------: |
| Mean Precision@5 |  20.00% |
| Mean Recall@5    | 100.00% |

However, this experiment contains only two queries and one verified cross-resource relationship.

Therefore, the result is considered a proof of concept rather than a statistically reliable general evaluation.

---

## 17. Nexus Hybrid Retrieval

The Nexus Hybrid method combines:

1. semantic similarity,
2. verified Nexus relationships.

The experimental Nexus score was:

**0.20**

The process is:

```text
User Question
      ↓
Semantic Retrieval
      ↓
Relevant Entity
      ↓
Verified Nexus Relationship
      ↓
Connected Cultural Evidence
      ↓
Ranked Result
```

This is an important architectural step because it connects semantic retrieval with explicit evidence relationships.

---

## 18. Nexus Hybrid Test

The following query was used:

> What cultural story contains ciila?

Expected result:

`STORY_003`

### Semantic Retrieval

Semantic retrieval alone produced:

```text
STORY_003 not found in Top-5
```

### Nexus Hybrid Retrieval

After following the verified Nexus relationship:

```text
STORY_003 → Rank 1
```

The result demonstrates that explicit verified relationships can help recover evidence that semantic retrieval alone missed in this proof-of-concept case.

---

## 19. Retrieval Experiment Summary

The current experiments produced the following Mean Precision@5 results:

| Method                          | Mean Precision@5 |
| ------------------------------- | ---------------: |
| Keyword Baseline                |           16.67% |
| Semantic Retrieval              |           12.00% |
| Resource-Aware Retrieval        |           20.00% |
| Relationship-Aware Retrieval    |           20.00% |
| Evidence-Aware Retrieval        |           20.00% |
| Nexus Hybrid — Proof of Concept |           20.00% |

---

## 20. Interpretation of Results

The experiments provide several observations.

### 20.1 Keyword Retrieval

Keyword retrieval achieved:

**16.67% Mean Precision@5**

It can work when query terms closely match stored text, but it has difficulty with broader natural-language questions.

### 20.2 Semantic Retrieval

Semantic retrieval achieved:

**12.00% Mean Precision@5**

On this small hard-query evaluation set, semantic retrieval did not consistently identify the expected cultural resource.

This does not establish that semantic retrieval is generally inferior. It indicates that the current embedding model and small dataset have limitations for the tested queries.

### 20.3 Resource-Aware Retrieval

Resource-aware retrieval achieved:

**20.00% Mean Precision@5**

This represents an improvement of:

**8 percentage points**

over the semantic baseline used in the same comparison.

The improvement was particularly visible for queries explicitly referring to cultural stories.

### 20.4 Relationship-Aware Retrieval

Relationship-aware retrieval also achieved:

**20.00% Mean Precision@5**

It did not improve beyond resource-aware retrieval in the current experiment.

This indicates that the existing relationship metadata alone was not sufficient to produce additional retrieval gains.

### 20.5 Evidence-Aware Retrieval

Evidence-aware retrieval achieved:

**20.00% Mean Precision@5**

Its primary contribution in the current implementation is improved traceability rather than demonstrated retrieval-precision improvement.

### 20.6 Nexus Hybrid Retrieval

The Nexus Hybrid proof of concept achieved:

**20.00% Precision@5**

for the tested query.

More importantly, the expected cultural story moved from:

```text
Semantic Retrieval:
Not in Top-5
```

to:

```text
Nexus Hybrid:
Rank 1
```

This demonstrates the potential value of explicit, verified cross-resource relationships.

---

## 21. Research Significance

The experiment supports the central KambaNexus design idea:

> Cultural knowledge should not be treated only as independent documents. Explicit relationships can connect linguistic resources with cultural resources and make supporting evidence easier to discover and trace.

The current result is not sufficient to prove general superiority of Nexus retrieval.

Instead, it demonstrates a technically working proof of concept that can be expanded through additional verified relationships and a larger evaluation set.

---

## 22. Important Experimental Limitations

Several limitations must be clearly acknowledged.

### 22.1 Small Dataset

The current Knowledge Layer contains only:

**42 records**

This is suitable for MVP development and proof-of-concept experimentation, but not for broad performance claims.

### 22.2 Very Small Relationship Graph

Only:

**1 cross-resource relationship**

has currently been verified.

A larger graph is required for meaningful graph-retrieval evaluation.

### 22.3 Small Evaluation Set

Several experiments use only a small number of manually defined queries.

Therefore, the results should be interpreted as preliminary.

### 22.4 Experimental Weights

The values:

- 0.15 for resource awareness,
- 0.10 for relationship scoring,
- 0.20 for Nexus expansion,
- evidence metadata weights,

are experimental parameters.

They have not yet been optimized through systematic parameter tuning.

### 22.5 Exact-Match Relationship Discovery

The current automatic relationship discovery method uses exact word occurrence.

This can miss:

- morphological variants,
- spelling variants,
- inflected forms,
- synonyms,
- transliteration variants.

Therefore, future relationship discovery should combine automatic candidate generation with human/source verification.

---

## 23. Reproducibility

Notebook 05 saves the following artifacts:

```text
KambaNexus_Verified_Relationships.csv
KambaNexus_Retrieval_Experiment_Summary.csv
KambaNexus_Notebook05_Results.json
```

The notebook itself is:

```text
notebooks/05_relationship_and_evidence_retrieval.ipynb
```

These artifacts preserve the experimental relationship and retrieval results.

---

## 24. Research Integrity

KambaNexus follows a source-supported relationship principle.

A relationship should not be added simply because it appears logically plausible.

Instead:

```text
Candidate Relationship
        ↓
Source Inspection
        ↓
Evidence Found
        ↓
Verification
        ↓
Nexus Relationship
```

This is especially important for cultural knowledge, where unsupported assumptions can introduce factual errors or misrepresent traditional knowledge.

---

## 25. Current Implementation Status

At the completion of Notebook 05, the following components have been implemented:

- Knowledge Layer with 42 records
- Keyword baseline
- Semantic retrieval
- Resource-aware retrieval
- Relationship-aware retrieval
- Evidence-aware retrieval
- Relationship index
- NetworkX Nexus graph
- Verified cross-resource relationship
- Graph-based retrieval proof of concept
- Nexus Hybrid retrieval
- Retrieval comparison
- Experiment result artifacts

---

## 26. Next Development Stage

The next major development stage is **Retrieval-Augmented Generation (RAG)**.

The intended architecture is:

```text
User Question
      ↓
Semantic / Nexus Retrieval
      ↓
Relevant Evidence
      ↓
Evidence Filtering
      ↓
Prompt Construction
      ↓
Language Model
      ↓
Grounded Answer
      ↓
Source / Evidence Trace
```

The goal is not simply to generate fluent answers.

The goal is to generate answers that are grounded in retrieved Kambaatissa linguistic and cultural evidence.

The RAG stage will therefore investigate whether the retrieved Nexus evidence can be transformed into useful, traceable answers.

---

## 27. Conclusion

Notebook 05 establishes the relationship and evidence layer of the KambaNexus MVP.

The experiments show that resource awareness can improve retrieval on the current small evaluation set, while the first verified Nexus relationship demonstrates how explicit cross-resource evidence can recover a cultural story that semantic retrieval alone missed.

The current system should be considered a **proof of concept**, not a completed large-scale cultural knowledge graph.

The next step is to connect this retrieval and evidence infrastructure to a grounded RAG pipeline.
