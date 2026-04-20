# AI Mentor Tokenizer System

## 📌 Overview

The **AI Mentor Tokenizer System** is a custom tokenizer built for academic and educational text using **SentencePiece (Byte Pair Encoding - BPE)**.
It converts raw textual data into numerical token IDs, which can be used as input for training NLP models and Large Language Models (LLMs).

This project demonstrates the preprocessing pipeline required before training AI language models.

---

## 🚀 Features

* Combines multiple raw text files into a single dataset
* Trains a **BPE tokenizer** using SentencePiece
* Generates tokenizer model and vocabulary
* Converts text into numerical token IDs
* Saves tokenized dataset for model training

---

## 🛠️ Tech Stack

* Python
* SentencePiece
* NumPy

---

## 📂 Project Structure

```
AI_Mentor_Tokenizer_System/
│
├── data/
│   ├── raw/
│   │   └── academic_explanations.txt
│   │
│   └── tokenizer/
│       ├── mentor_tokenizer.model
│       ├── mentor_tokenizer.vocab
│       └── tokenized_dataset.txt
│
├── train_tokenizer.py
├── combined_corpus.txt
└── README.md
```

---

## ⚙️ How to Run

### 1. Install Dependencies

```bash
pip install sentencepiece
```

### 2. Run the Project

```bash
python train_tokenizer.py
```

---

## 📊 Output Files

The script generates the following files:

* **Tokenizer Model:** `mentor_tokenizer.model`
* **Vocabulary File:** `mentor_tokenizer.vocab`
* **Tokenized Dataset:** `tokenized_dataset.txt`

---

## 🔢 Sample Tokenized Output

```
1405 116 494 836 4262 980 395 447 424 59 352 576 5956

1730 669 30 836 2489 336 2435 1781 5972 284 5972 59 2585 169 406 5956

937 902 240 1773 4087 779 64 406 433 182 1432 3906 5956
```

---

## 🧠 Concepts Used

* Tokenization
* Byte Pair Encoding (BPE)
* NLP preprocessing
* Vocabulary generation
* Text-to-token conversion

---

## 🎯 Future Improvements

* Train a full language model using generated tokens
* Add UI for input text tokenization
* Integrate tokenizer with chatbot system
* Support multiple datasets
* Add configurable vocabulary size

---

## 👩‍💻 Author

**Bhoomi Rane**
