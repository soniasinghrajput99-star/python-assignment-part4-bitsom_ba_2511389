# Student Performance Analysis & Prediction  
**Assignment Part 4: Data Visualization & Machine Learning**

## Project Overview  
This project focuses on performing end-to-end data analysis on a student performance dataset. I used **Pandas** for data handling, **Matplotlib** and **Seaborn** for data visualization, and **Scikit-learn** to build a Logistic Regression model that predicts whether a student will pass or fail based on academic scores and study habits.

---

## Files in this Repository  
- `part4_visualization_ml.ipynb`: Main Jupyter notebook with complete analysis, code, and outputs.  
- `students.csv`: Dataset used for the project.  
- `plot1_bar.png` to `plot5_line.png`: Visualizations created using Matplotlib.  
- `plot6_seaborn_bar.png` and `plot7_seaborn_scatter.png`: Visualizations created using Seaborn.  
- `plot8_feature_importance.png`: Visualization showing feature impact on model predictions.  

---

## Technical Approach & Logic  

### Task 1: Data Exploration (Pandas)  
I began by loading the dataset and exploring its structure. Using `.describe()`, I analyzed the distribution of scores, and `.value_counts()` helped understand the ratio of passing and failing students.  

- **Key Logic**: To identify the top-performing student, I calculated the average score across all subjects using `mean(axis=1)`. This provided a more balanced evaluation of performance rather than relying on a single subject.

---

### Task 2: Matplotlib Visualizations  
I created multiple plots to understand different aspects of the dataset:

- **Bar Chart**: Displays average scores across subjects.  
- **Histogram**: Shows the distribution of Math scores with a mean reference line.  
- **Scatter Plot**: Compares study hours with average scores, highlighting pass/fail outcomes.  
- **Box Plot**: Examines attendance differences between passing and failing students.  
- **Line Plot**: Tracks subject-wise performance trends across students.  

---

### Task 3: Seaborn & Comparison  
Seaborn was used to create more visually appealing and statistically informative plots with less code.

- **Observation**: Seaborn simplifies handling categorical data and supports features like automatic grouping and regression lines. However, Matplotlib provides better control when fine-tuning plot details.

---

### Task 4: Machine Learning Pipeline  
I implemented a Logistic Regression model to classify students as pass or fail.

1. **Preprocessing**: Features (scores, attendance, study hours) were separated from the target variable (`passed`). I applied `StandardScaler` to normalize the data.  
2. **Training**: The dataset was split into training (80%) and testing (20%) sets. The model was then trained on the training data.  
3. **Feature Importance**: Model coefficients were analyzed to understand which factors most influenced predictions. These were visualized using a bar chart, where positive values indicate a higher chance of passing.

---

## How to Run  

1. Install the required libraries:
   ```bash
   pip install pandas matplotlib seaborn scikit-learn
   ```

2. Open the notebook:
   ```bash
   jupyter notebook part4_visualization_ml.ipynb
   ```

3. Run all cells to view the complete analysis and results.

---

## Conclusion  
The analysis indicates that **attendance** and **study hours** play a significant role in student performance. While the dataset is relatively small, the model demonstrates how machine learning can be applied to predict outcomes and identify key influencing factors.

---

### Submission Checklist  
- [x] Jupyter notebook with outputs displayed  
- [x] All 8 plots (.png files) included  
- [x] Code contains proper logic and explanations  
- [x] Repository is public and accessible  
