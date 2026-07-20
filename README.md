# NLP & Information Retrieval Projects

A portfolio collection of two projects exploring modern approaches to working with text: semantic retrieval for financial question answering and transformer-based classification of company descriptions.

## Projects

### [Intent-Aware Retrieval for Financial Question Answering](./financial-qa-information-retrieval/)

An information retrieval study on the FiQA benchmark comparing lexical, dense, hybrid, cross-encoder, intent-aware, and HyDE-style retrieval strategies. The strongest systems used dense semantic retrieval with intent-specific ranking signals.

**Best nDCG@10:** 0.4028

### [Company Industry Classification](./company-industry-classification/)

A multi-class NLP project that predicts a company's industry from its business description. The study compares TF–IDF, dimensionality reduction, sentence embeddings, and a fine-tuned BERT classifier.

**Best Macro-F1:** 0.7752

## Repository Structure

```text
NLP_InformationRetrieval_Projects/
├── README.md
├── financial-question-answering/
│   ├── README.md
│   └── Financial_Question_Answering_Project_(2)_(4).ipynb
└── company-industry-classification/
    ├── README.md
    └── NLP_project.ipynb
```

Both notebooks were developed in Jupyter/Google Colab. GPU acceleration is recommended for transformer inference, reranking, embedding generation, and model fine-tuning.
