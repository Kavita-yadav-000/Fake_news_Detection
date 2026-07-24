📰 Fake News Detection using Machine Learning
📌 Overview

This project detects Fake News vs Real News using Natural Language Processing (NLP) and Machine Learning.
We use TF-IDF Vectorization for feature extraction and a Passive-Aggressive Classifier for classification.

The project also includes:

📊 Exploratory Data Analysis (EDA)

☁️ WordCloud visualizations

📈 Interactive Plotly dashboard

🤖 Machine Learning model with evaluation metrics

⚡ Features

Preprocess text data and extract features using TF-IDF

Train a Passive-Aggressive Classifier

Achieve high accuracy in detecting Fake vs Real news

Visualize results:

Distribution of Fake vs Real news

WordClouds of frequent terms

Confusion Matrix

Feature importance (top words)

Interactive dashboard using Plotly

🗂 Dataset

The dataset used is news.csv, which contains two main columns:

text → The news content

label → FAKE or REAL

(You can place your dataset inside a Datasets/ folder.)

⚙️ Installation

Clone the repo:

git clone https://github.com/your-username/fake-news-detection.git
cd fake-news-detection


Create a virtual environment (optional but recommended):

python -m venv .venv
source .venv/bin/activate    # On Windows: .venv\Scripts\activate


Install dependencies:

pip install -r requirements.txt

📒 Usage

Run the Jupyter Notebook:

jupyter lab


Open FakeNewsDetection.ipynb and run all cells.

📊 Visualizations

Class Distribution (Fake vs Real news)

WordClouds for Fake and Real news

Confusion Matrix heatmap

Top Predictive Words (Fake vs Real)

Example output:

Accuracy: ~92-94%

Confusion Matrix (FAKE vs REAL classification)

📦 Requirements

Main Python libraries used:

numpy

pandas

scikit-learn

matplotlib

seaborn

wordcloud

plotly

You can install them via:

pip install -r requirements.txt

🚀 Future Work

Deploy as a Streamlit or Flask app for real-time fake news detection

Try other ML models (Logistic Regression, SVM, Random Forest)

Experiment with Deep Learning (LSTMs, BERT, Transformers)

🤝 Contributing

Contributions are welcome! Feel free to fork this repo and submit a pull request.

📜 License

This project is licensed under the MIT License.

✨ Developed with ❤️ using Python & Data Science.
