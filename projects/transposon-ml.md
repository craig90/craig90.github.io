---
layout: default
title: Transposon Machine Learning
---

[← Back](../)

# Transposon Machine Learning

Transposable elements (TEs) are DNA sequences that can move around a genome. Sorting them into orders (LTR, TIR, Helitron, SINE, LINE, ...) is an important but hard problem in genome annotation due to mutation and sequence degradation. This project compares several machine-learning approaches to TE classification on the same dataset.

## Status
*This project is in progress. Results coming soon.*

## The pipeline

Each tool expects data in a different format, so most of the work was building Python scripts to turn one dataset (`Sequence_ID, sequence, TE_Order`) into the right input for each one:

- **[TE-Atlas](https://github.com/mirzaahmadi/TE-Atlas):** k-mer / feature extraction and Random Forest. The TE-Atlas pipeline was designed to run on cluster computers and has multiple stages. I modified the pipeline to run locally and to run stage 2 and 3 without taking input from stage 1 as stage 1 is not related to machine learning. I reused the TE-Atlas extracted features for the other models.
- **[Weka](https://sourceforge.net/projects/weka/):** I built train and test sets from the TE-Atlas features and compared classifiers including Random Forest, J48, LMT, SMO, Naive Bayes, Multilayer Perceptron and IBk.
- **[GLARE](https://code.jgi.doe.gov/NHaas/glare):** I wrote a scripts to convert the CSVs to FASTA files which GLARE requires and then compare its predictions against the original test set.
- **Custom deep learning model:** a convolutional + LSTM network that reads raw sequence directly (up to 4096 bp), written in PyTorch in a Jupyter notebook.

I also handled class imbalance (for example, removing classes with too few samples for some models and using class-weighted loss for the LSTM), and wrote evaluation scripts that produce accuracy, F1 and confusion matrices.

<!-- TODO: add some results/confusion matrix image:
-->

## What I learned

Data quality matters as much as model selection.

Even GLARE, which produced amazing results on the test set that was used in their paper, struggled to classify certain TE Orders in the test set with which I was provided. This led to consultation with a transposon expert leading to the conclusion that some sequences in my test set were likely highly degraded and some were likely outright mislabeled. If the test set contains problems, even the best models are going to have difficulty classifying it.

## Links

- [Source on GitHub](https://github.com/craig90/TransposonMachineLearning)
