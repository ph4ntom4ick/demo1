# Spotify Music Genre Analysis

**Can computers recognize what makes different music genres sound alike?**

This project explores how music can be analyzed using data and machine learning. Using information about more than 114,000 Spotify tracks, it investigates similarities between music genres and teaches machine learning models to recognize musical styles.

## About the Project

Every song has different musical characteristics, such as rhythm, energy, tempo, and mood.

For example:
- Dance music often has a strong rhythm and high energy.
- Classical music can have different acoustic and instrumental characteristics.
- Acoustic music often relies more heavily on natural instrument sounds.

The project uses these characteristics to explore how different music genres relate to one another and whether a computer can identify a song's genre based on its audio features.

## What Does the Project Do?

### 1. Explores Music Data

The first step is analyzing Spotify data to understand the characteristics of different tracks.

The dataset includes information such as:
- Danceability
- Energy
- Loudness
- Acousticness
- Instrumentalness
- Tempo
- Musical key
- Track genre

### 2. Finds Similarities Between Music Genres

The project uses a method called hierarchical clustering to group music genres based on their musical characteristics.

In simple terms, it looks for genres that have similar audio profiles and organizes them into groups.

This helps explore relationships between genres that might initially seem quite different.

### 3. Teaches a Computer to Recognize Music Genres

Several machine learning models are trained to predict a track's genre using its audio characteristics.

Three approaches are compared:
- Neural Networks
- K-Nearest Neighbors
- XGBoost

The models learn from existing examples and attempt to predict the genre of tracks they have not encountered before.

### 4. Compares the Results

The models are evaluated to understand how accurately they recognize music genres.

| Model | Prediction Accuracy |
|---|---:|
| Neural Network | 44.10% |
| XGBoost | 47.47% |
| K-Nearest Neighbors | 40.99% |

**XGBoost achieved the highest accuracy of approximately 47.5%** among the tested models.

The results also show that predicting several possible genres instead of just one can improve the chances of including the correct answer.

## Technologies Used

- Python – programming and data analysis
- Pandas and NumPy – working with music data
- Matplotlib and Seaborn – visualizing results
- Scikit-learn – data processing and machine learning
- TensorFlow / Keras – neural networks
- XGBoost – machine learning classification

## How to Explore the Project

The project is available as a Jupyter Notebook.

You can open it directly in [Google Colab](https://colab.research.google.com/), or download the notebook and run it locally.

Open [`demo.ipynb`](demo.ipynb) to explore the complete analysis, visualizations, and experiments.

## What I Learned

Through this project, I gained practical experience in:

- Working with large real-world datasets.
- Finding patterns and relationships in data.
- Preparing data for machine learning.
- Exploring similarities through clustering.
- Training and comparing different machine learning models.
- Evaluating model performance and interpreting results.