# Math Visualization Assignment

## Project Description
This repository contains a comprehensive Python-based data visualization suite.
The project demonstrates how to visualize multiple standard mathematical functions in a single plot, graph a custom mixed algebraic equation smoothly, 
analyze student performance datasets through various statistical charts, and construct a simple linear regression prediction model.

## Libraries Used
* **NumPy**: Used for generating numerical data distributions, computing mathematical arrays, and calculating linear regression weights via polynomial fitting.
* **Matplotlib**: Used as the core plotting framework to design, customize, and export all statistical graphs and mathematical figures.

## How to Run the Code
1. Clone this repository to your local machine.
2. Make sure you have Python installed along with the required libraries:
   ```bash
   pip install numpy matplotlib


<img width="3000" height="1800" alt="function_plot" src="https://github.com/user-attachments/assets/4cde8fd9-004d-4d4d-a1b1-8eb8ff7c8c7a" />

<img width="2100" height="1500" alt="score_prediction" src="https://github.com/user-attachments/assets/2247c66f-de57-4c21-9364-4af59d22f43a" />

How does visualization help us understand mathematical functions and data?

Visualization transforms abstract formulas and raw numerical data into structured visual shapes, making patterns immediately recognizable to the human eye. 
For mathematical functions, it reveals critical behaviors like slopes, curves, intersection points, and growth rates across an interval. 
For datasets, it uncovers trends, clusters, and anomalies that are otherwise buried in rows of numbers, turning raw data into actionable insights.

Which plot was most useful in this assignment and why?

The Score Prediction Plot (Scatter Plot with the Best-Fit Line) was the most useful. 
While a standard scatter plot shows the historical relationship between midterm and final scores, adding the regression line turns static data into a predictive tool. 
It visually defines the positive correlation between the exams and enables clear, immediate forecasting of final outcomes based on midterm inputs.

What is the role of NumPy and Matplotlib in your project?

- NumPy serves as the computational engine.
  It efficiently creates arrays of coordinates using vectorized operations, handles the arithmetic for complex equations, and computes the exact slope and intercept for the line of best fit using least-squares matrix operations.
- Matplotlib serves as the presentation layer.
  It takes the numerical coordinates computed by NumPy and maps them onto a visual grid, managing critical presentation elements such as titles, line styles, axis markers, legends, and final file exports.

