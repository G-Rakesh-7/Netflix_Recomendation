# 🎬 Netflix Recommendation Engine using SVD

A Machine Learning project that builds a personalized movie recommendation system using **Singular Value Decomposition (SVD)** on the Netflix Prize dataset. The model predicts movie ratings for users and recommends movies they are most likely to enjoy.

---

## 📌 Project Overview

Recommendation systems are widely used by streaming platforms to provide personalized content. This project implements a collaborative filtering recommendation engine using **Singular Value Decomposition (SVD)** to learn latent relationships between users and movies.

---

## 🚀 Features

- Data preprocessing and cleaning
- User–Movie interaction matrix creation
- Collaborative Filtering using SVD
- Model evaluation using RMSE
- Predicts movie ratings for individual users
- Recommends Top 5 personalized movies

---

## 📂 Dataset

The project uses the **Netflix Prize Dataset**, including:

- `combined_data_1.txt` – User ratings
- `movie_titles.csv` – Movie information

---

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Surprise (SVD)

---

## 📈 Project Workflow

1. Load the Netflix dataset.
2. Clean and preprocess the data.
3. Create a User–Movie rating matrix.
4. Train an SVD recommendation model.
5. Evaluate the model using RMSE.
6. Predict ratings for unseen movies.
7. Recommend the highest-rated movies for a selected user.

---

## 📊 Model

- **Algorithm:** Singular Value Decomposition (SVD)
- **Recommendation Type:** Collaborative Filtering
- **Evaluation Metric:** Root Mean Squared Error (RMSE)

---

## ▶️ How to Run

1. Clone the repository.

```bash
git clone https://github.com/G-Rakesh-7/Netflix_Recommendation.git
```

2. Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn scikit-surprise
```

3. Download the Netflix Prize dataset and update the dataset paths in the notebook.

4. Run `Netflix_project.ipynb`.

---

## 📌 Results

The trained SVD model predicts ratings for unseen movies and generates personalized movie recommendations by ranking movies based on their estimated ratings.

---

## 🔮 Future Improvements

- Build a Streamlit web application.
- Recommend movies for any user through an interactive interface.
- Compare SVD with other recommendation algorithms.
- Deploy the model on the cloud.

---
--- G Rakesh
- GitHub: https://github.com/G-Rakesh-7
