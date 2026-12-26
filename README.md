# Disease Diagnosis Chatbot

An AI-powered web application that predicts possible diseases based on symptoms entered by the user, and provides preliminary disease information and diet suggestions.

> **Note:** This project is for educational purposes only and does not provide medical advice. Always consult a qualified doctor for diagnosis and treatment.

## Tech Stack

- **Backend:** Python, Django
- **Machine Learning / NLP:** TensorFlow, Keras, NLTK, scikit-learn, pandas, NumPy
- **Database:** MySQL
- **Frontend:** HTML, CSS, JavaScript (Django templates)

## Features

- User registration and login
- Symptom-based disease prediction using a trained neural network model
- Disease information pages
- Diet suggestions for predicted diseases
- Doctor appointment booking

## Project Structure

```
Disease/              Django project settings and URLs
DiseasePrediction/    Main app: views, templates, static files
Dataset/              Training dataset (dataset.csv)
diets/                Diet suggestion text files per disease
model/                Trained model architecture (model.json) and weights
DB.txt                MySQL database and table creation queries
```

## Setup

1. Create a MySQL database using the queries in `DB.txt`.
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Set environment variables for secrets:
   ```
   set DJANGO_SECRET_KEY=your-secret-key
   set DB_USER=root
   set DB_PASSWORD=your-mysql-password
   ```
4. Run the server:
   ```
   python manage.py runserver
   ```
5. Open http://127.0.0.1:8000/ in your browser.

## Author

**Spandana Kokkula** — MCA Graduate, Hyderabad
- GitHub: https://github.com/Kokkulaspandana
- Portfolio: https://kokkulaspandana.github.io/Portfolio/
