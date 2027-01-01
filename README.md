# Movie Recommendation System

## Project Overview
This project is a Movie Recommendation System developed using Python and Collaborative Filtering.

The system recommends movies to users based on the ratings and preferences of similar users. It uses User-Based Collaborative Filtering with Cosine Similarity to identify similar users and predict movie ratings.

## Dataset
Dataset: [MovieLens Dataset – Kaggle](https://www.kaggle.com/datasets/ayushimishra2809/movielens-dataset)

The dataset contains two files:

- **movies.csv** – Movie ID, movie title, and genres.
- **ratings.csv.zip** – User ID, movie ID, rating, and timestamp.

Dataset Information:
- Total Movies: 10,329
- Total Ratings: 105,339
- Total Users: 668
- Rating Range: 0.5 to 5.0

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

1. Dataset Loading
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Rating Distribution Analysis
5. Most Rated Movies Analysis
6. Average Movie Rating Analysis
7. User-Movie Matrix Creation
8. User-Based Collaborative Filtering
9. Cosine Similarity Calculation
10. Movie Rating Prediction
11. Model Evaluation using RMSE
12. Top 10 Movie Recommendations
13. Data Visualization

## Recommendation Technique

**User-Based Collaborative Filtering**

The system:
- Identifies users with similar movie preferences.
- Calculates similarity using Cosine Similarity.
- Uses ratings from similar users to predict movie ratings.
- Recommends movies that the target user has not rated.

## Model Evaluation

Evaluation Metric: Root Mean Squared Error (RMSE)

**RMSE: 0.905**

A lower RMSE indicates that predicted ratings are closer to actual ratings.

## Sample Recommendations

The system successfully generated Top 10 movie recommendations for different users.

Example movies:
- Glory (1989)
- Psycho (1960)
- Jaws (1975)
- Aliens (1986)
- Requiem for a Dream (2000)

## Visualizations

- Movie Rating Distribution
- Top 10 Most Rated Movies
- Top 10 Highest Rated Movies
- User Rating Activity
- Top 10 Movie Recommendations
- Actual vs Predicted Ratings

## Limitations

- Some predicted ratings reach the maximum rating of 5.0.
- Recommendations depend on available user rating history.
- New users with no rating history cannot receive personalized recommendations.
- The model can be improved using Item-Based Collaborative Filtering, Matrix Factorization, and parameter tuning.

## Conclusion

This project demonstrates how Collaborative Filtering can be used to build a personalized Movie Recommendation System.

It helped me understand recommendation systems, user similarity, cosine similarity, rating prediction, and model evaluation using RMSE.

## Author

Meet Patel
