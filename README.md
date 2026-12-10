# Filmception – AI Movie Genre Classifier & Multilingual Audio

## Overview

Filmception is an AI-powered movie genre classification system that uses Natural Language Processing (NLP) to analyze movie summaries and predict their associated genres. It uses a fine-tuned DistilBERT model for multi-label genre classification and provides multilingual translation and text-to-speech functionality to make movie summaries more accessible.

The application combines text preprocessing, transformer-based classification, translation, audio generation, and a desktop graphical interface into one workflow.

## Key Features

### Multi-Label Movie Genre Classification
- Uses a fine-tuned DistilBERT model to analyze movie summaries.
- Predicts multiple genres for a single movie rather than assigning only one category.
- Applies optimized, genre-specific prediction thresholds to improve classification performance, including for less frequent genres.

### Text Preprocessing
- Cleans and normalizes movie summaries before model input.
- Performs tokenization and lemmatization.
- Filters infrequent genres during dataset preparation.
- Supports train-test splitting for model development and evaluation.

### Multilingual Translation
- Translates movie summaries into:
  - Urdu
  - Arabic
  - Korean
- Provides translated text alongside the original summary.

### Text-to-Speech Audio Generation
- Converts translated summaries into MP3 audio files.
- Uses Google Text-to-Speech (gTTS) to generate spoken output.
- Supports audio playback through the application interface.

### Interactive Desktop Application
- Provides a Tkinter-based graphical user interface.
- Allows users to enter movie summaries and obtain genre predictions.
- Integrates classification, translation, and audio playback into a single application workflow.

## Application Workflow

1. **Input:** The user enters a movie summary through the desktop interface.
2. **Preprocessing:** The text is cleaned and prepared for model inference.
3. **Tokenization:** The processed summary is tokenized for DistilBERT.
4. **Genre Prediction:** The trained model generates multi-label genre predictions using optimized thresholds.
5. **Translation:** The summary can be translated into Urdu, Arabic, or Korean.
6. **Audio Generation:** The translated text is converted into MP3 audio.
7. **Playback:** The generated audio can be played through the application.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python 3.8+ |
| Deep Learning | PyTorch |
| NLP Model | Hugging Face Transformers, DistilBERT |
| Data Processing | Pandas, NumPy |
| Text Processing | NLTK |
| Machine Learning Utilities | Scikit-learn |
| Translation | deep-translator |
| Text-to-Speech | gTTS |
| Audio Playback | playsound |
| GUI | Tkinter |
| Visualization | Matplotlib, Seaborn |

## Installation and Setup

### Prerequisites

- Python 3.8 or later
- Git
- Internet connection for translation and text-to-speech services

### 1. Clone the Repository

```bash
git clone https://github.com/emantariq-dev/Filmception.git
cd Filmception
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Download NLTK Resources

Run the following commands in Python to download the required NLTK datasets:

```python
import nltk

nltk.download('punkt')
nltk.download('stopwords')
nltk.download('wordnet')
```

### 4. Run the Application

```bash
python Filmception.py
```

## Machine Learning Approach

Filmception uses DistilBERT, a transformer-based language model, to understand the context of movie summaries and perform multi-label genre classification.

Unlike single-label classification, where each movie is assigned one genre, multi-label classification allows a movie to belong to several genres simultaneously.

The project also uses genre-specific prediction thresholds optimized around F1-score performance. This provides more flexibility than applying one fixed threshold to every genre, particularly when dealing with class imbalance.

## Project Scope

Filmception brings together several AI and application-development components:

- Transformer-based NLP and multi-label text classification.
- Text cleaning and dataset preparation.
- Model prediction threshold optimization.
- Multilingual text translation.
- Text-to-speech audio generation.
- Desktop application development with Tkinter.

The project demonstrates how NLP models can be integrated with translation and speech technologies to build an interactive application for movie content classification and accessibility.
