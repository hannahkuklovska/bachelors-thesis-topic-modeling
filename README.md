# Topic Modeling of Social Media Audit Data

This project is part of a Bachelor’s thesis focused on analyzing and visualizing data from a social media audit.

## Overview
The project:
- identifies dominant topics in social media content  
- compares **NMF** and **LDA**  
- analyzes user feed similarity  
- provides an interactive visualization app  

## Methods
- **NMF (TF-IDF)** – more distinct topics  
- **LDA (raw counts)** – broader topics  

## App Features
- explore topics and top tags  
- view user topic distributions  
- compare NMF vs LDA  

## Run
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Structure
- app.py
- EDA_Final.ipynb
- TFIDFNMFSimilarity_Final.ipynb
- TFLDASimilarity_Final.ipynb
- exports_lda/
- exports_nmf/

## Notes
- topic distributions are precomputed in notebooks
- the app is used for visualization
