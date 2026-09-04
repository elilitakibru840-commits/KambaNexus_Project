# KambaNexus Research Log

## Project Information

**Project:** KambaNexus
**Research Title:** AI-Assisted Integration of Language and Cultural Knowledge for Under-Resourced Languages: A Kambaatissa Case Study
**Student:** Elilita Kibru
**Institution:** Adama Science and Technology University (ASTU)
**Program:** Software Engineering
**Supervisor:** Dr. Abebe

---

## September 2, 2026

### Task

Project repository setup.

### Work Completed

- Created the KambaNexus GitHub repository.
- Prepared the initial project structure.
- Added the Python requirements file.
- Prepared the project for Google Colab development.

### Current Data

- Kambaatissa words collected.
- Kambaatissa cultural stories collected.
- Kambaatissa proverbs collected.
- Initial word-level voice recordings collected.

### Current MVP Direction

The MVP focuses on integrating Kambaatissa textual language and cultural resources into a structured Nexus Knowledge Layer for evidence-grounded retrieval and question answering.

### Next Step

Set up the first Google Colab notebook for data loading and inspection.

### Problems / Notes

Continue verifying the source, structure, and quality of each collected resource before integrating it into the Knowledge Layer.

## September 2, 2026 â€” Nexus Knowledge Layer Construction

### Task

Construct the initial KambaNexus Nexus Knowledge Layer from the verified language and cultural resources.

### Data Integrated

The initial Knowledge Layer integrates three resource types:

- 15 complete Kambaatissa word records
- 3 Kambaatissa cultural stories
- 24 Kambaatissa proverbs

Total integrated knowledge records: **42**

### Knowledge Layer Structure

Each record contains structured information including:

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

### Design Decision

The Knowledge Layer preserves information from multiple languages and resource types rather than treating the resources as independent datasets.

Source and provenance information are retained to support evidence-grounded retrieval and traceability.

The incomplete word record `WD_016` (`gatita`) was not integrated into the verified MVP knowledge records because its required metadata remains incomplete.

The missing Amharic translation for `STORY_003` was preserved as missing rather than fabricated.

### Result

The initial Nexus Knowledge Layer was successfully constructed with **42 verified knowledge records**.

The artifact was exported as both CSV and Excel files:

- `KambaNexus_Knowledge_Layer.csv`
- `KambaNexus_Knowledge_Layer.xlsx`

### Next Step

Implement a keyword-based retrieval baseline as the first retrieval system for comparison with later semantic retrieval and KambaNexus relationship-aware retrieval.

# KambaNexus Research Log

## September 3, 2026

### Task: Initial Nexus Knowledge Layer Construction

The initial Nexus Knowledge Layer was constructed from the collected Kambaatissa language and cultural resources.

### Data Integrated

The current MVP Knowledge Layer integrates:

- 15 complete Kambaatissa word records
- 3 Kambaatissa cultural stories
- 24 Kambaatissa proverbs

**Total integrated knowledge records: 42**

### Knowledge Layer Structure

Each knowledge record contains structured fields for:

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

### Design Decisions

The Knowledge Layer was designed to preserve relationships between language and cultural resources while maintaining source and provenance information.

The incomplete word record `WD_016` (`gatita`) was not included in the verified MVP Knowledge Layer because its English, Amharic, word-type, example-sentence, and source information require verification.

The missing Amharic translation associated with `STORY_003` was preserved as missing rather than being fabricated.

### Current Result

The initial Nexus Knowledge Layer contains **42 records** from three resource types:

| Resource Type  | Records |
| -------------- | ------: |
| Word           |      15 |
| Cultural Story |       3 |
| Proverb        |      24 |
| **Total**      |  **42** |

### Research Significance

This Knowledge Layer provides the initial structured representation required for the KambaNexus retrieval pipeline. Instead of treating each resource collection as an isolated dataset, the project preserves language, cultural content, source, provenance, and evidence-location information in a common representation.

This structure will later support keyword retrieval, semantic retrieval, relationship-aware retrieval, and evidence-grounded question answering.

### Next Task

Implement the **keyword retrieval baseline**.

The keyword baseline will provide the first retrieval system against which semantic retrieval and the KambaNexus relationship-aware approach can be compared.

### Workflow

**Do â†’ Test â†’ Document â†’ Commit â†’ Next**

# KambaNexus Research Log

## September 3, 2026

### 1. Project Setup

The KambaNexus project repository was connected to GitHub for version control and project documentation.

### 2. Data Preparation

Initial Kambaatissa language and cultural resources were collected and inspected.

The current datasets include:

- Kambaatissa words
- Kambaatissa cultural stories
- Kambaatissa proverbs

### 3. Initial Data Inspection

The collected datasets were inspected for:

- column names
- missing values
- incomplete records
- resource types
- source and provenance information

An incomplete word record (`WD_016`, `gatita`) was identified and kept for later verification rather than filling the missing information by assumption.

One missing Amharic translation in `STORY_003` was also preserved as missing.

### 4. Initial Nexus Knowledge Layer

A first Nexus Knowledge Layer was constructed from the verified records.

| Resource Type     | Records |
| ----------------- | ------: |
| Kambaatissa Words |      15 |
| Cultural Stories  |       3 |
| Proverbs          |      24 |
| **Total**         |  **42** |

The Knowledge Layer includes fields for:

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

### 5. Design Purpose

The Knowledge Layer provides a common structured representation for language and cultural resources.

It is intended to support:

1. keyword retrieval
2. semantic retrieval
3. relationship-aware retrieval
4. evidence-grounded question answering

### 6. Next Task

The next development task is to implement the **keyword retrieval baseline**.

This baseline will provide a simple retrieval method for comparison with the later semantic and KambaNexus retrieval approaches.

### Development Workflow

**Do â†’ Test â†’ Document â†’ Commit â†’ Next**

## September 3, 2026 â€” Keyword Retrieval Baseline Completed

The keyword retrieval baseline experiment was completed and reproduced successfully in Google Colab using the KambaNexus Nexus Knowledge Layer.

The Knowledge Layer contained 42 records:

- 15 complete Kambaatissa word records
- 3 cultural story records
- 24 proverb records

The experiment used a rule-based lexical retrieval approach rather than a machine-learning or large language model. Query preprocessing included lowercase conversion, stop-word removal, tokenization, exact entity matching, and token-level keyword matching.

During initial testing, substring matching produced false matches. This was observed particularly with short words and partial word matches. The retrieval implementation was therefore improved to use token-based matching and a higher score for exact entity matches.

The corrected keyword retrieval function was tested using direct word, story, and proverb queries.

### Evaluation Results

An initial easy evaluation set containing 10 queries was tested:

- 5 word meaning queries
- 3 cultural story queries
- 2 proverb queries

Results:

- Top-1 Accuracy: 100.00%
- Recall@5: 100.00%

A second evaluation was performed using six harder natural-language queries designed to test indirect and more realistic information needs.

The hard evaluation produced:

**Mean Precision@5 = 16.67%**

This result demonstrates that keyword retrieval can perform well when the query has direct lexical overlap with the stored knowledge, but its performance decreases substantially when the query is expressed using different or more natural wording.

For example, a query about cultural information concerning a hyena may require understanding the semantic relationship between the concepts rather than simply matching the exact query words.

### Interpretation

The low hard-query Precision@5 is considered an important baseline finding rather than a failure. It establishes a measurable reference point for comparing more advanced retrieval approaches.

The experiment also showed that the keyword baseline does not explicitly model relationships between different knowledge resources. For example, a Kambaatissa word meaning "butter" and a proverb discussing butter may be related conceptually, but keyword retrieval treats them as independent records.

### Limitations

The current evaluation is preliminary because:

- the Knowledge Layer contains only 42 records;
- the hard evaluation contains only six queries;
- relevance judgments were manually defined;
- the current dataset is an MVP-scale research dataset.

Therefore, the 16.67% Precision@5 should not be presented as a final benchmark for Kambaatissa retrieval.

A larger manually annotated evaluation set will be developed as the dataset grows.

### Current Baseline

| Metric                |  Result |
| --------------------- | ------: |
| Easy Top-1 Accuracy   | 100.00% |
| Easy Recall@5         | 100.00% |
| Hard Mean Precision@5 |  16.67% |

### Next Step

The next experiment is semantic vector retrieval. A multilingual sentence-embedding approach will be investigated to determine whether semantic similarity can improve retrieval for natural-language queries compared with the keyword baseline.

The semantic retrieval experiment will use the same Knowledge Layer and, where possible, the same evaluation queries to enable a fair comparison.

**Workflow:** Do â†’ Test â†’ Document â†’ Commit â†’ Next

## September 4, 2026 â€” Relationship, Evidence, and Nexus Retrieval

### Task

Investigate whether explicit relationships and evidence metadata can improve retrieval across heterogeneous Kambaatissa language and cultural resources.

### Relationship Analysis

The current Knowledge Layer contains 42 records:

- 15 complete Kambaatissa word records
- 3 cultural story records
- 24 Kambaatissa proverb records

The existing relationship distribution was:

| Relationship | Records |
| ------------ | ------: |
| HAS_MEANING  |      39 |
| DESCRIBES    |       3 |

The experiment showed that the existing relationships mainly represented individual resource records. Therefore, a separate cross-resource relationship discovery process was implemented.

### Cross-Resource Relationship Discovery

Kambaatissa word records were searched against cultural story content using exact word matching.

One candidate cross-resource relationship was identified:

```text
WORD_WD_004
ciila
        â†“
STORY_003
Lamita Amaakkataa Lamessa Ciillataa
```

The candidate was inspected against the original story content.

The word `ciila` was confirmed to occur in the content of `STORY_003`.

Therefore, the relationship was recorded as:

```text
ciila --USED_IN--> Lamita Amaakkataa Lamessa Ciillataa
```

Evidence:

```text
ciila appears in the story text
```

Evidence location:

```text
STORY_003 story content
```

Verification status:

```text
Verified from source text
```

### Nexus Graph

A directed NetworkX graph was constructed using the Knowledge Layer records and the verified cross-resource relationship.

Current graph:

- Nodes: **42**
- Verified cross-resource edges: **1**

The graph represents the first proof-of-concept Nexus connection between a lexical resource and a cultural story.

### Graph-Based Retrieval

A graph-based retrieval method was implemented to follow verified relationships from semantically retrieved records.

Two proof-of-concept queries were tested:

1. **What does the word ciila mean?**
2. **What cultural story contains ciila?**

The graph-based retrieval experiment produced:

| Metric           |      Result |
| ---------------- | ----------: |
| Mean Precision@5 |  **20.00%** |
| Mean Recall@5    | **100.00%** |

Because the evaluation contains only two queries and one verified cross-resource relationship, this result is treated as a proof of concept rather than a general performance benchmark.

### Nexus Hybrid Retrieval

A Nexus Hybrid retrieval method was implemented by combining semantic similarity with verified Nexus relationships.

The experimental Nexus relationship score was set to **0.20**.

The test query was:

> What cultural story contains ciila?

Expected result:

`STORY_003`

Semantic retrieval alone:

```text
STORY_003 was not retrieved in Top-5.
```

Nexus Hybrid retrieval:

```text
STORY_003 was ranked 1st.
```

This demonstrates that a verified cross-resource relationship can help surface connected cultural evidence that semantic retrieval alone missed in this proof-of-concept query.

### Retrieval Experiment Comparison

The current retrieval experiments produced the following Mean Precision@5 results:

| Retrieval Method                | Mean Precision@5 |
| ------------------------------- | ---------------: |
| Keyword Baseline                |       **16.67%** |
| Semantic Retrieval              |       **12.00%** |
| Resource-Aware Retrieval        |       **20.00%** |
| Relationship-Aware Retrieval    |       **20.00%** |
| Evidence-Aware Retrieval        |       **20.00%** |
| Nexus Hybrid â€” Proof of Concept |       **20.00%** |

Resource-aware retrieval improved the semantic baseline by **8 percentage points** on the current hard-query evaluation.

Relationship-aware and evidence-aware retrieval did not produce additional Precision@5 improvement in the current evaluation.

### Evidence and Traceability

Evidence-aware retrieval preserved:

- Source
- Provenance
- Evidence Location
- Verification Status

The experiment showed that evidence metadata is important for traceability, but metadata completeness alone should not be interpreted as semantic relevance.

### Research Interpretation

The results provide an initial proof of concept for the KambaNexus approach.

The experiment demonstrates that:

1. resources can be represented in a common Knowledge Layer;
2. explicit relationships can connect different resource types;
3. verified relationships can be represented as graph edges;
4. graph traversal can expose connected evidence;
5. Nexus Hybrid retrieval can surface a verified cultural story that semantic retrieval alone missed in the tested query.

However, the results do not yet establish general superiority of Nexus retrieval.

### Limitations

The current experiment has several limitations:

- The Knowledge Layer contains only 42 records.
- Only one cross-resource relationship has been verified.
- The evaluation query set is small.
- The scoring weights are experimental.
- Exact word matching may miss morphological or spelling variants.
- The current relationship graph is still a proof of concept.

Therefore, the current results should not be presented as a large-scale benchmark.

### Artifacts Created

The following artifacts were created:

```text
KambaNexus_Verified_Relationships.csv
KambaNexus_Retrieval_Experiment_Summary.csv
KambaNexus_Notebook05_Results.json
05_relationship_and_evidence_retrieval.ipynb
05_Relationship_Evidence_Retrieval.md
```

### Next Task

The next major development stage is **Retrieval-Augmented Generation (RAG)**.

The planned pipeline is:

```text
User Question
      â†“
Semantic Retrieval
      â†“
Nexus Relationship Expansion
      â†“
Evidence Selection
      â†“
Prompt Construction
      â†“
Language Model
      â†“
Grounded Answer
      â†“
Evidence / Source Trace
```

The objective is to generate answers grounded in retrieved Kambaatissa language and cultural evidence rather than relying only on the language model's internal knowledge.

**Workflow:** Do â†’ Test â†’ Document â†’ Commit â†’ Next

## September 4, 2026 â€” Evidence-Grounded RAG Experiment

### Objective
Evaluate whether KambaNexus verified relationships can improve
evidence-grounded answer generation compared with semantic-only RAG.

### Test Question
What cultural story contains ciila?

### Semantic-Only RAG Result
The semantic-only RAG system did not correctly identify the cultural
story containing ciila. The generated answer stated that the available
evidence was insufficient.

### Nexus-Grounded RAG Result
The Nexus-grounded RAG system correctly identified:

Lamita Amaakkataa Lamessa Ciillataa (STORY_003)

The answer was supported by the verified relationship:

ciila --USED_IN--> STORY_003

### Validation
The generated Nexus-grounded answer passed all validation checks:
- ciila was present in the answer.
- The correct cultural story title was present.
- A direct answer was provided.

### Finding
For this test case, verified Nexus relationship evidence enabled the
RAG system to produce a supported answer after semantic-only RAG failed
to identify the required story.

### Limitation
This experiment uses a small knowledge base and a single test question.
Therefore, the result is a proof of concept and does not establish
general superiority of Nexus-grounded RAG over semantic-only RAG.

### Artifact
KambaNexus_RAG_Experiment_Result.json


## September 5, 2026 Ã¢â‚¬â€ Final Evidence-Grounded RAG Evaluation

### Objective

Evaluate the complete KambaNexus evidence-grounded RAG pipeline using
semantic retrieval, verified Nexus relationships, hybrid evidence
ranking, and language-model generation.

### Evaluation Set

A 10-question proof-of-concept evaluation set was used.

The questions covered Kambaatissa vocabulary, cultural stories,
proverbs, and cross-resource evidence.

### Final Results

| Metric | Result |
|---|---:|
| Evaluation Questions | 10 |
| Hybrid Retrieval Recall@5 | 70% |
| Answer Correctness | 50% |
| Grounding Rate | 40% |
| Successful Answers | 4/10 |
| Retrieval Failures | 3/10 |
| Generation Failures | 2/10 |
| Grounding Issues | 1/10 |

### Retrieval Comparison

Semantic-only retrieval achieved 60% Recall@5 on the 10-question
evaluation set.

Corrected Nexus Hybrid Retrieval achieved 70% Recall@5.

This represents a 10 percentage-point improvement on this small
proof-of-concept evaluation set.

### Error Analysis

Three questions failed because the expected evidence was not retrieved.

Two questions retrieved the expected evidence but the generation model
produced incorrect answers.

One question produced a correct answer but was not sufficiently
supported by the retrieved evidence.

Four questions were successfully answered with relevant evidence and
acceptable grounding.

### Research Finding

The experiment demonstrates that verified Nexus relationships can
provide additional evidence for questions that semantic retrieval
alone may miss.

However, the generation component remains a limitation of the current
MVP. The small Qwen2.5-1.5B-Instruct model did not consistently follow
the retrieved evidence.

### Limitations

The evaluation contains only 10 questions and uses a small knowledge
base.

The hybrid ranking uses a manually selected experimental priority
weight for verified Nexus evidence. The weight was not learned or
optimized.

Therefore, the results should be interpreted as proof-of-concept
findings rather than general performance claims.

### Artifacts

- KambaNexus_Final_RAG_Evaluation.csv
- KambaNexus_Final_RAG_Evaluation.json
- KambaNexus_Notebook06_Documentation.md

### Next Step

Review the complete project documentation, verify the repository
changes, commit the final Notebook 06 artifacts, and push them to
GitHub.


