# Student Performance Data Analysis

## 📖 Overview
This repository contains a data analysis project completed as part of a Data Science/Analysis internship. The project focuses on exploring the **Student Performance Dataset** (specifically the Math subject) to uncover insights regarding student grades, study habits, and demographic factors. 

The workflow follows standard data science practices: **Load → Clean → Analyze → Visualize → Conclude**.

## 📊 Dataset
The analysis is based on the `student-mat.csv` dataset, which contains:
- **395** student records
- **33** features including demographics, family background, and academic performance.
- **Target Variable:** `G3` (Final Grade, scale 0-20).

## 🎯 Objectives
1. **Data Cleaning & Exploration:** Check for missing values, duplicates, and inspect data types.
2. **Statistical Analysis:** 
   - Calculate the average final grade.
   - Count high-performing students (Grade > 15).
   - Analyze the correlation between study time and final grades.
   - Compare average performance by gender.
3. **Data Visualization:** Create insightful plots to represent the findings visually.

## 🔍 Key Findings
- **Overall Performance:** The average final grade (`G3`) across all students is **10.42** out of 20.
- **High Achievers:** **40 students** (approx. 10.1%) scored above 15 in their final grade.
- **Study Time vs. Grades:** The correlation between `studytime` and `G3` is **0.098**. This indicates a very weak positive relationship, suggesting that in this specific dataset, the amount of time spent studying alone does not strongly predict the final math grade.
- **Gender Comparison:** Male students performed slightly better on average (**10.91**) compared to female students (**9.97**).

## 📈 Visualizations
The project includes the following visualizations using **Matplotlib** and **Seaborn**:
1. **Histogram of Final Grades:** Shows the distribution of student grades.
2. **Scatter Plot (Study Time vs. Grades):** Visualizes the relationship between weekly study time categories and final grades.
3. **Bar Chart (Gender vs. Average Score):** Compares the average final grades between male and female students.

## 🛠️ Technologies Used
- **Python**
- **Pandas** (Data manipulation and analysis)
- **NumPy** (Numerical computing)
- **Matplotlib & Seaborn** (Data visualization)
- **Jupyter Notebook** (Interactive development and documentation)

## 🚀 How to Run
1. Clone this repository to your local machine.
2. Ensure you have Python installed along with the required libraries (`pandas`, `numpy`, `matplotlib`, `seaborn`).
3. Open the `Data_analysis_using_python.ipynb` file using Jupyter Notebook or Google Colab.
4. Run the cells sequentially to reproduce the analysis and visualizations.

```bash
# Install dependencies (if running locally)
pip install pandas numpy matplotlib seaborn jupyter
