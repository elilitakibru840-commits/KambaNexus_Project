
# KambaNexus - Evidence-Grounded RAG

## Objective

This notebook evaluates an evidence-grounded Retrieval-Augmented
Generation (RAG) pipeline for KambaNexus.

The system retrieves Kambaatissa language and cultural knowledge,
integrates verified relationship evidence, and provides grounded
answers using a language model.

## Pipeline

Kambaatissa Resources
        ↓
Nexus Knowledge Layer
        ↓
Semantic Retrieval
        ↓
Verified Nexus Relationships
        ↓
Hybrid Evidence Ranking
        ↓
Evidence-Grounded RAG
        ↓
Generated Answer

## Evaluation Dataset

A proof-of-concept evaluation set containing 10 questions was used.

The questions cover:

- Kambaatissa vocabulary
- Cultural stories
- Proverbs
- Cross-resource relationships
- Evidence-based questions

## Models and Tools

Embedding model:
sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2

Vector database:
FAISS IndexFlatIP

Generation model:
Qwen/Qwen2.5-1.5B-Instruct

Knowledge representation:
JSON/CSV knowledge layer with verified relationships

## Final Results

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

## Error Analysis

Three questions failed because the expected evidence was not retrieved.

Two questions retrieved relevant evidence but the generation model
produced an incorrect answer.

One question produced a correct answer but the answer was not
sufficiently supported by the retrieved evidence.

Four questions were successfully answered with relevant retrieved
evidence and acceptable grounding.

## Research Finding

On this 10-question proof-of-concept evaluation set, Nexus Hybrid
Retrieval achieved 70% Recall@5 compared with 60% for the semantic-only
retrieval baseline.

This indicates that the verified relationship layer can contribute
additional evidence to the retrieval process.

However, the generation component remains a limitation of the current
MVP, with 50% manually assessed answer correctness and 40% grounding.

## Important Limitation

The evaluation uses a small knowledge base and only 10 questions.
Therefore, these results are proof-of-concept findings and should not
be interpreted as general performance claims.

The Nexus hybrid ranking also uses a manually selected experimental
priority weight for verified relationship evidence. This weight was
not learned or optimized.

## Artifacts

- KambaNexus_Final_RAG_Evaluation.csv
- KambaNexus_Final_RAG_Evaluation.json
- KambaNexus_RAG_Experiment_Result.json

## Conclusion

The experiment demonstrates the feasibility of combining semantic
retrieval, verified cross-resource relationships, and evidence-grounded
generation for KambaNexus.

Further work should expand the knowledge base, increase the evaluation
set, improve relationship coverage, and evaluate stronger generation
models.
