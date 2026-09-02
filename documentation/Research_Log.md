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
