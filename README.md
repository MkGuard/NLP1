# NLP Assignment 1

Two NLP tasks: Word2Vec embeddings on Shakespeare corpus and SMS spam classification.

## Tasks

### Task 1 — Word2Vec (Shakespeare)
- Tokenizes ~62 000 sentences from the Complete Works of William Shakespeare
- Trains a Skip-gram Word2Vec model (`vector_size=100`, `window=5`)
- Evaluates word similarity (king, love, man) and analogies (king − man + woman = queen)

### Task 2 — SMS Spam Classification
- Dataset: [SMS Spam Collection](https://raw.githubusercontent.com/justmarkham/pycon-2016-tutorial/master/data/sms.tsv) (5 572 messages, 747 spam / 4 825 ham)
- Features: TF-IDF vectorization
- Model: Multinomial Naive Bayes
- Split: 70% train / 15% val / 15% test
- Test accuracy: **96%**, Spam F1: **0.83**

## Setup

```bash
pip install -r requirements.txt
```

### Data

The Shakespeare corpus is not included in the repo (5.5 MB). Download it from Project Gutenberg and save as `shakespeare.txt` in the project root:

```
https://www.gutenberg.org/files/100/100-0.txt
```

The SMS dataset is fetched automatically from GitHub inside the notebook (no manual download needed).

## Running

Open `asik1.ipynb` in Jupyter and run all cells top to bottom.  
Generated files (`shakespeare_word2vec.model`, `shakespeare_vectors.txt`) will be created automatically.

## Files

| File | Description |
|------|-------------|
| `asik1.ipynb` | Main notebook (both tasks) |
| `asik1ReportNLP_Ulan.pdf` | Written report |
| `requirements.txt` | Python dependencies |
