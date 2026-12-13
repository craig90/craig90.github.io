---
layout: default
title: Transposon Machine Learning
---

[← Back](../)

# Transposon Machine Learning

Transposable elements (TEs) are DNA sequences that can move around a genome. Sorting them into orders (LTR, TIR, Helitron, SINE, LINE, ...) is an important but hard problem in genome annotation due to factors such as mutation and sequence degradation. This project compares several machine-learning approaches to TE classification on the same dataset.

## The pipeline

Each tool expects data in a different format, so most of the work was building Python scripts to turn one dataset with the format (`Sequence_ID, sequence, TE_Order`) into the right input for each one:

- **[TE-Atlas](https://github.com/mirzaahmadi/TE-Atlas):** A feature extraction and Random Forest pipeline. The TE-Atlas pipeline was designed to run on cluster computers and has multiple stages. I modified the pipeline to run locally and to run stages 2 and 3 (the machine learning stages) with direct input instead of relying on output from stage 1. I reused the TE-Atlas feature-extracted datasets for the models in Weka.
- **[Weka](https://sourceforge.net/projects/weka/):** I used TE-Atlas feature extraction to build train and test sets and compared classifiers including Random Forest, J48, LMT, SMO, Naive Bayes, Multilayer Perceptron and IBk.
- **[GLARE](https://code.jgi.doe.gov/NHaas/glare):** I wrote a script to create the FASTA files which GLARE requires and compared its performance against the previous ML models.
- **Custom deep learning model:** a convolutional LSTM network that reads raw sequence directly (up to 4096 bp), written in PyTorch in a Jupyter notebook.

I also handled class imbalance (for example, removing classes with too few samples for some models and using class-weighted loss for the convolutional LSTM), and wrote evaluation scripts that produce accuracy, F1 and confusion matrices.

![Confusion matrix for Random Forest](../assets/images/random_forest_confusion_matrix.png)
<p class="caption">Random Forest, 10-fold cross-validation (Weka)</p>

![Confusion matrix for LSTM](../assets/images/lstm_confusion_matrix.png)
<p class="caption">Convolutional LSTM, 10% validation holdout</p>

The first confusion matrix above shows the 10-fold cross-validation results for Random Forest in Weka, while the second shows the results from a 10% validation holdout on the convolutional LSTM. Random Forest was used as a baseline because it was the model included in TE-Atlas, which I was expanding upon. The training dataset was highly imbalanced and the Random Forest model was not optimized, so it overpredicts the more common classes in the training set and does a poor job of predicting the underrepresented classes. The convolutional LSTM used class-weighted loss, which is why it does a better job of predicting the underrepresented classes, but is also more likely to misclassify more common classes as rarer ones.

On the separate test set, Random Forest accuracy dropped to 28% and the convolutional LSTM accuracy dropped to 37%.

The validation results can't be compared directly because they were measured differently (cross-validation vs validation holdout). Both models were scored on the same test set, but the LSTM had more tuning, so the gap there may not reflect the models themselves.

## What I learned

The biggest lesson: every model's performance dropped sharply from validation to the separate test set, and the cause is most likely the data itself.

Even GLARE, which claims to produce 99% weighted F1 for Order classification on their own test set, struggled to classify certain TE Orders in the test set with which I was provided. Using their pretrained model with my test set produced an accuracy of 53.5% and weighted F1 of 51.8%. I consulted a transposon expert, who concluded that some sequences in my test set were either too short or too long to be representative of the Order they that were labelled as. If the test set contains problems, even the best models are going to have difficulty classifying it.

## Links

- [Source on GitHub](https://github.com/craig90/TransposonMachineLearning)
