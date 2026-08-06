# 🎬 Movie Recommendation System

## 📌 Overview

This project is a simple **Movie Recommendation System** built using **Python** and **Machine Learning**. The main goal of this project is to recommend movies that are similar to the one selected by the user based on user ratings.

Instead of recommending random movies, the system finds movies that have similar rating patterns using the **K-Nearest Neighbors (KNN)** algorithm with **Cosine Similarity**.

This project helped me understand how recommendation engines work and how machine learning can be used to solve real-world problems.

---

## 🚀 Features

* Load and analyze movie rating data
* Handle missing values in the dataset
* Create a user-movie rating matrix
* Convert data into a sparse matrix for faster processing
* Train a KNN recommendation model
* Recommend the top similar movies based on user input
* Easy to understand and beginner-friendly implementation

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* SciPy
* Jupyter Notebook

---

## 📂 Project Structure

```
Movie-Recommendation-System/
│
├── movie recommendation system(MUKIL).ipynb
├── dataset.csv
├── README.md
└── requirements.txt (optional)
```

---

## 📊 Dataset

The project uses a movie dataset that contains information such as:

* User ID
* Movie ID
* Movie Name
* Movie Ratings

The ratings provided by different users are used to identify similar movies.

---

## ⚙️ How It Works

### Step 1

Load the movie dataset using Pandas.

### Step 2

Check for missing values and fill missing ratings using the median value.

### Step 3

Create a **User-Movie Matrix** where:

* Rows represent Movies
* Columns represent Users
* Values represent Ratings

### Step 4

Convert the matrix into a sparse matrix to improve memory efficiency.

### Step 5

Train a **K-Nearest Neighbors (KNN)** model using **Cosine Similarity**.

### Step 6

When a user enters a movie name, the system searches for similar movies and recommends the top results.

---

## ▶️ Installation

Clone this repository:

```bash
git clone https://github.com/your-username/movie-recommendation-system.git
```

Go to the project folder:

```bash
cd movie-recommendation-system
```

Install the required libraries:

```bash
pip install pandas numpy scipy scikit-learn
```

Run the Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
movie recommendation system(MUKIL).ipynb
```

---

## 💡 Example

**Input**

```
The Canyons
```

**Output**

```
Top 10 recommended movies similar to "The Canyons"
```

(The recommendations depend on the dataset.)

---

## 📈 Machine Learning Algorithm

This project uses the **K-Nearest Neighbors (KNN)** algorithm with **Cosine Similarity**.

Why KNN?

* Simple to implement
* Works well for recommendation systems
* Finds movies with similar user rating patterns
* No complex model training is required

---

## 🎯 Learning Outcomes

Through this project, I learned how to:

* Work with real-world datasets
* Clean and preprocess data
* Build a recommendation system
* Use sparse matrices for efficient computation
* Apply the KNN algorithm for similarity search
* Build a basic machine learning project using Python

---

## 🔮 Future Improvements

Some features that can be added in future versions include:

* Web interface using Flask or Streamlit
* Movie posters and descriptions
* Search suggestions while typing
* Personalized recommendations for each user
* Hybrid recommendation system using content-based filtering
* Improved evaluation metrics

---

## 👨‍💻 Author

**Mukil Raja**

Computer Science Graduate | MCA Student

Interested in Machine Learning, Artificial Intelligence, Data Science, and Software Development.

---

## ⭐ Support

If you found this project useful, please consider giving it a **⭐ Star** on GitHub. It motivates me to keep learning and building more projects.

Thank you for visiting my repository!
