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
