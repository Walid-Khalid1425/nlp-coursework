# Natural Language Processing — Course Labs

Weekly labs from my NLP course at Imam Abdulrahman Bin Faisal University (IAU). They go from classic text processing to transformers and retrieval for RAG.

| Lab | Topic | Main tools |
|---|---|---|
| 1 | Intro to NLP, IMDB dataset exploration | NLTK, pandas |
| 2 | Text preprocessing and regular expressions | re, NLTK, spaCy |
| 3 | N-gram language model, tweet generation | NLTK |
| 4 | Sentiment classification with Naive Bayes + TF-IDF (Disneyland reviews) | scikit-learn |
| 5 | Text representation: TF-IDF, cosine similarity, Word2Vec | gensim, scikit-learn |
| 6 | Yelp sentiment with a neural network | PyTorch, gensim |
| 7 | LLMs and the three transformer families | Hugging Face Transformers |
| 8 | Part-of-speech tagging | NLTK, spaCy |
| 9 | Named entity recognition + a custom NER model | spaCy |
| 10 | Intro to machine translation (seq2seq) | TensorFlow |
| 11 | Attention with RNNs | PyTorch |
| 12 | Transformers | Hugging Face Transformers, PyTorch |
| 13 | Information retrieval for RAG: search functions and retrieval approaches | scikit-learn |

## Run

Each lab is a standalone Jupyter notebook. Most datasets download through `kagglehub` inside the notebook; local CSVs are git-ignored.

```bash
pip install nltk spacy scikit-learn gensim torch transformers tensorflow kagglehub pandas matplotlib
```
