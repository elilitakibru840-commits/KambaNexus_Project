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

## September 2, 2026 — Nexus Knowledge Layer Construction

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

**Do → Test → Document → Commit → Next**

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

**Do → Test → Document → Commit → Next**

## September 3, 2026 — Keyword Retrieval Baseline Completed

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

**Workflow:** Do → Test → Document → Commit → Next
