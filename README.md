# AI-ML-Assignment-70177791
# Machine Learning Assignment – Three Data Modalities

**The University of Lahore**  
Department of Intelligent Systems  
Course: Introduction to Artificial Intelligence (AI-101)  
Semester: Fall 2026

## Student Information

| Field | Details |
|---|---|
| Student Name | Minahil Sagheer Kahloon |
| Roll Number | 70177791 |
| Section | B |
| Degree | BS Robotics and Artificial Intelligence |
| Instructor | Dr. Muhammad Awais |

## Project Overview

This project focuses on training and evaluating Machine Learning models using three different data modalities: Numerical Data, Mixed Data (Numerical + Text), and Unstructured Sequence-to-Sequence Data.

A total of nine datasets are included in this assignment. Each dataset is explored, preprocessed, used for model training, and evaluated using appropriate performance metrics.

## Pool A – Numerical Data

These datasets contain numerical features and are used for supervised learning.

### A1. Breast Cancer Diagnosis
- Dataset: Breast Cancer Wisconsin (Diagnostic)
- Task: Binary Classification
- Objective: Predict whether a tumour is malignant or benign.
- Models: Logistic Regression, SVM, Random Forest.
- Evaluation: Accuracy, Precision, Recall, F1-score, ROC-AUC.

### A2. Concrete Compressive Strength
- Dataset: UCI Concrete Compressive Strength
- Task: Regression
- Objective: Predict concrete compressive strength using its ingredients and age.
- Models: Linear Regression, Ridge Regression, Random Forest.
- Evaluation: MAE, RMSE, R².

### A3. Dry Bean Variety Recognition
- Dataset: UCI Dry Bean Dataset
- Task: Multi-class Classification
- Objective: Identify seven varieties of dry beans using numerical shape features.
- Models: Logistic Regression, SVM, Random Forest.
- Evaluation: Accuracy, Macro-F1, Weighted-F1.

## Pool B – Mixed Data (Numerical + Text)

These datasets combine numerical, categorical, and textual information.

### B1. Fake Job Posting Detection
- Dataset: Real or Fake Job Postings (EMSCAD)
- Task: Binary Classification
- Objective: Identify fraudulent job advertisements.
- Models: Logistic Regression, Linear SVM, Random Forest.
- Evaluation: Precision, Recall, F1-score, PR-AUC, ROC-AUC.

### B2. Wine Review Score Prediction
- Dataset: Wine Reviews (WineEnthusiast)
- Task: Regression
- Objective: Predict wine critic scores using tasting descriptions and metadata.
- Models: Ridge Regression, Linear SVR, Gradient Boosting.
- Evaluation: MAE, RMSE, R².

### B3. Clothing Review Star Rating
- Dataset: Women's E-Commerce Clothing Reviews
- Task: Multi-class Classification
- Objective: Predict customer ratings from clothing reviews and product information.
- Models: Logistic Regression, Linear SVM, Random Forest.
- Evaluation: Accuracy, Macro-F1, Weighted-F1.

## Pool C – Unstructured Sequence-to-Sequence Data

These datasets involve generating text sequences from text or images.

### C1. English-to-Urdu Translation
- Dataset: OPUS-100 (English–Urdu)
- Task: Sequence-to-Sequence Learning
- Objective: Translate English sentences into Urdu.
- Models: GRU/LSTM Encoder-Decoder with Attention and pretrained MarianMT.
- Evaluation: BLEU, chrF.

### C2. News Summarisation
- Dataset: XSum (BBC News)
- Task: Sequence-to-Sequence Learning
- Objective: Generate short summaries of news articles.
- Models: LSTM/GRU Encoder-Decoder and pretrained T5.
- Evaluation: ROUGE-1, ROUGE-2, ROUGE-L.

### C3. Image Captioning
- Dataset: Flickr8k
- Task: Image-to-Text Sequence Generation
- Objective: Generate meaningful captions describing images.
- Models: CNN Encoder with LSTM Decoder.
- Evaluation: BLEU-1, BLEU-2, BLEU-3, BLEU-4.

## Project Structure

The repository contains separate folders for each dataset:

- A1_Breast_Cancer/
- A2_Concrete_Strength/
- A3_Dry_Bean/
- B1_Fake_Job_Postings/
- B2_Wine_Reviews/
- B3_Clothing_Reviews/
- C1_English_Urdu_Translation/
- C2_News_Summarisation/
- C3_Image_Captioning/

Each task folder contains its respective Jupyter Notebook, report, figures, and data download instructions.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- TensorFlow / PyTorch
- Hugging Face Transformers
- Git and GitHub

## General Workflow

1. Dataset Collection
2. Exploratory Data Analysis (EDA)
3. Data Cleaning and Preprocessing
4. Feature Engineering
5. Model Selection and Training
6. Hyperparameter Tuning
7. Model Evaluation
8. Results Visualization
9. Performance Comparison

## How to Run

1. Clone the repository.
2. Install the required Python libraries.
3. Download the datasets using the instructions in each task's `data/README.md`.
4. Open the relevant Jupyter Notebook.
5. Run the notebook cells sequentially.

Install dependencies using:

```bash
pip install -r requirements.txt
```

## Repository Information

**Student:** Minahil Sagheer Kahloon  
**Roll Number:** 70177791  
**Section:** B  
**Course:** AI-101 – Introduction to Artificial Intelligence  
**University:** The University of Lahore

**GitHub Repository:** [https://github.com/minahylsagheer6811-dot/AI-ML-Assignment-70177791.git]
