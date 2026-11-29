# MovieLens 20M — Movie Rating Analysis

An end-to-end exploratory analysis of the **MovieLens 20M** dataset: 20,000,263 ratings from 138,493 users across 27,278 movies (1995–2015). It runs from raw-data inspection through to weighted rankings and concentration analysis.

**Tools:** Python, Pandas, NumPy, Matplotlib, Jupyter

---

## Notebooks

The notebooks must be run in order, because Notebook 02 creates the processed files that Notebooks 03–07 read.

| # | Notebook | What it covers |
|---|---|---|
| 01 | [Data Inspection and Quality Analysis](notebooks/01_Data_Inspection_and_Quality_Analysis.ipynb) | Structure, missing values, duplicates, repeated titles, referential consistency (10,000-row preview) |
| 02 | [Data Cleaning and Transformation](notebooks/02_Data_Cleaning_and_Transformation.ipynb) | Full-dataset quality checks, timestamp parsing, genre splitting, export of processed files |
| 03 | [Exploratory Data Analysis](notebooks/03_Exploratory_Data_Analysis.ipynb) | Rating distribution, most-rated and highest-rated movies, release years and decades |
| 04 | [Genre Analysis](notebooks/04_Genre_Analysis.ipynb) | Genre representation, rating volume, weighted average ratings, genre combinations |
| 05 | [User Behaviour Analysis](notebooks/05_User_Behaviour_Analysis.ipynb) | User activity, rating tendencies and variability, activity vs rating, activity groups |
| 06 | [Time Trend Analysis](notebooks/06_Time_Trend_Analysis.ipynb) | Yearly, monthly, weekday and hourly activity; release year vs rating activity |
| 07 | [Advanced Insights](notebooks/07_Advanced_Insights.ipynb) | Popularity vs rating, Bayesian weighted ranking, rater agreement, concentration, lowest-rated movies |

---

## Key findings

- **Ratings lean positive.** 4.0 is the most common rating (27.8%), and about half of all ratings are 4.0 or higher. The mean is 3.53.
- **Popular ≠ highly rated.** *Pulp Fiction* has the most ratings (67,310), while *The Shawshank Redemption* has the highest average (4.45) among movies with at least 500 ratings. Rating count and average rating are only weakly correlated (Spearman 0.19).
- **Weighted ranking.** A Bayesian-style weighted rating keeps the top five unchanged but lifts heavily rated films such as *Star Wars: Episode IV* (+17 places). Its ranks agree with the raw ranks at 0.98.
- **Genres.** Drama dominates the catalogue (48.9% of movies) and rating volume (8.86M ratings). Film-Noir has the highest weighted average (3.97), and Horror the lowest (3.28).
- **Users.** Activity is highly skewed: the median user rated 68 movies, but the top 10% of users submitted 45.8% of all ratings. Heavier users rate slightly lower.
- **Movies are even more concentrated.** The top 10% of rated movies receive 86% of all ratings.
- **Time.** Rating activity peaked in 2000 (1.95M ratings). November is the busiest month, and evenings (8–9 PM) the busiest hours. Films from the 1990s attract the most ratings, while films from the 1940s–50s score highest.

All findings are descriptive and specific to the MovieLens dataset. They do not establish causal relationships.

---

## Getting the data

The dataset is **not included** in this repository: the MovieLens licence does not allow redistribution, and the files exceed GitHub's size limit.

1. Download the **MovieLens 20M Dataset** from Kaggle: <https://www.kaggle.com/datasets/grouplens/movielens-20m-dataset>.
   The notebooks expect the Kaggle file names (`rating.csv`, `movie.csv`), in which timestamps are date-time strings.
2. Place `rating.csv` and `movie.csv` in `Data/Raw/`.

## Running the project

```bash
pip install -r requirements.txt
jupyter notebook
```

Open the notebooks in `notebooks/` and run each one with **Kernel → Restart & Run All**, in order from 01 to 07. Each notebook finds the project folder automatically, so it works from any starting directory. Notebook 02 creates `Data/Processed/` and its files.

## Project structure

```
├── Data/
│   ├── Raw/            # rating.csv, movie.csv (download separately, not tracked)
│   └── Processed/      # created by Notebook 02 (not tracked)
├── notebooks/
│   ├── 01_Data_Inspection_and_Quality_Analysis.ipynb
│   ├── ...
│   └── 07_Advanced_Insights.ipynb
├── requirements.txt
└── README.md
```

---

## Data source and citation

Data from the [GroupLens Research Project](https://grouplens.org/datasets/movielens/) at the University of Minnesota, used here for non-commercial research and learning.

> F. Maxwell Harper and Joseph A. Konstan. 2015. *The MovieLens Datasets: History and Context.* ACM Transactions on Interactive Intelligent Systems (TiiS) 5, 4, Article 19. https://doi.org/10.1145/2827872

## Author

**Daksh Rana** · [GitHub](https://github.com/RanaDaksh2005)
