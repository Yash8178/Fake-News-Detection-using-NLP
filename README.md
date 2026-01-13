📰 Fake News Detection Using NLP

Fake News Detection using NLP is a machine learning–based project that classifies news articles as Real or Fake by analyzing textual content. The system uses Natural Language Processing (NLP) techniques for text preprocessing and machine learning algorithms for classification.

📌 Project Overview

The rapid spread of fake news on digital platforms has become a major challenge. This project aims to build an automated system that can detect fake news using textual analysis and machine learning models.

The project follows an end-to-end pipeline:

Data collection

Text preprocessing

Feature extraction using TF-IDF

Model training

Model evaluation

Prediction on unseen data

🚀 Features

Text preprocessing using NLTK

TF-IDF based feature extraction

Multiple machine learning classifiers

Model performance comparison

Confusion matrix visualization

Prediction of real or fake news for new input text

🧠 Machine Learning Models Used

Multinomial Naive Bayes

Logistic Regression

Decision Tree

Random Forest

Passive Aggressive Classifier

🗂 Dataset

True.csv – Contains real news articles

Fake.csv – Contains fake news articles

Each article is labeled as:

1 → Real News

0 → Fake News

🔧 Technologies & Tools

Python

Pandas & NumPy

NLTK

Scikit-learn

Matplotlib & Seaborn

Jupyter Notebook

⚙️ Installation & Setup

1 Clone the repository:

git clone https://github.com/your-username/fake-news-detection-nlp.git


2 Navigate to the project directory:

cd fake-news-detection-nlp


3 Install required libraries:

pip install -numpy pandas scikit-learn nltk matplotlib seaborn


4 Download NLTK resources:

import nltk
nltk.download('punkt')
nltk.download('stopwords')


5 Open the notebook:

jupyter notebook

🧪 Model Evaluation

Models are evaluated using:

Accuracy Score

Confusion Matrix

Precision

Recall

F1-Score

Visualization is done using heatmaps for better understanding of classification performance.

📝 Example Prediction

The system can take a new news title or article and predict:

Real News (1)

Fake News (0)

📊 Results

Among all models tested, Logistic Regression and Passive Aggressive Classifier showed the best performance with high accuracy and balanced precision-recall scores.

🔮 Future Enhancements

Implement deep learning models like LSTM and BERT

Use larger and more diverse datasets

Deploy the model as a web application

Add real-time news scraping and prediction

👤 Author

Yash
Bachelor of Technology
Shree Guru Gobind Singh Tricentenary University, Haryana

📜 License

This project is developed for academic purposes.
Feel free to use and modify it with proper credits.
