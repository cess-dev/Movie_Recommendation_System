### 🎬 Movie Recommendation System

This project is a **content-based movie recommendation system** built with Python and Streamlit. The application allows users to select a movie from a dropdown menu and receive recommendations for similar movies based on a precomputed similarity matrix.

The system analyzes movie features and calculates similarity between movies to suggest titles that are closely related to the selected one.

---

###  Features

* Interactive movie selection from a dropdown menu
* Displays **5 recommended movies** based on similarity scores
* Simple and intuitive interface built with Streamlit
* Fast recommendations using a **precomputed similarity matrix**
* Lightweight and easy to run locally

Upcoming improvements:

* Display movie posters using the TMDB API
* Improve UI layout
* Add movie descriptions and ratings

---

### How It Works

1. Movie data is processed and stored in a dataset.
2. A **similarity matrix** is generated to measure how similar each movie is to others.
3. When a user selects a movie, the system:

   * Finds its index in the dataset
   * Retrieves similarity scores
   * Sorts the movies by similarity
   * Returns the top 5 most similar titles.

This approach is known as a **content-based recommendation system**, where recommendations are generated based on item similarity.

---

### Tech Stack

* **Python**
* **Pandas**
* **Pickle**
* **Streamlit**
* **Scikit-learn** (for similarity calculations)


### Project Structure

```
movie-recommendation-system
│
├── app.py
├── movies_list.pkl
├── similarities.pkl
├── dataset/
└── README.md
```

---

### Running the App

1. Clone the repository

```
git clone https://github.com/cess-dev/movie-recommendation-system.git
```

2. Navigate into the project directory

```
cd movie-recommendation-system
```

3. Install dependencies

```
pip install -r requirements.txt
```

4. Run the Streamlit app

```
streamlit run app.py

### Future Improvements

* Movie poster integration using the TMDB API
* Enhanced recommendation ranking
* Search functionality
* Deployment for public access
