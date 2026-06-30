# # 🎬 Netflix Movie Recommendation System

A Machine Learning-based Netflix Movie Recommendation System that suggests movies and TV shows similar to a user's selection. The project combines **Python, SQL, Machine Learning, Data Analysis, and Streamlit** to build an end-to-end recommendation engine.

---

## 📌 Project Overview

The Netflix Movie Recommendation System helps users discover new movies and TV shows based on content similarity. The recommendation engine analyzes information such as title, cast, director, genre, and description to identify similar content and provide personalized suggestions.

This project demonstrates the complete machine learning workflow, including:

* Data Collection and Cleaning
* SQL Database Integration
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Machine Learning Model Development
* Recommendation Generation
* Web Application Deployment using Streamlit

---

## 🚀 Features

* Recommend similar movies and TV shows
* Content-based recommendation system
* SQL database integration
* Interactive Streamlit web application
* Data visualization and exploratory analysis
* Fast recommendations using Cosine Similarity
* Clean and user-friendly interface

---

## 🛠️ Tech Stack

### Programming Language

* Python

### Libraries & Frameworks

* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Streamlit
* Pickle

### Database

* SQLite / MySQL

### Machine Learning Techniques

* TF-IDF Vectorization
* Cosine Similarity
* Content-Based Filtering

---

## 📂 Dataset

Dataset: Netflix Titles Dataset

The dataset contains information about Netflix movies and TV shows, including:

* Show ID
* Title
* Type
* Director
* Cast
* Country
* Release Year
* Rating
* Duration
* Genre
* Description

Dataset Size:

* Approximately 8,800+ records

---

## 📁 Project Structure

```text
Netflix-Recommendation-System/

│
├── dataset/
│   └── netflix_titles.csv
│
├── notebook/
│   └── EDA.ipynb
│
├── app.py
├── recommendation.py
├── movies.pkl
├── similarity.pkl
├── netflix.db
├── requirements.txt
├── README.md
│
└── images/
```

---

## ⚙️ Project Workflow

```text
Netflix Dataset
        │
        ▼
Data Cleaning
        │
        ▼
SQL Database Storage
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Feature Engineering
        │
        ▼
TF-IDF Vectorization
        │
        ▼
Cosine Similarity Calculation
        │
        ▼
Recommendation Engine
        │
        ▼
Streamlit Web Application
```

---

## 📊 Exploratory Data Analysis

The project includes:

* Distribution of Movies vs TV Shows
* Release Year Trends
* Genre Analysis
* Country-wise Content Distribution
* Ratings Analysis

Visualization tools used:

* Matplotlib
* Pandas Visualization

---

## 🤖 Machine Learning Approach

### Content-Based Recommendation System

The recommendation engine uses content information from:

* Title
* Director
* Cast
* Genre
* Description

### TF-IDF Vectorization

Text features are transformed into numerical vectors using TF-IDF (Term Frequency-Inverse Document Frequency).

### Cosine Similarity

Cosine Similarity is used to calculate the similarity score between movies and recommend the most relevant content.

---

## 🗄️ SQL Integration

The cleaned Netflix dataset is stored in a SQL database to perform analytical queries.

Example Queries:

### Movies Released After 2018

```sql
SELECT title, release_year
FROM movies
WHERE release_year > 2018;
```

### Top Countries by Content Count

```sql
SELECT country, COUNT(*) AS Total
FROM movies
GROUP BY country
ORDER BY Total DESC;
```

### Genre Analysis

```sql
SELECT listed_in, COUNT(*)
FROM movies
GROUP BY listed_in;
```

---

## ▶️ Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/Netflix-Recommendation-System.git
```

### Navigate to Project Directory

```bash
cd Netflix-Recommendation-System
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

The application will open automatically in your browser.

---

## 📸 Application Screenshots

Add screenshots of your application inside the images folder and reference them here.

Example:

```markdown
![Home Page](images/home.png)
```

---

## 🎯 Future Enhancements

* User Authentication
* Personalized User Profiles
* Collaborative Filtering
* Hybrid Recommendation System
* Movie Posters using TMDb API
* Cloud Deployment
* Recommendation Confidence Scores
* Genre and Language-Based Filtering

---

## 📈 Skills Demonstrated

* Python Programming
* SQL Querying
* Data Cleaning & Preprocessing
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Machine Learning
* Recommendation Systems
* Streamlit Development
* Data Visualization
* Model Serialization
* Git & GitHub

---

