# Company Industry Classification

A multi-class NLP project that predicts a company's industry from its public business description. The study compares classical text representations with transformer-based models and examines how class imbalance, dataset size, and labeling quality affect classification performance.

## Approach

The original dataset contains 22,016 company descriptions across 330 industry labels. To ensure sufficient training support, the experiments focus on seven industries with more than 500 examples:

- accounting;
- business consulting and services;
- construction;
- financial services;
- IT services and IT consulting;
- real estate;
- retail.

The evaluated approaches include TF–IDF with logistic regression, truncated SVD, frozen MiniLM sentence embeddings, and a fully fine-tuned BERT classifier.

## Results

| Model | Macro-F1 |
|---|---:|
| TF–IDF | 0.7479 |
| TF–IDF + SVD | 0.7504 |
| MiniLM embeddings | 0.7522 |
| Fine-tuned BERT | **0.7752** |

Fine-tuned BERT achieved the strongest overall performance. The learning-curve analysis showed that performance continued to improve as more training data was added, suggesting that the task remained data-limited. Error analysis also revealed ambiguous descriptions and inconsistent source labels as major causes of misclassification.

## Tech Stack

`Python` · `NLTK` · `scikit-learn` · `imbalanced-learn` · `SentenceTransformers` · `BERT` · `PyTorch` · `Hugging Face Transformers`

## Notebook

[View the notebook](./NLP_project.ipynb)

[Open in Google Colab](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPOSITORY/blob/main/NLP_InformationRetrieval_Projects/company-industry-classification/NLP_project.ipynb)

## Data

The notebook expects the dataset file below in the working environment:

```text
filtered_final.csv
```

Replace `YOUR_USERNAME` and `YOUR_REPOSITORY` in the Colab link after publishing the repository.
