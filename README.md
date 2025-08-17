# 📌 Text Emotion Classification using Deep Learning

## 📖 Project Overview
This project classifies emotions from text sentences into categories like **joy, sadness, anger, love, fear, surprise**, etc.  
It uses **Keras (TensorFlow backend)** with an **Embedding + Dense Neural Network** model.

---

## 📂 Dataset
The dataset is provided in three files:
`train.txt` → Training data  
`test.txt` → Testing data  
`val.txt` → Validation data  

Each file contains text sentences and their corresponding emotion labels separated by `;`.

Example:
i feel very happy;joy
i am feeling sad;sadness

## ⚙️ Installation
Make sure you have Python (>=3.8) installed. Then install dependencies:

pip install tensorflow pandas scikit-learn numpy

▶️ Usage

# Open the Jupyter Notebook:

jupyter notebook Text_emotion_classification.ipynb


Run all cells to:

Load dataset
Preprocess text
Train the model
Evaluate performance
Predict custom sentences:
predict_emotion("I am very happy today!")
Output: joy

## 📊 Model

Embedding Layer for word representation

Flatten + Dense Layers for classification

Softmax Output for multi-class emotion prediction

## 🧪 Example Predictions
Input: "I am very happy today!"
Output: joy

Input: "I lost my dog yesterday."
Output: sadness

Input: "Why are you so angry?"
Output: anger

## 📁 Project Structure

├── Text_emotion_classification.ipynb   # Main notebook
├── train.txt                           # Training data
├── test.txt                            # Testing data
├── val.txt                             # Validation data
└── README.md                           # Project documentation

## 🚀 Future Work

Improve accuracy using LSTM/GRU models

Use pretrained embeddings (GloVe, Word2Vec, BERT)

Deploy model as a web app with Flask/Streamlit


