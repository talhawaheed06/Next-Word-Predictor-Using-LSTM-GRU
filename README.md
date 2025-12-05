# 🚀 Next-Word Predictor Using LSTM & GRU

![Python](https://img.shields.io/badge/Python-3.x-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-orange)
![Status](https://img.shields.io/badge/Project-Active-brightgreen)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

A deep-learning based **next-word prediction model** built using **LSTM** (Long Short-Term Memory) and **GRU** architectures.
Given an input text sequence, the model predicts the **most likely next word**, enabling applications such as autocomplete, text generation, and intelligent assistants.

---

## 📌 Features

* ✔️ Trainable on any custom text dataset
* ✔️ LSTM and GRU architectures for comparison
* ✔️ Saved models (`.h5`) for instant inference
* ✔️ Tokenizer included (pickle)
* ✔️ Jupyter notebook for experiments
* ✔️ Modular and easy to extend

---

## 📂 Repository Structure

```
Next-Word-Predictor-Using-LSTM-GRU/
│
├── app.py                                      # Script to run predictions
├── experiments.ipynb                            # Training + preprocessing notebook
├── hamlet.txt                                   # Sample dataset
├── next_word_lstm.h5                            # Trained LSTM model
├── next_word_lstm_model_with_early_stopping.h5  # Model with EarlyStopping
├── tokenizer.pickle                              # Tokenizer used for sequences
├── requirements.txt                              # Required Python packages
└── README.md
```

---

## 🔧 Installation

### 1. Clone the repository

```bash
git clone https://github.com/talhawaheed06/Next-Word-Predictor-Using-LSTM-GRU.git
cd Next-Word-Predictor-Using-LSTM-GRU
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 📊 How It Works

This project uses a **Recurrent Neural Network (RNN)** architecture to learn sequential patterns in text.

### ✔ Tokenization

Text is converted into sequences of integers.

### ✔ Model Options

* **LSTM** — remembers long-term dependencies
* **GRU** — faster training, fewer parameters

### ✔ Training

The model is trained to predict the next word using a sliding window approach.

### ✔ Prediction

Given input text → preprocess → model predicts → highest probability word returned.

---

## ▶️ Usage

### **Run the prediction script**

```bash
python app.py
```

### **Example (inside script)**

```python
from tensorflow.keras.models import load_model
import pickle
import numpy as np

model = load_model("next_word_lstm_model_with_early_stopping.h5")
tokenizer = pickle.load(open("tokenizer.pickle", "rb"))

input_text = "Once upon a"
predicted_word = predict_next_word(input_text, model, tokenizer)
print("Predicted next word:", predicted_word)
```

---

## 🧠 Model Architecture (LSTM Example)

```text
Embedding Layer
↓
LSTM (256 units)
↓
Dropout
↓
Dense Layer (Softmax)
```

EarlyStopping is used to prevent overfitting.

---

## 📈 Training Your Own Model

To train on your own dataset:

1. Replace `hamlet.txt` with your text corpus
2. Open and run `experiments.ipynb`
3. The notebook handles:

   * Tokenizing
   * Sequence creation
   * Model definition
   * Training and saving
   * Evaluating

---

## 🔌 Customization Ideas

* Add **Bidirectional LSTM**
* Provide **top-k predictions** instead of single output
* Build a **web app UI** using Streamlit / Next.js
* Integrate with a dataset loader (Wikipedia, BooksCorpus, etc.)
* Add perplexity or accuracy metrics

---

## 🤝 Contributing

Pull requests are welcome!
If you find bugs or want to add improvements, feel free to open an issue.

---

## 📄 License

This project is licensed under the **MIT License**.
(You can change this if needed.)

---

