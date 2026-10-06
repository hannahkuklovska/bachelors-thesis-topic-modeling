# Topic Modeling of Social Media Audit Data

A Bachelor’s thesis project focused on analyzing and visualizing social media audit data using topic modeling and user-feed similarity analysis.

The project compares two unsupervised topic modeling approaches — Non-negative Matrix Factorization (NMF) and Latent Dirichlet Allocation (LDA) — and provides an interactive Streamlit application for exploring the resulting topics and user distributions.

## Overview

The goal of this project is to identify dominant themes in social media content and analyze how topic distributions differ across user feeds.

The project includes:

- Exploratory data analysis
- Text preprocessing
- Topic modeling
- NMF using TF-IDF features
- LDA using document-term counts
- Topic interpretation
- User-feed similarity analysis
- Comparison of NMF and LDA
- Export of model results
- Interactive visualization using Streamlit

## Main Objectives

The project focuses on several main questions:

- What topics are present in the analyzed social media content?
- Which topic modeling approach produces more interpretable topics?
- How are topics distributed across different users?
- How similar are different users' feeds based on topic distributions?
- How do NMF and LDA differ in the structure of the topics they identify?

## Topic Modeling

Two topic modeling approaches are implemented and compared.

### Non-negative Matrix Factorization

NMF is applied to TF-IDF representations of the text.

TF-IDF emphasizes terms that are important within individual documents while reducing the influence of words that occur frequently across the entire dataset.

In this project, NMF generally produces more distinct and clearly separated topics.

### Latent Dirichlet Allocation

LDA is applied to document-term count representations.

LDA is a probabilistic topic model that represents each document as a mixture of topics and each topic as a distribution over words.

Compared with NMF, the resulting topics tend to be broader.

## Model Comparison

The project compares NMF and LDA in terms of topic structure and interpretability.

The main difference observed in the analysis is:

- **NMF + TF-IDF** tends to produce more distinct topics
- **LDA + raw counts** tends to produce broader topic groupings

Both approaches are retained so that their results can be explored and compared.

## User Feed Similarity

Topic distributions are also used to compare social media feeds between users.

Each user's content can be represented using the distribution of identified topics.

These representations make it possible to analyze similarities and differences between users based on the type of content appearing in their feeds.

The project includes separate analyses for the NMF and LDA models.

## Interactive Application

The repository includes a Streamlit application for exploring the topic-modeling results.

The application allows users to:

- Explore identified topics
- View important words or tags associated with topics
- Inspect topic distributions for individual users
- Compare NMF and LDA results
- Explore precomputed model outputs interactively

The topic distributions used by the application are generated in the analysis notebooks and exported for visualization.

## Project Structure

```text
bachelors-thesis-topic-modeling/
│
├── app.py
├── EDA_Final.ipynb
├── TFIDFNMFSimilarity_Final.ipynb
├── TFLDASimilarity_Final.ipynb
│
├── exports_nmf/
├── exports_lda/
│
├── requirements
└── README.md
```

### Main Files

- `EDA_Final.ipynb` — exploratory data analysis and preparation of the dataset
- `TFIDFNMFSimilarity_Final.ipynb` — NMF topic modeling using TF-IDF and user similarity analysis
- `TFLDASimilarity_Final.ipynb` — LDA topic modeling and user similarity analysis
- `app.py` — interactive Streamlit visualization application
- `exports_nmf/` — exported NMF results used by the application
- `exports_lda/` — exported LDA results used by the application
- `requirements` — Python dependencies

## Technologies

- Python
- Jupyter Notebook
- Streamlit
- Natural Language Processing
- Topic Modeling
- Machine Learning
- TF-IDF
- Non-negative Matrix Factorization
- Latent Dirichlet Allocation
- Text Analysis
- Data Visualization
- Similarity Analysis

## Analysis Workflow

The project follows a general workflow:

### 1. Exploratory Data Analysis

The dataset is inspected and analyzed to understand its structure and the characteristics of the available social media content.

### 2. Text Preparation

The textual data is prepared for topic modeling and transformed into numerical representations suitable for the selected algorithms.

### 3. NMF Topic Modeling

The text is represented using TF-IDF features and modeled using Non-negative Matrix Factorization.

The resulting components are interpreted as topics based on their most important terms.

### 4. LDA Topic Modeling

A document-term representation based on word counts is used as input to Latent Dirichlet Allocation.

The resulting topic distributions are analyzed and compared with the NMF results.

### 5. User Topic Distributions

The topic-model outputs are used to determine how strongly different topics are represented in individual users' feeds.

### 6. Similarity Analysis

User feeds are compared based on their topic distributions.

This makes it possible to analyze whether different users are exposed to similar or different thematic content.

### 7. Export Results

The calculated topic information and user distributions are exported so that they can be loaded directly by the visualization application.

### 8. Interactive Visualization

The Streamlit application provides an interface for exploring the precomputed results.

## Running the Project

### Requirements

The project requires Python and the packages listed in the repository's requirements file.

Clone the repository:

```bash
git clone https://github.com/hannahkuklovska/bachelors-thesis-topic-modeling.git
cd bachelors-thesis-topic-modeling
```

Install the dependencies:

```bash
pip install -r requirements
```

Run the Streamlit application:

```bash
streamlit run app.py
```

The application should then open in your browser.

## Notebooks

### Exploratory Data Analysis

```text
EDA_Final.ipynb
```

Contains the exploratory analysis and preparation of the social media audit dataset.

### NMF and Similarity Analysis

```text
TFIDFNMFSimilarity_Final.ipynb
```

Contains the topic-modeling workflow based on:

```text
TF-IDF + Non-negative Matrix Factorization
```

and the corresponding user-feed similarity analysis.

### LDA and Similarity Analysis

```text
TFLDASimilarity_Final.ipynb
```

Contains the topic-modeling workflow based on:

```text
Document-Term Counts + Latent Dirichlet Allocation
```

and the corresponding user-feed similarity analysis.

## Results

The project produces:

- Topic definitions based on important terms
- Topic distributions for analyzed content
- User-level topic distributions
- User-feed similarity results
- Separate outputs for NMF and LDA
- Data used by the Streamlit visualization

The results are stored in:

```text
exports_nmf/
exports_lda/
```

These precomputed outputs allow the Streamlit application to visualize the results without retraining the models every time the application is started.

## What I Learned

Through this Bachelor’s thesis project, I gained practical experience with end-to-end text analysis and unsupervised machine learning.

In particular, I worked with:

- exploratory data analysis,
- preprocessing textual data,
- converting text into numerical representations,
- TF-IDF,
- Non-negative Matrix Factorization,
- Latent Dirichlet Allocation,
- interpreting unsupervised topic models,
- comparing different modeling approaches,
- analyzing topic distributions,
- measuring similarities between users,
- organizing model outputs for later use,
- building interactive visualizations,
- and presenting analytical results through a Streamlit application.

The project also gave me experience connecting mathematical and machine-learning methods with an applied social-media analysis problem.

## Possible Improvements

Future improvements could include:

- Additional topic-modeling approaches such as BERTopic
- Automated topic-coherence evaluation
- Improved hyperparameter tuning
- More advanced text preprocessing
- Interactive similarity visualizations
- Additional filtering options in the Streamlit app
- Model selection based on quantitative evaluation metrics
- Automated model training from the application
- Unit tests
- Improved project modularization
- Deployment of the Streamlit application
- Support for additional datasets

## Author

Hannah Kuklovska
