**The ‘Testing’ folder contains 3 scripts:**

**_1) Unigrams_**:
  - Test the 4 text classifiers on using:
    - *Term Frequency Inverse Document Frequency (TF-IDF)*
      - *Unigrams* (found to lead to the highest Accuracy and lowest misclassification values during *testing*)
    - *Ten-fold cross validation*
    - *Stratified K-fold sampling*
  - Different tests can be performed for each classifier, adjusting the values of classifier-specific parameters (lines 607-610)
  - The micro-average Accuracy and AUC values (using ROC curves) are calculated, since the *Agg_Reduced.csv.zip* dataset contains a class imbalance.

**_2) Bigrams_**: 
  - Test the same text classifiers via the same techniques but on bigrams
  - The code is identical, except the `ngram_range` in line 583, as part of the *TfidfVectorizer* and the subsequent use of the *TF-IDF* vector

**_3) Trigrams_**:
  - Test the same text classifiers via the same techniques but on trigrams
  - The code is identical, except the `ngram_range` in line 583, as part of the *TfidfVectorizer* and the subsqeuent use of the *TF-IDF* vector

[Back to README](https://github.com/Christopher-Loynes/DisasterDetectionTool/blob/master/README.md)
