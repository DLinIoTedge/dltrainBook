# Tamil-to-English Translation: A Toy LSTM Example

## Overview

Application demonstrates a basic **Tamil-to-English language translation model** using a sequence-to-sequence (Seq2Seq) architecture with Long Short-Term Memory (LSTM) networks in TensorFlow.

The objective is to illustrate how an encoder–decoder architecture learns a mapping between sentences in two languages. The example uses a small, synthetically generated dataset so that the complete training and inference workflow can be explored easily. This is an educational toy example, not a general-purpose machine translation system.

## Tamil–English Vocabulary and Sentence Construction
### 1. Vocabulary

The toy example uses 15 distinct Tamil word forms and 11 distinct English words.

| Category | Tamil vocabulary | English vocabulary |
|---|---|---|
| Pronouns | நான், நீ, அவன், அவள் | I, you, he, she |
| Objects | தண்ணீர், பால், உணவு | water, milk, food |
| Verbs | குடிக்கிறேன், குடிக்கிறாய், குடிக்கிறான், குடிக்கிறாள் | drink, drinks |
|  | சாப்பிடுகிறேன், சாப்பிடுகிறாய், சாப்பிடுகிறான், சாப்பிடுகிறாள் | eat, eats |

**Vocabulary notes:**

- The Tamil vocabulary contains 4 pronouns, 3 objects and 8 verb forms? 
- The English vocabulary contains 4 pronouns, 3 objects and 2 distinct verbs.
- Tamil verb forms change according to the subject.
- English verbs are represented using their base forms in this vocabulary table. In actual sentences, English third-person singular verbs take the appropriate inflection, such as *drinks* and *eats*.

### 2. Sentence Construction Rules

Every sentence in this toy example contains exactly three words.

| Language | Sentence structure |
|---|---|
| Tamil | Subject + Object + Verb |
| English | Subject + Verb + Object |

This illustrates the difference in the usual word order between Tamil and English.

### 3. Example Sentence Pairs

| No. | Tamil sentence | English sentence |
|---:|---|---|
| 1 | நான் தண்ணீர் குடிக்கிறேன் | I drink water |
| 2 | நான் பால் குடிக்கிறேன் | I drink milk |
| 3 | நான் உணவு சாப்பிடுகிறேன் | I eat food |
| 4 | நீ தண்ணீர் குடிக்கிறாய் | you drink water |
| 5 | நீ பால் குடிக்கிறாய் | you drink milk |
| 6 | நீ உணவு சாப்பிடுகிறாய் | you eat food |
| 7 | அவன் தண்ணீர் குடிக்கிறான் | he drinks water |
| 8 | அவன் பால் குடிக்கிறான் | he drinks milk |
| 9 | அவன் உணவு சாப்பிடுகிறான் | he eats food |
| 10 | அவள் தண்ணீர் குடிக்கிறாள் | she drinks water |
| 11 | அவள் பால் குடிக்கிறாள் | she drinks milk |
| 12 | அவள் உணவு சாப்பிடுகிறாள் | she eats food |

### 4. Notes on the Toy Dataset

1. Each sentence contains exactly three words.
2. The Tamil sentence follows Subject–Object–Verb (SOV) ordering.
3. The English sentence follows Subject–Verb–Object (SVO) ordering.
4. Tamil verb forms encode subject-related grammatical information.
5. English verb forms also change for third-person singular subjects.
6. The dataset is intentionally small and uses simple sentence patterns to demonstrate sequence-to-sequence learning.

**Scope:** This is a controlled educational example. It demonstrates basic sequence mapping and word-order differences; it does not represent the full grammar or vocabulary of either language.

**Dataset consistency:** The 12 sentence pairs listed above are illustrative. The final README should reproduce the actual 24 sentence pairs and vocabulary used in the notebook.
 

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



###   Model Configuration

| Parameter | Value |
|---|---:|
| TensorFlow version | 2.22.0 |
| Number of sentence pairs | 24 |
| Tamil vocabulary size | 15 |
| English vocabulary size | 11 |
| Sentence length | 3 words |
| Embedding dimension | 32 |
| Encoder LSTM units | 64 |
| Decoder LSTM units | 64 |
| Total trainable parameters | 51,469 |
| Training epochs | 500 |
| Batch size | 8 |

###   Model Summary

The model uses an encoder–decoder architecture:

- **Encoder:** Tamil input → Embedding → LSTM
- **Decoder:** English input → Embedding → LSTM
- **Output:** Dense layer with 13 output classes at each of the three time steps.

The encoder produces two latent-state vectors:

- Hidden state: \(h \in \mathbb{R}^{1 \times 64}\)
- Cell state: \(c \in \mathbb{R}^{1 \times 64}\)

These states initialise the decoder.

###   Training Results

| Metric | Result |
|---|---:|
| Final training loss | 0.0000625592 |
| Final training accuracy | 100% |

###   Translation Results

| Tamil input | Expected English output |
|---|---|
| நான் தண்ணீர் குடிக்கிறேன் | I drink water |
| நீ பால் குடிக்கிறாய் | you drink milk |
| அவன் உணவு சாப்பிடுகிறான் | he eats food |
| அவள் தண்ணீர் குடிக்கிறாள் | she drinks water |

For each input sentence, the encoder produces hidden and cell states of shape `(1, 64)`.

| Model parameter | Value |
|---|---:|
| Trainable parameters | 51,469 |
| Raw parameter storage (FP32) | 201.05 KB |
| Saved Keras model size | 647.96 KB (0.633 MB) |

### 3. Model Architecture and Layer Details

The model uses an encoder–decoder LSTM architecture with separate embedding layers for Tamil and English.

| Layer | Type | Output Shape | Parameters |
|---|---|---|---:|
| `tamil_input` | InputLayer | `(None, 3)` | 0 |
| `english_input` | InputLayer | `(None, 3)` | 0 |
| `tamil_embedding` | Embedding | `(None, 3, 32)` | 544 |
| `english_embedding` | Embedding | `(None, 3, 32)` | 416 |
| `encoder_lstm` | LSTM | `(None, 64)` × 2 | 24,832 |
| `decoder_lstm` | LSTM | `(None, 3, 64)` + two states | 24,832 |
| `english_output` | Dense | `(None, 3, 13)` | 845 |
| **Total** | | | **51,469** |

### 4. Layer Descriptions

| Layer | Description |
|---|---|
| Tamil Input | Accepts a sequence of three Tamil word IDs. |
| Tamil Embedding | Converts each Tamil word ID into a 32-dimensional vector. |
| Encoder LSTM | Processes the Tamil sequence and produces a 64-dimensional hidden state and a 64-dimensional cell state. |
| English Input | Accepts the shifted English target sequence used during training. |
| English Embedding | Converts English word IDs into 32-dimensional vectors. |
| Decoder LSTM | Uses the encoder's hidden and cell states to generate a sequence of 64-dimensional output vectors. |
| English Output | A Dense layer produces 13 output scores at each time step, corresponding to the English vocabulary and special tokens. |

### 5. Parameter Calculation

| Layer | Calculation | Parameters |
|---|---|---:|
| Tamil Embedding | 17 × 32 | 544 |
| English Embedding | 13 × 32 | 416 |
| Encoder LSTM | 4 × 64 × (32 + 64 + 1) | 24,832 |
| Decoder LSTM | 4 × 64 × (32 + 64 + 1) | 24,832 |
| Dense Output | 64 × 13 + 13 | 845 |
| **Total** | | **51,469** |

**Note:** The encoder returns its final hidden and cell states. The decoder returns its sequence output along with its updated hidden and cell states. The parameter calculations include special-token slots in the vocabulary sizes.

**Note:** The 100% accuracy is the training accuracy obtained on the 24 generated sentence pairs. It demonstrates that this small model has learned the training examples; it does not establish generalisation to unseen Tamil sentences.
## Purpose

The purpose of this experiment is to provide a compact, reproducible starting point for understanding neural machine translation.

Although the example is intentionally small, it illustrates the fundamental idea: a neural network can learn a relationship between input and output sequences through training.

Further work would require a substantially larger and more diverse parallel corpus, appropriate validation and test datasets, and evaluation using established machine translation metrics.

---

