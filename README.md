📰 Fake News Detection Using Machine Learning

📌 Project Overview
This project uses Machine Learning and Natural Language Processing (NLP) to identify whether a news article is **Fake News or Real News**.

The model analyzes news article text, extracts important features using TF-IDF Vectorization, and predicts the category using Logistic Regression.

📥 Dataset Download Links

Kaggle:(https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset)

🎯 Project Objectives
- Detect fake and real news articles.
- Perform text preprocessing and cleaning.
- Apply NLP techniques to news data.
- Train a Machine Learning classification model.
- Evaluate model performance.

🛠️ Technologies Used
- Python 🐍
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- Scikit-learn
- Jupyter Notebook
⚙️ Machine Learning Workflow

1. Data Collection
2. Data Loading and Integration
3. Data Cleaning and Preprocessing
4. Exploratory Data Analysis (EDA)
5. Text Tokenization
6. Stopword Removal
7. Stemming
8. TF-IDF Feature Extraction
9. Train-Test Split
10. Logistic Regression Model Training
11. Model Evaluation
12. Fake or Real News Prediction

🤖 Machine Learning Algorithm

Logistic Regression

TF-IDF (Term Frequency–Inverse Document Frequency) converts news text into numerical features that the machine learning model can understand.
 📂 Dataset

The project uses two CSV files:

- `Fake.csv` – Fake news articles
- `True.csv` – Real news articles

Both datasets should contain the required news text columns.

 📁 Project Structure

```text
Fake-News-Detection/
│
├── Fake_news.ipynb
├── Fake.csv
├── True.csv
├── requirements.txt
├── README.md
└── .gitignore
```

 🚀 Installation and Execution

1. Clone the repository**

```bash
git clone https://github.com/avibhosale1626/Fake-News-Detection.git
```

2. Navigate to the project folder**

```bash
cd Fake-News-Detection
```

3. Install dependencies**

```bash
pip install -r requirements.txt
```

4. Download NLTK resources**

```python
import nltk

nltk.download('punkt')
nltk.download('punkt_tab')
nltk.download('stopwords')
```

5. Run Jupyter Notebook**

```bash
jupyter notebook Fake_news.ipynb
```

Run all notebook cells to train and evaluate the model.

 📊 Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Classification Report

Actual evaluation results should be added after executing the notebook.

 🔮 Future Improvements

- Experiment with Random Forest and Naive Bayes.
- Improve model accuracy through hyperparameter tuning.
- Implement a user-friendly web application using Streamlit.
- Save and deploy the trained machine learning model.
- Test the model on unseen news articles.

 👨‍💻 Author

Avinash Bhosale

- GitHub: [@avibhosale1626](https://github.com/avibhosale1626)
 ⚠️ Disclaimer

This project is developed for educational purposes. Predictions are not guaranteed to establish whether a news article is factually true or false. Always verify news through reliable sources.

---

⭐ If you find this project useful, consider giving the repository a star!
