# Netflix Data Analysis

An exploratory data analysis (EDA) project using **Python, Pandas, and Matplotlib** to explore Netflix's movies and TV shows dataset and visualize patterns in its content library.

## Project Overview

This project explores the Netflix titles dataset to understand the distribution of movies and TV shows, content ratings, movie durations, release-year trends, and the countries contributing the most titles.

The analysis is performed in a Jupyter Notebook, with charts saved in the `Charts/` directory.

## Objectives

- Compare the number of Movies and TV Shows.
- Explore the distribution of content ratings.
- Analyze the duration of Netflix movies.
- Examine how the number of titles varies by release year.
- Identify the top 10 countries by number of titles.
- Compare movie and TV show release trends over time.

## Tools & Libraries

- **Python**
- **Pandas** – data loading, cleaning, filtering, grouping, and aggregation
- **Matplotlib** – data visualization
- **Jupyter Notebook** – analysis environment

## Dataset

The project uses `netflix_titles.csv`, which contains information about Netflix titles, including fields such as:

- Title
- Type (Movie or TV Show)
- Director and cast
- Country
- Date added
- Release year
- Rating
- Duration
- Listed-in (genres/categories)
- Description

The CSV file is included in this repository.

## Data Cleaning

The notebook loads the CSV file into a Pandas DataFrame and removes rows containing missing values using `dropna()`. For the movie-duration analysis, the duration field is converted from text (for example, `"90 min"`) into an integer so it can be plotted as a numerical distribution.

**Note:** Dropping every row with at least one missing value can remove a substantial amount of data. This is the cleaning approach used in the current notebook; a future improvement would be to handle missing values column by column based on the analysis.

## Analysis & Visualizations

The notebook currently creates the following visualizations:

### 1. Movies vs TV Shows

Compares the number of movies and TV shows in the cleaned dataset.

![Movies vs TV Shows](Charts/Movies_vs_tv_shows.png)

### 2. Content Rating Distribution

Shows the percentage distribution of titles across content ratings.

![Content Rating Distribution](Charts/rating.png)

### 3. Movie Duration Distribution

Uses a histogram to explore the runtime distribution of movies.

![Movie Duration Distribution](Charts/movie_duration_histogram.png)

### 4. Release Year vs Number of Titles

Uses a scatter plot to show the number of titles associated with each release year.

![Release Year Distribution](Charts/release_year_scatter.png)

### 5. Top 10 Countries

Highlights the ten countries with the highest number of titles in the dataset.

![Top 10 Countries](Charts/Top_10_country.png)

### 6. Movies and TV Shows Released Over Time

Compares yearly movie and TV show release trends using two line charts.

![Movies and TV Shows Over Time](Charts/Comparison_Movies_TV_shows.png)

## Repository Structure

```text
Netflix-Data-Analysis/
│
├── Charts/
│   ├── Comparison_Movies_TV_shows.png
│   ├── Movies_vs_tv_shows.png
│   ├── Top_10_country.png
│   ├── movie_duration_histogram.png
│   ├── rating.png
│   └── release_year_scatter.png
│
├── netflix_data_analysis.ipynb
├── netflix_titles.csv
└── README.md
```

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/xevrith/Netflix-Data-Analysis.git
   ```

2. Move into the project directory:
   ```bash
   cd Netflix-Data-Analysis
   ```

3. Install the required libraries:
   ```bash
   pip install pandas matplotlib jupyter
   ```

4. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

5. Open `netflix_data_analysis.ipynb` and run the cells.

## Key Learning Outcomes

- Loading and exploring CSV data with Pandas.
- Handling missing values.
- Filtering rows and selecting relevant columns.
- Using `value_counts()`, `groupby()`, and aggregation.
- Converting text-based values into numerical data.
- Creating bar charts, pie charts, histograms, scatter plots, and line charts with Matplotlib.
- Saving visualizations as image files.

## Future Improvements

- Use more targeted missing-value treatment instead of dropping every row with null values.
- Explore genres, directors, and actors.
- Analyze content additions over time using the `date_added` column.
- Compare movie and TV show trends across countries.
- Add concise, data-backed findings to explain what each chart reveals.

## About

This is a hands-on data analysis project created to practice data manipulation with Pandas and data visualization with Matplotlib.
