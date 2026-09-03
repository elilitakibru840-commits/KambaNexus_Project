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
