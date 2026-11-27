# 🎬 Netflix Movie Data Analysis – Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project focuses on **Exploratory Data Analysis (EDA)** of movie data using Python. The main objective is to explore, clean, analyze, and visualize movie-related information to discover meaningful insights and patterns.

Using Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn, this project investigates movie genres, audience ratings, popularity, and release-year trends through data analysis and visualization.

## 🎯 Project Objectives

- Understand the structure and characteristics of the movie dataset.
- Perform data cleaning and preprocessing.
- Handle missing values and duplicate records.
- Analyze different movie genres.
- Categorize movie ratings into different groups.
- Identify the most and least popular movies.
- Explore movie release-year trends.
- Create meaningful visualizations to understand the data.

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Jupyter Notebook | Development environment |
| NumPy | Numerical operations |
| Pandas | Data manipulation and analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |

## 📂 Project Structure

```text
Netflix-Movie-Data-Analysis/
│
├── movie data analysis.ipynb
├── mymoviedb.csv
└── README.md
```

## 🔍 Project Workflow

### 1. Data Loading and Exploration
- Imported the required Python libraries.
- Loaded the movie dataset using Pandas.
- Examined the dataset using `head()`, `info()`, and `describe()`.
- Checked duplicate records and dataset structure.

### 2. Data Cleaning and Preprocessing
- Converted the release date column into a year-based format.
- Removed unnecessary columns such as Overview, Original_Language, and Poster_Url.
- Handled missing values.
- Checked the dataset for inconsistencies.

### 3. Rating Categorization
Categorized the `Vote_Average` column into four groups using Pandas `qcut()`:

- Popular
- Average
- Below Average
- Not Popular

This makes movie rating distributions easier to understand.

### 4. Genre Analysis
- Split multiple genres into individual values.
- Used Pandas `explode()` to create separate rows for each genre.
- Converted the Genre column into a categorical data type.
- Analyzed the frequency of different movie genres.

### 5. Data Visualization
Used Matplotlib and Seaborn to create visualizations for:

- Movie genre distribution.
- Vote average distribution.
- Movie popularity analysis.
- Release-year distribution.

## 📊 Key Analysis Questions

This project explores the following questions:

1. What is the most frequent movie genre?
2. Which vote category has the highest number of movies?
3. Which movie has the highest popularity, and what is its genre?
4. Which movie has the lowest popularity, and what is its genre?
5. Which year has the highest number of movie releases?

## 📈 Key Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Data Manipulation using Pandas
- Numerical Analysis using NumPy
- Data Visualization
- Handling Missing Values
- Working with Categorical Data
- Data Transformation using `explode()` and `qcut()`

## 🚀 How to Run This Project

**Step 1: Clone the repository**

```bash
git clone https://github.com/your-username/your-repository-name.git
```

**Step 2: Navigate to the project folder**

```bash
cd Netflix-Movie-Data-Analysis
```

**Step 3: Install the required libraries**

```bash
pip install numpy pandas matplotlib seaborn jupyter
```

**Step 4: Launch Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5:** Open `movie data analysis.ipynb` and run the cells.

Make sure `mymoviedb.csv` is available in the project directory.

## 🔮 Future Improvements

- Perform deeper analysis of movie ratings and popularity.
- Explore relationships between popularity and vote averages.
- Create interactive dashboards using Plotly or Power BI.
- Add more advanced statistical analysis.
- Build a movie recommendation system using machine learning.

## 👨‍💻 Author

**Dipanjan Ghorai**

Data Science | Python | Exploratory Data Analysis

---

⭐ If you find this project interesting, consider giving this repository a star!

**Thank you for visiting this project!**
