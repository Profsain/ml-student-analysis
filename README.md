# Student Performance Analysis

This project analyzes student performance based on their math and English scores. It includes data cleaning, feature engineering, exploratory data analysis, and a machine learning model to predict student pass/fail status.

## Dataset

The dataset used in this project is `student_data.csv`, which contains the following columns:

*   `student_id`: Unique identifier for each student.
*   `first_name`: First name of the student.
*   `last_name`: Last name of the student.
*   `math_score`: Score in the math exam.
*   `english_score`: Score in the English exam.
*   `city`: City where the student resides.

## Installation

To run this project, you need to have Python and the following libraries installed:

*   pandas
*   matplotlib
*   scikit-learn

You can install these libraries using pip:

```bash
pip install pandas matplotlib scikit-learn
```

## Usage

1.  Clone this repository to your local machine.
2.  Make sure you have the required libraries installed.
3.  Open and run the `student_analysis.ipynb` notebook in a Jupyter environment.

The notebook will perform the following steps:

1.  Load the `student_data.csv` dataset.
2.  Clean the data by handling missing values.
3.  Create new features for analysis.
4.  Perform exploratory data analysis and visualize the results.
5.  Train a logistic regression model to predict student performance.
6.  Save the cleaned and analyzed data to `student_performance_analyzed.csv`.

## Data Cleaning and Feature Engineering

The following data cleaning and feature engineering steps are performed:

*   **Handle Missing Values**: Missing values in the `math_score` and `english_score` columns are replaced with the mean of their respective columns.
*   **Create `full_name`**: A new column `full_name` is created by combining the `first_name` and `last_name` columns.
*   **Create `average_score`**: The `average_score` is calculated as the average of the `math_score` and `english_score`.
*   **Create `pass_fail`**: A `pass_fail` column is added based on the `average_score`. A student passes if the average score is 50 or above.
*   **Create `performance_category`**: Students are categorized into "Excellent," "Good," "Average," or "Poor" based on their `average_score`.

## Exploratory Data Analysis

The analysis provides insights into the following:

*   Distribution of average scores.
*   Average scores by city.
*   Performance category distribution.
*   Top-performing students.

## Machine Learning Model

A logistic regression model is trained to predict whether a student will pass or fail based on their math score, English score, and city. The model's accuracy and performance are evaluated using a classification report and confusion matrix.

## Results

The analysis reveals the following key insights:

*   The overall pass rate is 94%.
*   Students from Abuja have the highest average scores, while students from Kano have the lowest.
*   The machine learning model achieves an accuracy of 95% in predicting student pass/fail status.

## How to Contribute

Contributions are welcome! If you have any suggestions or improvements, please create an issue or a pull request.
