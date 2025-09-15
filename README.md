# 🎬 Movie Recommendation System with Sentiment Analysis

This project is a **Flask-based web application** that recommends movies and performs **sentiment analysis** on IMDB reviews.  
It combines **AJAX-powered search**, **web scraping**, and **machine learning** to deliver personalized recommendations with real-time feedback.

---

## ✨ Features
- 🔍 **Search & Recommend**: Enter a movie name to get similar movies using cosine similarity.  
- 📊 **Sentiment Analysis**: Scrapes IMDB reviews and classifies them as **Positive** or **Negative** using a Naive Bayes model.  
- ⚡ **AJAX Autocomplete**: Instant movie name suggestions while typing.  
- 🎨 **Interactive UI**: Built with HTML, CSS, and JavaScript for a smooth experience.  
- 🧠 **Machine Learning**: Uses `TfidfVectorizer` + `MultinomialNB` trained on movie review datasets.  

---

## 🛠️ Tech Stack
- **Backend**: Python, Flask  
- **Frontend**: HTML, CSS, JavaScript (AJAX)  
- **Libraries**:  
  - `scikit-learn` → ML model (Naive Bayes + TF-IDF)  
  - `BeautifulSoup4` & `requests` → Web scraping IMDB reviews  
  - `pandas`, `numpy` → Data handling  
  - `lxml` → HTML parsing  

---

## 📂 Project Structure
