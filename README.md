# Claim Validation through Evidence Retrieval

A natural language processing project focused on verifying textual claims by retrieving relevant evidence and classifying whether the claim is supported, refuted, not enough information, or disputed.

This project combines classical information retrieval with modern transformer models to build an efficient and effective fact-checking pipeline.

---

## Overview

In an age where misinformation spreads rapidly online, automated claim verification has become increasingly important.

Traditional approaches often rely on keyword matching or manual checking, which can be inaccurate or difficult to scale. This project explores a stronger hybrid solution that combines:

- Fast lexical retrieval
- Semantic understanding
- Transformer-based reasoning

The result is a multi-stage system that balances speed, relevance, and classification performance.

---

## Problem Statement

Given a natural language claim:

"X is true."

The system must:

1. Retrieve the most relevant evidence passages from a corpus
2. Understand the relationship between claim and evidence
3. Predict one of four labels:

- Supports
- Refutes
- Not Enough Info
- Disputed

---

## Pipeline Architecture

Claim Input
-> BM25 Retrieval (Top 500 Evidence)
-> Sentence-BERT Re-ranking (Top 50 Evidence)
-> BERT Cross-Encoder Classification
-> Final Label + Top Supporting Evidence

---

## Methods Used

1. BM25 Retrieval

Used BM25 as the first-stage sparse retriever to efficiently search a large evidence database.

Why BM25?

- Fast and scalable
- Strong keyword matching
- High recall for candidate retrieval

Best Configuration:
k1 = 0.7
b = 0.7

Best Recall:
0.7468

---

2. Semantic Re-ranking with Sentence-BERT

Used all-MiniLM-L6-v2 Sentence-BERT embeddings to compare semantic similarity between claims and evidence.

Cosine similarity was used to re-rank the top BM25 results and keep the most relevant 50 passages.

---

3. Cross-Encoder Classification

A BERT cross-encoder was fine-tuned to classify the relationship between claim and evidence.

Labels:
- Supports
- Refutes
- Not Enough Info
- Disputed

---

## Results

Development Set

BM25 + SBERT + Cross-Encoder:
F1 = 0.15
Accuracy = 0.98
Harmonic Mean = 0.26

RNN Baseline:
F1 = 0.03
Accuracy = 0.27

LSTM Baseline:
F1 = 0.04
Accuracy = 0.27

Test Set

BM25 + SBERT + Cross-Encoder:
F1 = 0.16
Accuracy = 0.55
Harmonic Mean = 0.25

---

## Key Findings

- Hybrid models significantly outperformed classical baselines
- Retrieval quality strongly affected final performance
- Transformer models outperformed RNN and LSTM approaches

---

## Tools & Frameworks

Python
PyTorch
Hugging Face Transformers
SentenceTransformers
BM25
Google Colab (T4 GPU)

---

## My Contribution

Participated in project discussions, researched suitable methods for the task, and contributed to report writing and final analysis.

---

## Takeaway

This project demonstrates that strong practical NLP systems can be built by combining:

- efficient classical retrieval
- semantic ranking
- transformer-based reasoning

to create solutions that are both effective and deployable.
