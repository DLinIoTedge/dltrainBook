# Tamil-to-English Translation: A Toy LSTM Example

## Overview

This notebook demonstrates a basic **Tamil-to-English language translation model** using a sequence-to-sequence (Seq2Seq) architecture with Long Short-Term Memory (LSTM) networks in TensorFlow.

The objective is to illustrate how an encoder–decoder architecture learns a mapping between sentences in two languages. The example uses a small, synthetically generated dataset so that the complete training and inference workflow can be explored easily.

This is an educational toy example, not a general-purpose machine translation system.

## Notebook

[`Edge/LSTM/Dec27Y26tamil2englishV1.ipynb`](Edge/LSTM/Dec27Y26tamil2englishV1.ipynb)

## Model Architecture

The implementation consists of:

- **Encoder:** LSTM network that processes the Tamil input sequence.
- **Decoder:** LSTM network that generates the corresponding English output sequence.
- **Embedding layer:** Converts input and output word indices into dense vector representations.
- **Output layer:** Produces the probability distribution over the English vocabulary.

The encoder and decoder each use 64 LSTM units.

## Dataset

The experiment uses 24 generated Tamil-English sentence pairs.

| Property | Value |
|---|---:|
| Number of sentence pairs | 24 |
| Tamil vocabulary size | 15 |
| English vocabulary size | 11 |
| Words per sentence | 3 |
| Embedding dimension | 32 |

The dataset is deliberately small and uses simple sentence structures to make the learning process easier to understand.

## Training Configuration

| Parameter | Value |
|---|---:|
| Framework | TensorFlow 2.22.0 |
| Architecture | Seq2Seq LSTM |
| Encoder units | 64 |
| Decoder units | 64 |
| Embedding dimension | 32 |
| Optimizer | Adam |
| Learning rate | 0.01 |
| Epochs | 500 |
| Batch size | 8 |
| Trainable parameters | 51,469 |

## Example Translations

The following examples illustrate the input-output mappings used in the experiment.

| Tamil input | English output |
|---|---|
| நான் தண்ணீர் குடிக்கிறேன் | I drink water |
| நீ பால் குடிக்கிறாய் | you drink milk |
| அவன் உணவு சாப்பிடுகிறான் | he eats food |
| அவள் தண்ணீர் குடிக்கிறாள் | she drinks water |

## Training Results

The experiment achieved:

- Training accuracy: **100%**
- Final training loss: approximately **0.0000626**

These results demonstrate that the model can learn the mappings in this small dataset.

**Important:** The 100% accuracy is training accuracy on only 24 generated sentence pairs. It does not establish generalization to unseen Tamil sentences, different grammatical structures, or unrestricted translation.

## What This Example Demonstrates

This notebook provides an opportunity to explore:

1. Tokenization and vocabulary construction for two languages.
2. Word embeddings and sequence representations.
3. Encoder–decoder architecture using LSTM networks.
4. Training a neural network for sequence-to-sequence learning.
5. Generating English output from Tamil input.
6. Examining encoder representations and interpolation in the learned latent space.

## Software Requirements

- Python
- TensorFlow 2.22.0
- Jupyter Notebook

## Purpose

The purpose of this experiment is to provide a compact, reproducible starting point for understanding neural machine translation.

Although the example is intentionally small, it illustrates the fundamental idea: a neural network can learn a relationship between input and output sequences through training.

Further work would require a substantially larger and more diverse parallel corpus, appropriate validation and test datasets, and evaluation using established machine translation metrics.

---

**Author:** S. Jayakumar, Ph.D.  
**Repository:** [DLinIoTedge/dltrainBook](https://github.com/DLinIoTedge/dltrainBook)
