# Ticket Analysis System

A machine learning-based system for analyzing customer support tickets to automatically classify issue types, predict urgency levels, and extract relevant entities.

## Overview

This project implements a comprehensive ticket analysis system that processes customer support tickets and provides automated classification and entity extraction. The system uses natural language processing techniques combined with machine learning algorithms to analyze ticket text and extract meaningful insights.

## Features

- Automatic classification of issue types (Billing Problem, General Inquiry, Account Access, Installation Issue, Product Defect, Wrong Item, Late Delivery)
- Urgency level prediction (Low, Medium, High)
- Product name extraction from ticket text
- Date detection in multiple formats
- Complaint keyword identification
- Interactive web interface using Gradio
- Batch processing support for analyzing multiple tickets at once

## Technical Implementation

### Data Processing

The system processes customer support ticket data through several stages:

1. Data cleaning and missing value handling
2. Text preprocessing using NLTK (tokenization, lemmatization, stopwords removal)
3. Feature extraction using TF-IDF vectorization with unigrams and bigrams
4. Sentiment analysis using TextBlob
5. Feature combination with numerical features (word count, sentiment polarity)

### Machine Learning Models

I implemented Logistic Regression classifiers for both issue type and urgency level prediction. The models are trained with:

- Balanced class weights to handle imbalanced data
- TF-IDF features with a maximum of 1000 features
- Numerical features (word count and sentiment polarity)
- 80-20 train-test split with stratification

### Performance

The issue type classifier achieved 96.59% accuracy on the test set, demonstrating strong performance across all seven categories. The urgency level classifier shows moderate performance with room for improvement through feature engineering or alternative algorithms.

### Entity Extraction

I implemented rule-based entity extraction using regex patterns to identify:

- Product names from a predefined product list
- Dates in multiple formats (MM/DD/YYYY, Month DD, YYYY, YYYY-MM-DD)
- Complaint-related keywords from a curated list

## Web Interface

The system includes a Gradio-based web interface with two main features:

1. Single Ticket Analysis: Analyze individual support tickets with detailed results
2. Batch Processing: Upload a text file with multiple tickets for bulk analysis

The interface provides a clean, responsive design with detailed analysis results including classifications, extracted entities, and summary statistics for batch processing.

## Installation

Install the required dependencies:

```
pip install pandas numpy scikit-learn nltk textblob matplotlib seaborn gradio xlrd openpyxl
```

Download required NLTK data:

```python
import nltk
nltk.download('punkt')
nltk.download('stopwords')
nltk.download('wordnet')
nltk.download('averaged_perceptron_tagger')
```

## Usage

1. Load the notebook: `main.ipynb`
2. Run all cells sequentially to train the models
3. The Gradio interface will launch automatically in your browser
4. Use the interface to analyze individual tickets or upload a batch file

For batch processing, create a text file with one ticket per line (up to 50 tickets).

## Dataset

The system uses a dataset of 1000 customer support tickets with the following fields:

- ticket_id: Unique identifier
- ticket_text: The content of the support ticket
- issue_type: Category of the issue
- urgency_level: Priority level
- product: Product associated with the ticket

## Project Structure

```
.
├── main.ipynb          # Main Jupyter notebook with all code
├── data.xls            # Dataset file
├── .gitignore          # Git ignore configuration
└── README.md           # This file
```

## Model Performance Details

### Issue Type Classification

The model shows excellent performance with high precision and recall across most categories. The confusion matrix analysis reveals minimal misclassifications, with the model effectively distinguishing between different issue types.

### Urgency Level Classification

The urgency classifier demonstrates balanced performance across all three urgency levels, though there is potential for improvement through additional feature engineering or exploring alternative classification algorithms.

## Future Improvements

Potential enhancements I am considering:

- Implement deep learning models for improved accuracy
- Add more sophisticated entity extraction using NER models
- Expand the feature set with additional text metrics
- Implement automated response suggestions based on ticket classification
- Add multilingual support for international tickets
- Create REST API endpoints for integration with ticketing systems

## Technical Stack

- Python 3.10+
- Pandas for data manipulation
- Scikit-learn for machine learning
- NLTK for natural language processing
- TextBlob for sentiment analysis
- Gradio for web interface
- Matplotlib and Seaborn for visualization

## License

This project is available for educational and commercial use.

## Author

Purushotham CV

## Acknowledgments

This project was developed as part of a machine learning and NLP initiative to automate customer support ticket processing and improve response efficiency.