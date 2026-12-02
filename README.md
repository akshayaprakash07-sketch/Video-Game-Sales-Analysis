# Video-Game-Sales-Analysis
"Exploratory Data Analysis of video game sales using Python, Pandas, NumPy, and Matplotlib."

# Video Game Sales Analysis 🎮

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) of a video game sales dataset using Python. The objective is to identify sales trends, compare video game genres and platforms, and understand relationships between regional and global sales.

## Dataset
- **Source:** [Kaggle – Video Game Sales](https://www.kaggle.com/datasets/gregorut/videogamesales)
- **File:** `vgsales.csv`
- Contains information about video game names, platforms, release years, genres, publishers, and sales across different regions.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab

## Project Workflow
1. Loaded and explored the dataset.
2. Checked for missing values and duplicate records.
3. Handled missing publisher values by replacing them with "Unknown".
4. Performed filtering and sorting operations.
5. Grouped data by genre, platform, and publisher.
6. Analyzed regional sales correlations.
7. Created visualizations to identify sales trends and patterns.

## Key Observations
- **Genre:** Action games recorded the highest total global sales, while Strategy games recorded the lowest.
- **Platform:** PS2 recorded the highest total global sales among all platforms.
- **Yearly Trend:** Global sales of games released peaked in 2008 at 678.90 million units.
- **Regional Sales:** North American sales showed a strong positive correlation with global sales (0.94), followed by European sales (0.90).
- **Data Quality:** The dataset contained missing values in the Year and Publisher columns, but no duplicate records were found.

## Conclusion
The analysis highlights differences in video game sales across genres, platforms, years, and regions. Action games and the PS2 platform contributed significantly to overall global sales. Regional sales analysis also revealed a strong relationship between North American and global sales.

This project helped me gain practical experience in data cleaning, data manipulation, exploratory data analysis, and data visualization using Python.

## Repository Contents
- `/kaggle/input/datasets/ulrikthygepedersen/video-games-sales/video_games_sales.csv` – Dataset
- `Video_Game_Sales_Analysis.ipynb` – Jupyter Notebook containing the analysis

