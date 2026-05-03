# Claim Validation through Evidence Retrieval

A natural language processing project focused on verifying textual claims by retrieving relevant evidence and classifying whether the claim is **supported**, **refuted**, **not enough information**, or **disputed**.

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

> “X is true.”

The system must:

1. Retrieve the most relevant evidence passages from a corpus
2. Understand the relationship between claim and evidence
3. Predict one of four labels:

- **Supports**
- **Refutes**
- **Not Enough Info**
- **Disputed**

---

## Pipeline Architecture

```text
Claim Input
   ↓
BM25 Retrieval (Top 500 Evidence)
   ↓
Sentence-BERT Re-ranking (Top 50 Evidence)
   ↓
BERT Cross-Encoder Classification
   ↓
Final Label + Top Supporting Evidence
