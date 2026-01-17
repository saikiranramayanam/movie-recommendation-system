# Movie Recommendation System

## Project Overview
This project implements a complete movie recommendation system from scratch using collaborative filtering techniques. 
The goal is to predict user ratings and generate personalized Top-N movie recommendations.

Three recommendation approaches are implemented and compared:
- User-Based Collaborative Filtering
- Item-Based Collaborative Filtering
- Matrix Factorization using Singular Value Decomposition (SVD)

The project covers the full recommender-system pipeline, including data exploration, temporal train-test splitting, model training, evaluation using both rating prediction metrics and ranking metrics, and handling the cold-start problem.

## Dataset
The MovieLens 100K dataset was used in this project. It contains 100,000 movie ratings provided by 943 users on 1,682 movies. 
Each rating ranges from 1 to 5 and includes a timestamp indicating when the rating was given.

This dataset was chosen because it is a widely used benchmark for evaluating recommender systems and provides sufficient data to experiment with collaborative filtering techniques while remaining computationally manageable.

## Methods Used
This project uses collaborative filtering techniques to build the recommendation system.

User-Based Collaborative Filtering recommends movies based on the preferences of users with similar rating behavior.

Item-Based Collaborative Filtering recommends movies based on similarity between movies, derived from user rating patterns.

Matrix Factorization using Singular Value Decomposition (SVD) is a model-based approach that learns latent user preferences and movie characteristics to predict ratings more effectively, especially in sparse data scenarios.

## Evaluation Strategy
A temporally-aware train-test split was used to simulate a realistic recommendation scenario. 
For each user, their most recent interactions were held out for testing, while older interactions were used for training.

The models were evaluated using two types of metrics:
- Rating prediction metrics: Root Mean Squared Error (RMSE) and Mean Absolute Error (MAE), which measure how accurately the system predicts user ratings.
- Ranking metrics: Precision@K and Recall@K, which evaluate the quality of the Top-N recommendation lists by measuring how well relevant movies are ranked among unseen items.

Ranking metrics were computed by ranking all unseen movies for each user, ensuring a fair and meaningful comparison between models.

## Results Summary
Among the three approaches, Matrix Factorization using SVD achieved the best overall performance in terms of rating prediction accuracy, outperforming both user-based and item-based collaborative filtering.

User-based and item-based collaborative filtering methods provided reasonable baseline performance but were more sensitive to data sparsity. The SVD model demonstrated better generalization by learning latent user preferences and movie characteristics.

Ranking metrics highlighted the difficulty of recommending relevant movies from a large catalog, emphasizing the importance of correct evaluation strategies when assessing Top-N recommendations.

## Cold-Start Strategy
Collaborative filtering methods rely on historical user-item interactions and therefore cannot generate personalized recommendations for new users with no rating history.

To address this cold-start scenario, a popularity-based recommendation strategy is used. For new users, the system recommends movies with high average ratings and a sufficient number of ratings. This provides a reasonable default recommendation until enough user interactions are collected to enable personalized recommendations.

## How to Run the Project
1. Clone the repository to your local machine.
2. Create and activate a Python environment.
3. Install the required dependencies listed in `requirements.txt`.
4. Place the MovieLens 100K dataset inside the `data/` directory.
5. Open the Jupyter Notebook and run all cells from top to bottom.

The notebook executes the full pipeline, including data loading, model training, evaluation, and recommendation generation.

## Repository Structure
movie-recommender/
│
├── data/
│   └── ml-100k/
│
├── notebooks/
│   └── movie_recommender.ipynb
│
├── requirements.txt
└── README.md

## Demo Video
A short video demonstration (3–5 minutes) is provided to showcase the system generating movie recommendations for a sample user and to briefly explain the results.

[https://youtu.be/ST4zhFWyUaI]
