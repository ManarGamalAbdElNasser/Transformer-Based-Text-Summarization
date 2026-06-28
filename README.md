# Text Summarization Using Pegasus Transformer

This repository contains a Natural Language Processing (NLP) project for abstractive text summarization using transformer-based models. The project utilizes Google's pre-trained Pegasus model to generate concise summaries while preserving the key information from the original text.

---

## Project Overview

Text summarization is one of the fundamental tasks in Natural Language Processing (NLP). The objective of this project is to automatically generate meaningful and concise summaries from long textual documents using state-of-the-art transformer architectures.

This project implements abstractive text summarization using the pre-trained Pegasus model provided by Hugging Face.

---

## Model Architecture

The project uses:

- **Pegasus (google/pegasus-xsum)**
- Transformer-based encoder-decoder architecture
- Pre-trained sequence-to-sequence summarization model

---

## Libraries Used

- Python
- PyTorch
- Hugging Face Transformers
- SentencePiece

---

## Project Workflow

The workflow consists of the following steps:

1. Loading the pre-trained Pegasus tokenizer and model.
2. Preparing the input text.
3. Tokenizing the input text.
4. Generating summaries using transformer decoding techniques.
5. Decoding and displaying the generated summary.

---

## Example

### Input Text

```text
The government announced new policies to improve education standards across the country.
The policies include increasing teacher training, upgrading school infrastructure,
and introducing new digital learning tools for students.
Experts believe these reforms will enhance learning outcomes in the coming years.
```

### Generated Summary

```text
The government introduced new educational reforms, including teacher training,
school infrastructure improvements, and digital learning tools to enhance future learning outcomes.
```

---

## Technologies Used

- Python
- PyTorch
- Transformers
- Hugging Face
- Pegasus
- NLP

---

## Conclusion

This project demonstrates the effectiveness of transformer-based architectures for abstractive text summarization tasks. The Pegasus model successfully generates concise summaries while preserving the essential information contained in the original text.