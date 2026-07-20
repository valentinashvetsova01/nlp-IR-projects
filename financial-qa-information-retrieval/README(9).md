# Intent-Aware Retrieval for Financial Question Answering

An information retrieval project investigating whether financial questions should be ranked differently depending on their intent. Built on the FiQA benchmark, the study compares BM25, E5 dense retrieval, reciprocal-rank fusion, cross-encoder reranking, intent-specific score fusion, and HyDE-style query expansion across 57,638 documents and 648 test queries.

## Approach

Financial queries were assigned to six intent categories:

- advice seeking;
- definition;
- comparison;
- causal explanation;
- procedural explanation;
- other.

The intent-aware system applies specialized ranking signals for advice-seeking, definition, and “why” questions. These signals are combined with semantic retrieval or cross-encoder scores using conservative gated fusion.

## Results

| Retrieval system | nDCG@10 | P@1 | AP |
|---|---:|---:|---:|
| BM25 | 0.2466 | 0.2330 | 0.2022 |
| BM25 + Cross-Encoder | 0.3543 | 0.3441 | 0.2826 |
| Dense E5 | 0.3987 | 0.3873 | 0.3364 |
| Dense + intent-aware fusion | 0.4023 | **0.3951** | **0.3405** |
| Dense + Cross-Encoder | 0.4009 | 0.3750 | 0.3212 |
| Dense + Cross-Encoder + intent fusion | **0.4028** | 0.3812 | 0.3237 |

Intent-aware fusion produced consistent gains for the dense-retrieval family, with the clearest improvements on advice-seeking and causal-explanation queries. Hybrid retrieval did not improve over dense retrieval, indicating that lexical results introduced more noise than complementary evidence. HyDE-style expansion also underperformed the original dense representation.

## Tech Stack

`Python` · `PyTerrier` · `SentenceTransformers` · `FAISS` · `E5` · `Cross-Encoder` · `Qwen` · `pandas`

## Notebook

[View the notebook](./Financial_Question_Answering_Project_%282%29_%284%29.ipynb)

[Open in Google Colab](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPOSITORY/blob/main/NLP_InformationRetrieval_Projects/financial-question-answering/Financial_Question_Answering_Project_%282%29_%284%29.ipynb)

## Data

The notebook downloads the BEIR FiQA test collection through PyTerrier:

- 57,638 documents
- 648 queries
- 1,706 relevance judgments

Replace `YOUR_USERNAME` and `YOUR_REPOSITORY` in the Colab link after publishing the repository.
