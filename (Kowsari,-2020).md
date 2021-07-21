Código Fonte e Documentação do artigo

[Fonte Git](https://github.com/kk7nc/Text_Classification)

# Fases da Classificação de Texto

![Fases da Classificação de Texto](https://github.com/kk7nc/Text_Classification/blob/master/docs/pic/OverviewTextClassification.png)

* Feature Selection
* Dimensionality Reduction
  cheaper don't performe, 
* Classification
  Levels --> Document, paragraph, sentence, sub-sentence.
  Simplest: LR and NBC
  SVM is the baseline.
  Conditional Random Fields --> Document Summarization and automatic keyword extraction.
  Deep Learning --> Model Complextity abstraction and non-linear relationships
* Evaluation
## Applications
  Filtering, information retrieve, search engine, document organization, knowledge management, recommender systems

## Definition: Documents D = {X1, X2, Xn } with s sentences, ws words and lw letters.  Each D is labeled with a class c from K values.
![Document](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.urw.com%2FNEWS%2Fall-documents&psig=AOvVaw0AJ5BWbilP-rUDO0zcDacp&ust=1626961117092000&source=images&cd=vfe&ved=0CAsQjRxqFwoTCIDtrrSk9PECFQAAAAAdAAAAABAD)


# Text and Document Feature Extraction
## Text Cleaning and Pre-processing
| Tool | Description | Example |
|---|---|---|
| Tokenization | Break sentence to words. | This is good ploce to work 4U! -->  (This, is, good, ploce, to, work, 4U, !) |
| Stop Words | Words without relevance or with high frequency.  They are removed from sentence. | (This, is, good, ploce, work, , 4U, !) |
| Capitalization | The word is the same, but write in different form.  Convert to lower. Sometimes is necessary (US,us) | (this, is, good, ploce, work, 4u, !) |
| Slangs and abbreviation | Text anomalies, convert to formal | (this, is, good, ploce, work, for, you, !) for is stop word. (this, is, good, ploce, work, you, !) |
| Noise Removal | Punctuations, special characters (important for humans, poor for algorithms) | (this, is, good, ploce, work, you) |
| Spelling Correction | (hashing bases, context sensitive spelling, Trie and Damerau-Levenshtein distance bigram) | (this, is, good, place, work, you) |
| Stemming | modified word to obtain variant work form using different linguistic processes such affication (addition of affixes for examle) (Plural forms, verb variant) | works --> work |
| Lemmatization | proccess to obtain lemma (extract suffic for example) | study --> stud |
## Syntatic word representation
### N-Gram order words.
### BOW 
--> Bag of Features or Frequency (BOF) Word count, orderless.  scalability problem.
      This is good/is this good --> same vector.
## Syntactic N-Gram
### Weighted Words
### Term frequency 
count word frequency and weighted by some criteria, log, bin 
        problem - dominated words.
        ignore order and words relationship
### Term Frequency-Inverse Document Frequency
        W(d,t) = TF(d,t)*log(N/df(t))
        TF improves RECALL and IDF improves precision.
        problem words similarity solve with word embedding (similarity and part of speech tagging)

## Word Embedding
      in BoW airplane and plane are orthogonal.  To solve --> Continous Bag of Words (CBOW) and Skip Gram are based on inner product.
      WE is a featuring learning.  Map wordsto a N-dimensional vector.  More commun Word2vec, glove and fasttext.
### Word2Vec
         Use shallow neural network 2 hidden layers.  corpus and context.  maximize arg max pi w e T ( pi c e c(w) p(c| w,theta)).  T text, theta parameter.
### Global Vectors for Word Representation (GloVe)
word 2 vec pre trained on some big datas
### FastText
        map word to BoL bag of letters based on ngrams.  Created from wiki more than 294 languagens.
### Contextualized Word Representations
        context2vec, use bidirectional LSTM
LImitations: Docuuments coherent difficult.
    Comparison of Feature Extraction Techniques
# Dimensionality Reduction
## Principal Component Analysis (PCA)
    identify a subspace in which daa is approximately lies.  Preserve as much variability.  
## Kernel PCA 
## Independent Components Analysis ICA
## Linear Discriminant Analysis (LDA)
## Non-negative Matrix Factorization (NMF)
## Random Projection
## Autoencoder
## T-distributed Stochastic Neighbor Embedding (T-SNE)
# Text Classification Techniques
## Rocchio classification
## Boosting 
## Bagging
## Naive Bayes Classifier
## K-nearest Neighbor
## Support Vector Machine (SVM)
## Decision Tree
## Random Forest
## Conditional Random Field (CRF)
## Deep Learning
### Deep Neural Networks
### Recurrent Neural Networks (RNN)
### Gated Recurrent Unit (GRU)
### Long Short-Term Memory (LSTM)
### Convolutional Neural Networks (CNN)
### Hierarchical Attention Networks
### Recurrent Convolutional Neural Networks (RCNN)
### Random Multimodel Deep Learning (RMDL)
### Hierarchical Deep Learning for Text (HDLTex)
  Comparison Text Classification Algorithms
Evaluation
  F1 Score
  Matthew correlation coefficient (MCC)
  Receiver operating characteristics (ROC)
  Area Under Curve (AUC)




