# Context-Aware-Fake-News-Detection-System-using-NLP-Deep-Learning-and-HDFS
The primary objective of the project was to identify whether a news article is fake or genuine by analyzing the context, structure, and meaning of the content rather than relying only on keywords.  The system uses Natural Language Processing (NLP) and Deep Learning techniques to understand textual patterns and classify news articles accurately.
# Why was this project needed? #
With the growth of social media platforms such as:
-Facebook
-X (Twitter)
-Instagram
-YouTube
misinformation spreads very quickly.
Traditional methods of verification require human intervention and are time-consuming.
Our goal was to create an automated system that could:
-Analyze news articles
-Understand their context
-Predict whether they are fake or real

# What is meant by "Context Aware"? #

Most fake news detection systems focus only on keywords.
Example:
Real News:
"Government announces new education policy for rural development."
Fake News:
"Government secretly planning to close all schools next month."
Both may contain similar words such as:
Government
Schools
Education
Keyword-based systems may get confused.

A context-aware system understands:
Sentence meaning
Relationships between words
Overall article structure

This improves prediction accuracy.

# Role of HDFS and What is HDFS? #

HDFS (Hadoop Distributed File System) is a storage framework used in Hadoop for handling large volumes of data across multiple systems.

In our project, HDFS was used to:
- Store large news datasets
- Manage structured and unstructured news articles
- Enable scalable data processing
  
# Why HDFS? #

Advantages:

✔ Handles huge datasets

✔ Distributed storage

✔ Fault tolerance

✔ Faster access for big data processing

✔ Supports machine learning workflows

# Architecture Flow #

News Dataset
      ↓
HDFS Storage
      ↓
Data Preprocessing
      ↓
NLP Processing
      ↓
Feature Extraction
      ↓
Deep Learning Model
      ↓
Fake / Real Classification

# Step 1: Data Collection #

We collected datasets containing:
Real news articles
Fake news articles

Each article was labeled as:
Fake
Real
These datasets were stored in HDFS.

# Step 2: Data Preprocessing #

Raw news data contains:
Punctuation
Special characters
HTML tags
Stop words

Examples:
the
is
are
was
These do not contribute much to prediction.

We performed:
1. Text Cleaning

Removing:
Symbols
URLs
Extra spaces
Tokenization

2. Breaking text into words.
Example:
"India launches new satellite"

becomes

India
launches
new
satellite

3. Stop Word Removal 

Removing unnecessary words.

4. Stemming/Lemmatization

Converting words into root forms.

Example:
running → run
playing → play

# Step 3: Feature Extraction #
Computers cannot understand raw text.

Text must be converted into numerical vectors.
Methods include:
TF-IDF
Term Frequency-Inverse Document Frequency
Measures the importance of words.

Word Embeddings
Represent words as vectors.
Examples:
Word2Vec
GloVe

This helps the model understand semantic relationships.

# Step 4: Deep Learning Model #
We used:
TensorFlow
Framework for building neural networks.
Keras
High-level API for TensorFlow.

The model learns patterns from:
Sentence structure
Word relationships
Writing styles

and predicts:

Real News
or
Fake News

# Step 5: Classification #

The trained model outputs:

Example
Input:
"Scientists confirm water found on Mars."
Output:
Real News
Probability = 92%

# Results #
Benefits achieved: 

Improved detection accuracy
Better understanding of article context
Reduced false classifications
Scalable architecture using HDFS
