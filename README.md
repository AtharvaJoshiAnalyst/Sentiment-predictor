---
title: Sentiment Predictor
emoji: 🎭
colorFrom: indigo
colorTo: purple
sdk: docker
app_port: 7860
pinned: false
---

# 🎭 Sentiment Predictor

A sentiment analysis web application that uses multiple machine learning models to analyze text sentiment and compares all models' responses.

## ✨ Features

- **Three Models**: TextBlob, VADER, and BERT transformer (DistilBERT via HuggingFace)
- **Beautiful UI**: Modern, responsive interface with animated background
- **Real-time Analysis**: Instant sentiment prediction

## 🛠️ Technologies Used

- Flask (Python)
- TextBlob, VADER, DistilBERT
- HTML, CSS, JavaScript

## 📦 Local Setup

```bash
git clone https://github.com/AtharvaJoshiAnalyst/sentiment-predictor.git
cd sentiment-predictor
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
python sentiment_predictor.py
```

Visit: http://localhost:5000

## 📝 License

MIT License
