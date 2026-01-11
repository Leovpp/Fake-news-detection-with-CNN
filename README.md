**Fake News Detection using Deep Learning and Transformers**
📌 Overview
This project implements a multi-model fake news detection system using deep learning and natural language processing techniques.
It explores how different representations of text — static embeddings, optimized CNN architectures, feature fusion, and transformer-based models — affect performance and generalization across multiple datasets.
The project is designed as a progressive research pipeline, moving from baseline models to more advanced architectures.

🎯 Objectives
Detect fake news articles using textual content
Compare CNN-based models with transformer-based models
Evaluate cross-dataset generalization
Study the impact of linguistic feature fusion
Build a scalable and reproducible ML pipeline

🧠 Models Implemented
1️⃣ Baseline OPCNN (GloVe Embeddings)
Uses pretrained GloVe 300-dimensional embeddings
Architecture: Parallel CNN layers with max pooling
Captures local n-gram patterns
Serves as a baseline deep learning model

2️⃣ Optimized OPCNN
Hyperparameter tuning applied to:
Number of filters
Kernel sizes
Dropout rate
Learning rate
Improves convergence and test-set performance
Evaluated on internal and external datasets

3️⃣ OPCNN with Feature Fusion
Combines CNN-based textual features with handcrafted metadata
Metadata features include:
Readability score
Sentiment score
Consistency score
Article length
Fusion improves recall in some datasets and highlights trade-offs between precision and recall

4️⃣ Transformer-based Model (DistilBERT – in progress)
Uses contextual embeddings
Captures long-range semantic dependencies
Designed to improve cross-dataset robustness

📊 Evaluation Metrics
Models are evaluated using:
Accuracy
Precision
Recall
F1-score
ROC-AUC
Confusion Matrix
Evaluation is performed on:
Train/Test split
Three external datasets

**Project Structure**
FakeNews_OPCNN/
├── data/
│   ├── Train.csv
│   ├── Test.csv
│   ├── external/
│
├── preprocessing/
│   ├── text_cleaning.py
│   ├── feature_extraction.py
│
├── models/
│   ├── opcnn_baseline.py
│   ├── opcnn_optimized.py
│   ├── opcnn_fusion.py
│   ├── distilbert_model.py
│
├── evaluation/
│   ├── evaluate.py
│   ├── cross_dataset_test.py
│
├── notebooks/
│   ├── training.ipynb
│   ├── testing.ipynb
│
├── results/
│   └── metrics.csv
│
└── README.md

🚀 How to Run
Clone the repository
Install required dependencies
Run preprocessing scripts
Train the desired model
Evaluate on test and external datasets

🔮 Future Work
Scale dataset to ~100,000 articles
Fine-tune transformer models
Add explainability (LIME / SHAP)
Deploy as a web application

👤 Author
Al Amaan Nizamudeen
Computer Science undergraduate focusing on AI and cybersecurity

