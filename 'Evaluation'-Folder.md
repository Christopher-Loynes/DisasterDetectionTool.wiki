## Evaluation 
  - The optimised *Naive Bayes* classifier and best-performing classifier (found to be the *linear SVC*) are assessed further:
    - *Term Frequency Inverse Document Frequency (TF-IDF)*
    - *SMOTE oversampling*
      - *Training data only*
    - *Macro-average AUC scores*
    - *Macro-average Accuracy scores*
    - *Confusion matrices*
    - *Review of misclassified tweets*
    
  - *DBSCAN* algorithm is evaluated using tweets classified by both text classifiers:
    - Performance is evaluated after adjusting `eps` and `min_samples` parameter values
    -  `eps`: radius (input is KM)
    - `min_samples`: minimum number of tweets in specified radius to detect a disaster

After *testing* and *evaluation*, the MSc thesis proposed the use of a *linear SVC* with a `cost` parameter of 0.5 and a *DBSCAN* algorithm with an `eps` value of 20 (20km) and `min_samples` value of 80 (80 tweets). This means a disaster is detected if 80 tweets, classified by the *linear SVC* as belonging to the same disaster-type (e.g. typhoon), are clustered inside a radius of 20km, using coordinates appended to tweets.

## The 'Evaluation’ folder contains 1 script:

**_1) Overall_Evaluation_**:
  - The best variant of the *Naive Bayes* (benchmark) and the *linear SVC* (the best performing classifier from *testing* performed for the MSc thesis) are evaluated on increasingly larger sample subsets
    - Controlled by adjusting the `p` value in line 17 
    - Unigrams are used, based on results obtained during the thesis but can be changed by adjusting the `ngram_range` in line 588. 

  - *SMOTE oversampling*
    - Performed on the training dataset only, not the test dataset
      - Prevent artificially creating a disaster, since the volume of tweets in a specified radius is used for *DBSCAN*
    - No cross-validation is performed (too computationally expensive) 

  - Calculate:
    - Confusion matrices
    - ROC curves
    - Macro-average AUC and macro-average Accuracy values
      - Macro-average calculated, since the problem is multi-classification and *SMOTE oversampling* removes the class imbalance in the *Agg_Reduced* dataset, and misclassified tweets reviewed 

  - *DBSCAN* clustering is performed on classified tweets from both the *Naives Bayes* and *linear SVC* classifiers
    - `Epsilon value` (radius) in line 1002 can be adjusted (this value is for both *Naive Bayes* and *linear SVC*)
    - `Min_density` (number of points in the specified radius) in line 1029 for the *linear SVC* and line 1280 for the *Naive Bayes*, can be adjusted

   - A colour-coded map of the world is generated for each classifier, overlaying the location and the type of disaster detected
   - A .csv export is produced, which contains the location, disaster-type and coordinates of each disaster detected

[Back to README](https://github.com/Christopher-Loynes/DisasterDetectionTool/blob/master/README.md)
