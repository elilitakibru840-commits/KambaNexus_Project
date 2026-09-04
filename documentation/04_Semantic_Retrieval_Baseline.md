## 11. Hard Query Evaluation

The semantic retrieval baseline was evaluated using the same six natural-language queries used in the keyword retrieval baseline.

This was done to provide a comparable evaluation between the two retrieval approaches.

### Semantic Retrieval Results

| Query | Expected Relevant Resource(s)     | Relevant Records in Top-5 | Precision@5 |
| ----- | --------------------------------- | ------------------------: | ----------: |
| 1     | STORY_001                         |                         0 |          0% |
| 2     | STORY_001                         |                         0 |          0% |
| 3     | WORD_WD_004, STORY_001, STORY_003 |                         1 |         20% |
| 4     | STORY_001                         |                         0 |          0% |
| 5     | PROVERB_p011                      |                         1 |         20% |
| 6     | PROVERB_p011                      |                         1 |         20% |

### Mean Precision@5

The mean Precision@5 across the six queries was:

**10.00%**

The keyword retrieval baseline achieved **16.67% Mean Precision@5** on the same evaluation set.

Therefore, the semantic retrieval baseline was **6.67 percentage points lower** on this particular evaluation set.

### Interpretation

The semantic retrieval baseline successfully retrieved some relevant records, particularly for the queries related to children and butter.

However, it failed to retrieve STORY_001 for three queries concerning the hyena and its cultural story.

For the butter-related queries, the system retrieved the lexical word record `WORD_WD_012` above the expected proverb `PROVERB_p011`. This suggests that semantic similarity can identify the underlying concept but does not necessarily select the most appropriate resource type.

These results indicate that semantic similarity alone is insufficient for the current KambaNexus retrieval task.

Possible factors include:

- small Knowledge Layer size (42 records);
- limited representation of Kambaatissa cultural concepts;
- general-purpose multilingual embedding model;
- search-text construction;
- lack of explicit relationship-aware retrieval;
- lack of resource-type-aware ranking.

The result is therefore treated as a baseline rather than a final system result.

Further experiments will investigate whether combining semantic retrieval with the Nexus Knowledge Layer's relationships and evidence information can improve retrieval performance.

# KambaNexus — Semantic Retrieval Baseline

## 1. Experiment Overview

**Project:** KambaNexus
**System:** Connecting Language, Culture, and Evidence with AI
**Research Title:** AI-Assisted Integration of Language and Cultural Knowledge for Under-Resourced Languages: A Kambaatissa Case Study
**Experiment:** Semantic Retrieval Baseline
**Notebook:** `04_semantic_retrieval.ipynb`

### Purpose

This experiment investigates whether multilingual semantic retrieval can improve access to Kambaatissa language and cultural information compared with the keyword retrieval baseline.

The keyword baseline primarily depends on lexical overlap between the user's query and the stored Knowledge Layer. Semantic retrieval instead represents text as numerical vectors and retrieves records according to semantic similarity.

The purpose of this experiment is therefore to establish a reproducible semantic retrieval baseline before introducing relationship-aware retrieval and cross-resource evidence integration.

---

# 2. Input Knowledge Layer

The experiment uses the KambaNexus Knowledge Layer developed from the current project resources.

The current Knowledge Layer contains **42 records**:

| Resource Type    | Number of Records |
| ---------------- | ----------------: |
| Words            |                15 |
| Cultural Stories |                 3 |
| Proverbs         |                24 |
| **Total**        |            **42** |

The Knowledge Layer contains structured fields including:

- `Knowledge_ID`
- `Resource_ID`
- `Entity`
- `Relation`
- `Content`
- `Amharic_Content`
- `English_Content`
- `Language`
- `Resource_Type`
- `Source`
- `Provenance`
- `Permission_Status`
- `Evidence_Location`

The Knowledge Layer is the central structured representation used by the KambaNexus retrieval pipeline.

---

# 3. Semantic Retrieval Method

The semantic retrieval pipeline used in this experiment is:

```text
Knowledge Layer
      ↓
Search Text Preparation
      ↓
Multilingual Embedding Model
      ↓
Vector Embeddings
      ↓
FAISS Index
      ↓
Query Embedding
      ↓
Similarity Search
      ↓
Top-K Results
```

For each Knowledge Layer record, relevant textual fields are combined into a searchable text representation.

The searchable representation includes:

- Entity
- Content
- Amharic Content
- English Content
- Resource Type

Missing values are ignored rather than replaced with invented information.

---

# 4. Search Text Preparation

The following fields were combined to create `Search_Text`:

```text
Entity + Content + Amharic_Content + English_Content + Resource_Type
```

Only non-empty values were included.

This approach allows the semantic model to consider information from multiple available language and metadata fields.

The search text was inspected before generating embeddings to ensure that the records contained usable textual information.

---

# 5. Embedding Model

The experiment uses:

```text
sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2
```

This model was selected as an initial multilingual semantic retrieval baseline because the KambaNexus Knowledge Layer contains information in multiple languages, including Kambaatissa, Amharic, and English.

The generated embeddings have:

**Embedding dimension: 384**

The embeddings were normalized before indexing.

---

# 6. Vector Index

FAISS was used for efficient vector similarity search.

The experiment used:

```text
FAISS IndexFlatIP
```

The normalized embeddings were indexed using inner-product similarity.

### Current Index

| Property            |         Value |
| ------------------- | ------------: |
| Records indexed     |            42 |
| Embedding dimension |           384 |
| Similarity          | Inner Product |
| Search output       |         Top-5 |

Because the current Knowledge Layer is small, the experiment prioritizes reproducibility and methodological simplicity rather than large-scale indexing performance.

---

# 7. Semantic Search Function

For a user query, the system performs the following steps:

1. Convert the query into an embedding.
2. Normalize the query embedding.
3. Search the FAISS index.
4. Retrieve the five most similar Knowledge Layer records.
5. Return the corresponding metadata and similarity scores.

The main retrieval function is:

```python
def semantic_search(query, top_k=5):

    query_embedding = embedding_model.encode(
        [query],
        convert_to_numpy=True,
        normalize_embeddings=True
    )

    scores, indices = faiss_index.search(
        query_embedding.astype("float32"),
        top_k
    )

    results = []

    for score, index in zip(scores[0], indices[0]):

        row = knowledge_layer.iloc[index]

        results.append({
            "Knowledge_ID": row["Knowledge_ID"],
            "Entity": row["Entity"],
            "Content": row["Content"],
            "English_Content": row["English_Content"],
            "Amharic_Content": row["Amharic_Content"],
            "Resource_Type": row["Resource_Type"],
            "Source": row["Source"],
            "Similarity": float(score)
        })

    return pd.DataFrame(results)
```

---

# 8. Initial Semantic Retrieval Test

### Query

> What does ciila mean?

The correct Knowledge Layer record was retrieved at Rank 1.

| Rank | Knowledge_ID | Entity  | English Meaning | Similarity |
| ---: | ------------ | ------- | --------------- | ---------: |
|    1 | WORD_WD_004  | ciila   | child           |   0.476588 |
|    2 | WORD_WD_008  | xeenaa  | rain            |   0.436147 |
|    3 | WORD_WD_009  | arri    | sun             |   0.389181 |
|    4 | WORD_WD_015  | fuututa | fart            |   0.378684 |
|    5 | WORD_WD_010  | bixu    | stick/staff     |   0.361415 |

### Observation

The correct record, `WORD_WD_004`, was ranked first.

This demonstrates that the semantic retrieval pipeline can retrieve the correct lexical record for this initial query.

However, several other records received relatively close similarity scores. Therefore, this single successful example is not sufficient to establish overall retrieval performance.

---

# 9. Natural-Language Retrieval Test

### Query

> Which cultural story discusses a hyena father and his children?

### Expected Resource

`STORY_001` — _About a hyena and his children_

### Retrieved Results

| Rank | Knowledge_ID | Resource Type | Similarity |
| ---: | ------------ | ------------- | ---------: |
|    1 | PROVERB_p012 | Proverb       |   0.462786 |
|    2 | WORD_WD_011  | Word          |   0.366868 |
|    3 | WORD_WD_004  | Word          |   0.360000 |
|    4 | PROVERB_p009 | Proverb       |   0.343834 |
|    5 | PROVERB_p010 | Proverb       |   0.334313 |

### Observation

The expected resource `STORY_001` was not retrieved within the Top-5 results.

This demonstrates that semantic similarity alone does not guarantee successful retrieval of the appropriate cultural resource.

---

# 10. Additional Natural-Language Test

### Query

> What cultural information is available about the hyena?

### Expected Resource

`STORY_001`

### Retrieved Results

| Rank | Knowledge_ID | Resource Type  | Similarity |
| ---: | ------------ | -------------- | ---------: |
|    1 | STORY_002    | Cultural Story |   0.318003 |
|    2 | WORD_WD_011  | Word           |   0.312136 |
|    3 | PROVERB_p012 | Proverb        |   0.297575 |
|    4 | PROVERB_p013 | Proverb        |   0.286684 |
|    5 | STORY_003    | Cultural Story |   0.265805 |

### Observation

The expected resource `STORY_001` was not retrieved within the Top-5 results.

Although the system retrieved cultural stories, it failed to identify the correct story.

This indicates that the retrieval problem is not simply about finding any culturally related record. The system must identify the correct resource and its supporting relationships.

---

# 11. Hard Evaluation Set

To compare semantic retrieval fairly with the keyword baseline, the same six natural-language queries were used.

| Query                                                           | Expected Relevant Resource(s)     |
| --------------------------------------------------------------- | --------------------------------- |
| What does the story about the hyena and his children tell us?   | STORY_001                         |
| Which cultural story discusses a hyena father and his children? | STORY_001                         |
| Which resource contains information about children?             | WORD_WD_004, STORY_001, STORY_003 |
| What cultural information is available about the hyena?         | STORY_001                         |
| Which proverb is related to butter?                             | PROVERB_p011                      |
| What does the proverb about butter mean?                        | PROVERB_p011                      |

Using the same evaluation queries makes the comparison with the keyword baseline more consistent.

---

# 12. Semantic Retrieval Evaluation

The evaluation calculated Precision@5 and Recall@5 for each query.

| Query | Precision@5 | Recall@5 |
| ----: | ----------: | -------: |
|     1 |          0% |       0% |
|     2 |          0% |       0% |
|     3 |         20% |   33.33% |
|     4 |          0% |       0% |
|     5 |         20% |     100% |
|     6 |         20% |     100% |

### Overall Results

| Metric               | Semantic Retrieval |
| -------------------- | -----------------: |
| **Mean Precision@5** |         **10.00%** |
| **Mean Recall@5**    |         **38.89%** |

These values are the results obtained from the current six-query hard evaluation set.

---

# 13. Comparison with Keyword Baseline

The keyword baseline was evaluated using the same six hard queries.

| Retrieval Method  | Mean Precision@5 |  Mean Recall@5 |
| ----------------- | ---------------: | -------------: |
| Keyword Baseline  |       **16.67%** | Not calculated |
| Semantic Baseline |       **10.00%** |     **38.89%** |

On this evaluation set, semantic retrieval achieved a lower Precision@5 than the keyword baseline.

The difference was:

```text
10.00% − 16.67% = −6.67 percentage points
```

Therefore, the semantic baseline **did not outperform the keyword baseline in Precision@5 on this particular test set**.

This result should not be interpreted as evidence that semantic retrieval is generally inferior. The evaluation set is small, the Knowledge Layer contains only 42 records, and the embedding model is a general multilingual model rather than a Kambaatissa-specific model.

---

# 14. Error Analysis

Several important retrieval errors were observed.

## 14.1 Hyena Story Retrieval Failure

For queries concerning the hyena and its children, `STORY_001` was repeatedly absent from the Top-5 results.

This suggests that semantic similarity alone may not sufficiently capture the relationship between:

```text
hyena
+
father
+
children
+
cultural story
```

The system therefore requires more than simple vector similarity.

---

## 14.2 Resource-Type Confusion

For the butter-related queries, the system correctly identified the butter concept but ranked the lexical word record above the expected proverb.

For example:

```text
Rank 1 → WORD_WD_012 → buuruu
Rank 2 → PROVERB_p011
```

This is an important observation.

The model appears to identify the relevant concept but does not always select the appropriate **resource type**.

Therefore, future retrieval should consider both:

```text
semantic similarity
+
resource type
```

---

## 14.3 Multi-Resource Retrieval

For the query about children, three resources were considered relevant:

```text
WORD_WD_004
STORY_001
STORY_003
```

Semantic retrieval found only:

```text
WORD_WD_004
```

Therefore:

```text
Recall@5 = 1 / 3 = 33.33%
```

This demonstrates the importance of retrieving information across multiple related resources rather than returning only the nearest semantic match.

---

# 15. Interpretation

The semantic retrieval baseline provides several useful findings.

First, multilingual embeddings can retrieve relevant records for some queries.

Second, semantic similarity alone does not consistently identify the correct cultural resource.

Third, the current system does not explicitly use relationships between Knowledge Layer records.

Fourth, the system can identify a concept without necessarily identifying the correct evidence source or resource type.

These findings support the central motivation of KambaNexus: combining language and cultural information with structured relationships and evidence.

---

# 16. Why Relationship-Aware Retrieval Is Needed

The current semantic baseline performs approximately as follows:

```text
User Query
    ↓
Query Embedding
    ↓
Similarity Search
    ↓
Top-K Records
```

However, KambaNexus aims to extend this process:

```text
User Query
    ↓
Semantic Retrieval
    ↓
Relevant Concept
    ↓
Knowledge Relationships
    ↓
Related Resources
    ↓
Evidence
    ↓
Grounded Answer
```

For example, a future retrieval process may connect:

```text
ciila
   ↓
HAS_MEANING
   ↓
child
   ↓
HAS_CONTEXT
   ↓
STORY_001
   ↓
SUPPORTED_BY
   ↓
Cultural Source
```

The purpose is not simply to find the most similar text, but to connect related information and identify supporting evidence.

---

# 17. Limitations of the Current Experiment

The current semantic retrieval experiment has several limitations.

### Dataset Size

The Knowledge Layer currently contains only 42 records.

Therefore, the results should not be generalized to the entire Kambaatissa language or cultural knowledge domain.

### Evaluation Size

Only six hard natural-language queries were used for the baseline comparison.

This is useful for an initial experiment but is insufficient for a comprehensive evaluation.

### Embedding Model

The experiment uses a general multilingual embedding model.

The model was not specifically trained for Kambaatissa.

### Knowledge Representation

The current semantic baseline primarily uses textual similarity.

The Knowledge Layer relationships are not yet used as an active ranking mechanism.

### Resource-Type Ranking

The current retrieval function does not explicitly prioritize the resource type requested by the query.

### Evidence Integration

The semantic baseline retrieves records but does not yet perform full cross-resource evidence aggregation or grounded answer generation.

---

# 18. Research Significance

Although the semantic baseline did not outperform the keyword baseline on Precision@5, the experiment is valuable because it identifies specific limitations that guide the next stage of development.

The experiment shows that:

1. Semantic retrieval can retrieve relevant information in some cases.
2. Semantic similarity alone is insufficient for the intended KambaNexus task.
3. Resource-type confusion occurs during retrieval.
4. Multiple related resources are not consistently retrieved.
5. Cultural relationships and evidence are not adequately represented by vector similarity alone.

These observations provide an empirical motivation for developing the next retrieval layer.

---

# 19. Next Experiment

The next experiment will investigate **Relationship-Aware Retrieval**.

The proposed approach will combine semantic similarity with the structured relationships in the KambaNexus Knowledge Layer.

Candidate relationships include:

```text
HAS_MEANING
USED_IN
TRANSLATED_AS
DESCRIBES
HAS_CONTEXT
SUPPORTED_BY
```

The objective is to determine whether incorporating relationships and evidence connections can improve retrieval beyond the keyword and semantic baselines.

The comparison will therefore progress from:

```text
Keyword Retrieval
        ↓
Semantic Retrieval
        ↓
Relationship-Aware Retrieval
        ↓
Cross-Resource Evidence Retrieval
        ↓
Grounded RAG
```

---

# 20. Current Status

### Completed

- Knowledge Layer loaded
- Search text prepared
- Multilingual embedding model loaded
- 42 Knowledge Layer records embedded
- FAISS vector index created
- Semantic search implemented
- Initial semantic tests completed
- Six hard evaluation queries tested
- Precision@5 calculated
- Recall@5 calculated
- Error analysis completed

### Current Baseline Results

```text
Semantic Precision@5 = 10.00%
Semantic Recall@5    = 38.89%
```

### Next Development Stage

**Relationship-Aware Retrieval**

The next stage will investigate whether structured relationships and evidence connections can improve the weaknesses observed in semantic-only retrieval.
