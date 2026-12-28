# Netflix Data Cleaning and Exploratory Data Analysis

## Project Overview

This project focuses on cleaning and exploring the Netflix Movies and TV Shows dataset using Python.

The main objective is to improve data quality by handling missing values, removing duplicate records, standardizing text data, correcting data types, and preparing the dataset for analysis.

Exploratory Data Analysis (EDA) is also performed to identify patterns and trends in Netflix content.

## Dataset

The dataset used in this project is the Netflix Movies and TV Shows dataset.

It contains information about Netflix titles, including:

- Show ID
- Content Type (Movie or TV Show)
- Title
- Director
- Cast
- Country
- Date Added
- Release Year
- Rating
- Duration
- Genre
- Description

The dataset provides information about Netflix's content catalogue and helps explore trends in movies and television shows.

## Tools and Technologies

The following tools and libraries were used:

- **Python:** Main programming language.
- **Pandas:** Data cleaning and manipulation.
- **NumPy:** Numerical operations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical data visualization.
- **Jupyter Notebook:** Writing and executing Python code.
- **Visual Studio Code:** Development environment.

## Data Cleaning Process

The following data-cleaning steps were performed to improve the quality and consistency of the Netflix dataset:

1. **Data Loading:** Imported the Netflix dataset using Pandas.

2. **Data Exploration:** Examined the dataset structure, columns, data types, and statistical information.

3. **Missing Value Handling:** Replaced missing values in selected text columns such as director, cast, country, and rating with appropriate labels.

4. **Duplicate Removal:** Identified and removed duplicate records to maintain data consistency.

5. **Data Type Conversion:** Converted the date_added column into datetime format and standardized the release_year column.

6. **Duration Extraction:** Extracted numerical duration values and their corresponding units (minutes or seasons) into separate columns.

7. **Text Standardization:** Removed unnecessary spaces and standardized text formatting.

8. **Data Validation:** Checked missing values, duplicate records, and data types after cleaning.

9. **Exporting Cleaned Data:** Saved the cleaned dataset as a separate CSV file while preserving the original dataset.

## Exploratory Data Analysis (EDA)

After cleaning the dataset, Exploratory Data Analysis was performed to identify patterns and understand Netflix's content catalogue.

The following analyses and visualizations were created:

- **Content Type Distribution:** Compared the number of Movies and TV Shows.
- **Content Added Over Time:** Analyzed how Netflix content additions changed over the years.
- **Release Year Analysis:** Examined the distribution of titles by release year.
- **Country Analysis:** Identified the top 10 countries contributing content to Netflix.
- **Genre Analysis:** Identified the most common genres available on Netflix.
- **Content Rating Analysis:** Examined the distribution of different content ratings.
- **Movie Duration Analysis:** Analyzed movie runtimes using statistical measures and visualizations.

## Key Findings

The analysis provides insights into Netflix's content catalogue:

- Movies account for a larger share of the dataset compared to TV Shows.
- Netflix's content additions vary across different years.
- The United States is among the leading countries contributing titles to the catalogue.
- The genre analysis highlights the most frequently listed content categories.
- Content ratings help identify the audience classifications represented in the catalogue.
- Movie duration analysis provides an understanding of typical movie runtimes.

These findings help summarize the content distribution and characteristics of Netflix's catalogue.

## Project Structure

```text
cleaning the data/
│
├── netflix_cleaning.ipynb
├── netflix_cleaned.csv
├── README.md
└── archive (1)/
    └── netflix_titles.csv
```

## How to Run the Project

1. Clone or download this repository.
2. Install Python on your system.
3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

4. Open the project folder in Visual Studio Code.
5. Open `netflix_cleaning.ipynb`.
6. Select your Python kernel.
7. Run the notebook cells sequentially.
8. The cleaned dataset will be generated as `netflix_cleaned.csv`.

## Key Findings

The analysis of 8,807 Netflix titles revealed the following insights:

- **Content Distribution:** The dataset contains 6,131 Movies and 2,676 TV Shows, indicating that Movies form the larger share of the catalogue.
- **Movie Duration:** The average movie duration is approximately 99.58 minutes.
- **Genre Diversity:** The dataset contains 73 unique genre categories.
- **Data Quality:** No duplicate rows remained after the cleaning process.
- **Missing Values:** 10 records had missing date_added values, while 3 records had missing duration values. These were retained rather than filled with assumed information.

The analysis demonstrates how data cleaning and exploratory analysis can help identify patterns and improve understanding of Netflix's content catalogue.
## Conclusion

This project demonstrates practical data-cleaning and exploratory data analysis skills using Python. It highlights the importance of data quality and shows how raw data can be transformed into a structured dataset suitable for further analysis.
