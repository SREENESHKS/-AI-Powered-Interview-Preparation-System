# AI-Powered Interview Preparation System

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-1.28%2B-red)
![License](https://img.shields.io/badge/License-MIT-green)

An intelligent interview preparation platform that automates personalized mock interviews using advanced AI technologies. The system analyzes resumes, generates contextual questions, conducts voice-based interviews, and provides comprehensive feedback.

## 🚀 Features

- **Automated Resume Analysis**: TF-IDF based keyword extraction from PDF resumes
- **Intelligent Question Generation**: Contextual questions using Gemini AI
- **Voice-Enabled Interviews**: Text-to-speech (gTTS) and speech-to-text (Web Speech API)
- **Semantic Answer Evaluation**: Sentence-BERT for multi-dimensional scoring
- **Comprehensive Feedback**: Technical, communication, problem-solving, and cultural fit assessment
- **Real-time Processing**: Streamlit-based web interface with instant feedback

## 🛠️ Tech Stack

### Frontend
- **Streamlit** - Interactive web application framework
- **HTML/CSS** - Custom styling and layout

### Backend & Processing
- **Python 3.8+** - Core application logic
- **PyMuPDF** - PDF text extraction
- **NLTK** - Natural language processing
- **scikit-learn** - TF-IDF implementation

### AI & ML Services
- **Gemini API** - Dynamic question generation
- **Sentence-BERT** - Semantic similarity analysis
- **Google Text-to-Speech (gTTS)** - Voice synthesis
- **Web Speech API** - Speech recognition

### Deployment
- **Streamlit Cloud** - Application hosting
- **python-dotenv** - Environment management

## 📋 System Architecture

The system follows a modular three-tier architecture:
