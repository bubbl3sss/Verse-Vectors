# VERSE-VECTORS

## Overview

Verse Vectors is a Natural Language Processing project that transforms poetry into numerical representations and applies clustering algorithms to uncover latent thematic structures. The goal is to explore whether unsupervised learning can identify meaningful poetic groupings based solely on textual patterns.

## Problem Statement

Poetry is rich, abstract, and emotionally layered. Traditional literary analysis relies on human interpretation. This project investigates whether machine learning techniques—specifically TF-IDF vectorization and KMeans clustering—can detect structural and thematic similarities across poems.
Built for FrostByte 2026 Hackathon, under the theme of
Data Analytics & Big Data – Analyze datasets to generate insights, improve decision-making, or visualize information creatively.

## Dataset

Source: Poetry Foundation Dataset (Kaggle)

Contains poems along with metadata such as poet, title, and other attributes.

Primary column used: poem text

## DATASET LINK: https://www.kaggle.com/datasets/tgdivy/poetry-foundation-poems

## Methodology

Data Cleaning

Removal of null entries

Text normalization

Feature Engineering

Character count

Word count

Lexical richness

Average word length

Text Vectorization

TF-IDF transformation

Stopword removal

Feature limiting

Clustering

KMeans algorithm

Cluster label assignment

Dimensionality Reduction

PCA for 2D visualization

Interpretation

Extraction of top keywords per cluster

Thematic analysis


## Technologies Used

Python

Pandas

Matplotlib

Scikit-learn

NumPy

## Future Improvements

Topic modeling (LDA)

Word embeddings (Word2Vec, BERT)

Sentiment analysis integration

## LINK OF KAGGLE NOTEBOOK: https://www.kaggle.com/code/bubbl3ss/verse-vectors-clustering-poetry
