# How do universities describe their research environment?

An NLP analysis of 36 environment statements submitted to the UK's 2021 Research Excellence Framework (REF). I compared universities that scored above and below the University of Kent on the Computing environment assessment. I asked two questions: which aspects of the research environment did each group emphasize, and how closely did each Computing unit's statement align with its university-wide statement?

**Samia Din Muhammad** · MSc Advanced Computer Science · University of Kent · COMP7028 Natural Language Processing

[Read the project report (PDF)](NLP-COMP7028%20-%20Practical%20Project%20Report%20_Final.pdf) · [Explore the notebook and figures](NLP_COMP7028_CODE_FINAL.ipynb)

## Findings

In this sample, higher-scoring Computing units mentioned named funding and training structures more frequently. Their statements also aligned more closely with their own universities' statements under both text similarity measures.

| Measure | Above Kent (9 universities) | Below Kent (9 universities) |
|---|---:|---:|
| Mentions of “EPSRC” per 1,000 cleaned tokens in Computing statements | 3.908 | 1.433 |
| Mentions of “fellowship” per 1,000 cleaned tokens in Computing statements | 2.804 | 0.604 |
| Mean Computing-to-institution cosine similarity using TF-IDF | 0.6829 | 0.6616 |
| Mean Computing-to-institution cosine similarity using sentence embeddings | 0.8500 | 0.7966 |

The lower-scoring group's Computing statements had slightly higher average vocabulary diversity. In this sample, the themes universities returned to, such as doctoral training and funding, offered more insight into the differences between groups than vocabulary diversity alone.

## Approach

Each of the 18 universities contributed two PDFs: a Computing unit statement and an institution-wide statement. I extracted the text, removed formatting artifacts, and normalized term frequencies to account for differences in document length.

- **What did each group emphasize?** I compared words and phrases, counted REF-specific terms, and used a theme dictionary to examine topics such as funding, infrastructure, partnerships, and career development.
- **How closely did the two statements from each university align?** I measured vocabulary overlap using TF-IDF cosine similarity. To compare meaning, I split each document into chunks, encoded them with the sentence-transformer model `all-MiniLM-L6-v2`, averaged the chunk embeddings, and compared the resulting document vectors.

The comparisons are descriptive. The sample is small and all documents follow the same formal genre, which can contribute to high similarity scores. The results cannot establish whether particular wording influenced an assessment score.

## Run the notebook

The notebook includes saved outputs for readers who want to explore the analysis. To reproduce it, you also need the original 36 input PDFs from the course dataset. They are separate from the report and notebook in this repository.

1. In a Python environment, install the notebook dependencies:

   ```bash
   python -m pip install jupyterlab pypdf pandas numpy matplotlib nltk scikit-learn wordcloud sentence-transformers
   ```

2. Place the original PDFs under a local data directory using the folder names expected by the notebook:

   ```text
   env_better_than_kent-sample/unit/
   env_better_than_kent-sample/institution/
   env_worse_than_kent_sample/unit/
   env_worse_than_kent_sample/institution/
   ```

3. Open `NLP_COMP7028_CODE_FINAL.ipynb` in Jupyter. Change **both** definitions of `base_path` from `/courses/COMP7028/Assessment` to the local directory containing those two group folders.
4. Run the cells in order. The first run needs internet access to download the NLTK resources and the sentence-transformer model.
