# Mini Decoder-Only Transformer (PyTorch Lightning)

## Overview

This project implements a **Decoder-Only Transformer from scratch** using PyTorch and PyTorch Lightning.
It demonstrates core Transformer concepts such as:

* Token embeddings
* Positional encoding
* Masked self-attention
* Autoregressive text generation

The model is trained on a **toy dataset** and generates the next tokens based on learned patterns.

---

## Features

* Custom tokenization (manual mapping)
* Sinusoidal positional encoding
* Masked self-attention implementation
* Decoder-only Transformer architecture
* Autoregressive inference (next-token prediction)
* Built using PyTorch Lightning for structured training

---

## Tech Stack

* Python
* PyTorch
* PyTorch Lightning

---

## How to Run

### 1. Install dependencies

```
pip install -r requirements.txt
```

### 2. Run the model

```
python main.py
```

---

## Example Output

```
Predicted Tokens:

    awesome
    <EOS>
```

---

## Project Breakdown

### 🔹 Tokenization

A simple word-to-id mapping is used for demonstration.

### 🔹 Positional Encoding

Implements sinusoidal positional encoding to inject sequence order.

### 🔹 Masked Self-Attention

Prevents tokens from attending to future tokens using a triangular mask.

### 🔹 Decoder Architecture

* Embedding layer
* Positional encoding
* Self-attention
* Residual connection
* Fully connected output layer

---

## Future Scope

* Multi-head attention
* Larger datasets
* GPU training support
* Integration with real NLP datasets
* Transformer encoder-decoder extension

---

## Learning Outcome

This project is ideal for understanding:

* How Transformers work internally
* Attention mechanisms
* Sequence modeling basics

---

## Author

MADHURENDRA KUMAR