
Project Overview

The Offensive Speech Detection Using NLP project aims to analyze tweets and detect offensive content using Natural Language Processing (NLP) techniques. The project is built on a web interface that connects to the Twitter API to fetch real-time tweets from users, processes the text, and classifies it as offensive or not.

Technologies Used

1. Python: The primary programming language used for developing the backend and implementing NLP techniques.


2. NLP Libraries:

NLTK (Natural Language Toolkit): For text processing tasks such as tokenization, stemming, and stop word removal.

spaCy: For advanced NLP tasks and model training.

Scikit-learn: For machine learning model implementation and evaluation.



3. Machine Learning Models:

Logistic Regression: Used as the initial classification model.

Support Vector Machine (SVM): Employed for more complex classifications.



4. Database: A simple storage solution (like SQLite or a JSON file) for keeping track of offensive words and user input.


5. Frontend:

HTML/CSS: For structuring and styling the web interface.

JavaScript: For making asynchronous calls to the backend.



6. Twitter API: To fetch real-time tweets for analysis.



Step-by-Step Process

1. Data Collection:

Connect to the Twitter API using the necessary credentials.

Fetch tweets based on specific user handles or keywords.



2. Data Preprocessing:

Clean the tweet text by removing URLs, mentions, hashtags, and special characters.

Tokenize the text into words for further processing.

Convert the text to lowercase and remove stop words to focus on meaningful words.



3. Training the Model:

Use a predefined list of offensive words (text file with 500 offensive words) to create labeled data for training.

Split the dataset into training and testing sets.

Extract features using techniques like TF-IDF (Term Frequency-Inverse Document Frequency) to convert text into numerical format.

Train the model using Logistic Regression and evaluate its performance.



4. Implementing the Model:

Deploy the trained model on the backend to classify incoming tweets.

For each fetched tweet, pass the text through the model and get the prediction.



5. User Interface:

Create a web interface where users can input Twitter handles or keywords to analyze tweets.

Display the analysis results, highlighting offensive tweets with flags (red for offensive, green for safe) and providing a graphical representation of offensive content percentage.



6. Feedback and Improvements:

Collect user feedback to improve the model and user experience.

Regularly update the offensive words list and retrain the model with new data.




