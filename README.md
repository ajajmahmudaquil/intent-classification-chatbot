<div align="center">

# Intent Classification Chatbot

### A lightweight NLP chatbot built with TensorFlow and Python

One of my earliest machine learning projects exploring Natural Language Processing (NLP), intent classification, and conversational AI.

![Python](https://img.shields.io/badge/Python-3.11.9-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.21.0-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-Deep%20Learning-D00000?style=for-the-badge&logo=keras&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

</div>

---

# Overview

This project is a lightweight **intent classification chatbot** built using **Python** and **TensorFlow**.

The chatbot learns from a custom JSON dataset, classifies user messages into predefined intents, predicts the most relevant intent, and generates an appropriate response with a confidence score.

This project was originally developed as one of my earliest explorations into **Natural Language Processing (NLP)** and **Machine Learning**. Although simple compared to modern LLM-based chatbots, it helped me build a solid understanding of text preprocessing, embeddings, intent classification, and neural network fundamentals.

---

# Features

- Intent Classification using TensorFlow
- Custom JSON Knowledge Base
- Confidence Score Prediction
- Text Tokenization
- Sequence Padding
- Label Encoding
- Dynamic Response Generation
- Easy-to-expand Intent Dataset
- Beginner-friendly Architecture

---

# Technology Stack

| Category | Technology |
|-----------|------------|
| Programming Language | Python |
| Machine Learning | TensorFlow / Keras |
| NLP | Tokenizer, Embedding |
| Dataset | JSON |
| Numerical Computing | NumPy |
| Data Processing | Scikit-Learn |

---

# Project Structure

```text
intent-classification-chatbot/
│
├── chatbot.py
├── intents.json
├── README.md
├── LICENSE
└── .gitignore
```

---

# Model Workflow

```text
                User Input
                     │
                     ▼
              Text Tokenization
                     │
                     ▼
            Sequence Padding
                     │
                     ▼
             Embedding Layer
                     │
                     ▼
       GlobalAveragePooling1D
                     │
                     ▼
          Dense Layer (ReLU)
                     │
                     ▼
          Softmax Classification
                     │
                     ▼
             Predicted Intent
                     │
                     ▼
            Confidence Score
                     │
                     ▼
            Response Selection
```

---

# How It Works

1. Load intents from the JSON dataset.
2. Tokenize all training patterns.
3. Convert text into padded sequences.
4. Encode intent labels.
5. Train a TensorFlow neural network.
6. Predict the user's intent.
7. Calculate the prediction confidence.
8. Return the most appropriate response.

---

# Learning Outcomes

Working on this project helped me understand:

- Natural Language Processing (NLP)
- Intent Classification
- Text Tokenization
- Word Embeddings
- Neural Networks
- Multi-class Classification
- TensorFlow & Keras
- Dataset Preparation
- Confidence-based Prediction

---

# Current Limitations

This project was intentionally kept simple as a learning exercise.

Current limitations include:

- The model is retrained each time the application starts.
- No persistent model saving/loading.
- No confidence threshold for unknown intents.
- Limited text preprocessing.
- Rule-based response selection.

These are areas I plan to improve in future iterations.

---

# Future Improvements

- Save & Load Trained Models
- Better Text Preprocessing
- Unknown Intent Detection
- REST API Integration
- Web-based User Interface
- Model Evaluation Metrics
- Transformer-based NLP Models
- Deployment with FastAPI or Flask

---

# Repository Note

This repository represents one of my earliest machine learning projects.

While my current work focuses on production-grade AI applications, SaaS platforms, and full-stack development, I keep this project public because it documents an important stage of my learning journey and demonstrates the core concepts behind intent classification using TensorFlow.

---

# Requirements

Install the required dependencies:

```bash
pip install tensorflow numpy scikit-learn pyttsx3
```

Run the chatbot:

```bash
python chatbot.py
```

---

# Author

**Ajaj Mahmud Aquil**

Full-Stack Developer • AI • SaaS • Embedded Systems

🌐 Portfolio: [aquils-portfolio](http://portfolio.ajajaquil.dev/)

💻 GitHub: [@ajajmahmudaquil](https://github.com/ajajmahmudaquil)

---

# 📄 License

This project is licensed under the **MIT License**.
