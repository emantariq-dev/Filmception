# Filmception – AI Movie Genre Classifier & Multilingual Audio

---

## 🔹 Description

**Filmception** is an AI-powered movie classification system with multilingual support.  

The system allows users to:  
- Clean and process movie summaries.  
- Predict multiple genres per movie using DistilBERT.  
- Translate summaries into Urdu, Arabic, and Korean.  
- Convert translations into audio using Text-to-Speech (TTS).  
- Interact via a Tkinter GUI for real-time prediction and playback.  

This project demonstrates how AI and NLP can enhance content **accessibility, personalization, and classification** in multimedia datasets.

---

## 🔹 Features

- **Multi-Label Genre Prediction**  
  Predict multiple genres per movie using a fine-tuned DistilBERT model.

- **Multilingual Translation & Audio**  
  Translate summaries and generate `.mp3` audio files in Urdu, Arabic, and Korean.

- **Interactive GUI**  
  Enter a movie summary, get genre predictions, and play audio translations.

- **Robust Data Preprocessing**  
  Includes text cleaning, tokenization, lemmatization, rare genre filtering, and train-test splitting.

- **F1-Tuned Thresholds**  
  Optimized per-genre thresholds for better predictions on minority genres.

---

## 🔹 Tech Stack

- **Programming Language:** Python 3.8+  
- **Deep Learning:** PyTorch, Hugging Face Transformers (DistilBERT)  
- **Data Processing:** Pandas, Numpy, NLTK, Scikit-learn  
- **Translation & TTS:** deep-translator, gTTS, playsound  
- **GUI Framework:** Tkinter  
- **Visualization (optional):** Matplotlib, Seaborn

---

## 🔹 Installation

1. Clone the repository:  
```bash
git clone https://github.com/emantariq-dev/Filmception.git
cd Filmception
pip install -r requirements.txt
import nltk
nltk.download('punkt')
nltk.download('stopwords')
nltk.download('wordnet')
python Filmception.py