🎬 Movie Recommender System
An end-to-end Movie Recommendation System built using Flask and Jupyter Notebook. The system recommends movies based on their tags and metadata using the Bag of Words model and Cosine Similarity. A simple Flask web app is provided for interactive movie searches and recommendations.

🚀 Features
Content-based movie recommendations.
Uses Bag of Words for text vectorization.
Measures similarity with Cosine Similarity.
Interactive Flask web interface.
Easy to run and experiment with inside Jupyter Notebook.

🛠️ Tech Stack
Language: Python
Framework: Flask
Notebook: Jupyter
Libraries: pandas, numpy, scikit-learn
Dataset: (https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata)

⚙️ How It Works
Data preprocessing in Jupyter Notebook (cleaning, feature extraction).
Text converted into vectors using Bag of Words.
Cosine Similarity applied to compute closeness between movies.
Flask web app takes user input → finds top 5 similar movies → displays results.
