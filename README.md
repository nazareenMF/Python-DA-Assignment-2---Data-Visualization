### Taxis Data Visualization Analysis
## Project Overview

This project explores the Seaborn Taxis dataset using Python. It focuses on inspecting the data, handling missing values, and creating visualizations to understand taxi trips, fares, tips, distances, payment methods, and pickup locations.

The analysis is completed in a Jupyter Notebook using Pandas, NumPy, Matplotlib, and Seaborn.
## Dataset
- Dataset: Seaborn Taxis dataset
- Rows: 6,433
- Columns: 14
The dataset includes information such as:
- Pickup and drop-off timestamps
- Number of passengers
- Trip distance
- Fare, tip, tolls, and total amount
- Taxi colour
- Payment method
- Pickup and drop-off zones
- Pickup and drop-off boroughs
The notebook loads the dataset directly with:
df = sns.load_dataset("taxis")
## Tools and Libraries
- Python – programming language
- Jupyter Notebook – development environment
- Pandas – data loading, inspection, and manipulation
- NumPy – numerical operations
- Matplotlib – chart creation and customization
- Seaborn – statistical data visualization
## Data Inspection and Cleaning
The notebook includes the following steps:
1. Load the Taxis dataset.
2. Preview the first and last rows.
3. Check the dataset shape, columns, data types, and unique values.
4. Inspect missing values in each column.
5. Check for duplicate rows and remove duplicates.
6. Fill missing numerical values using the median.
7. Fill missing categorical values using the mode.
8. Remove rows with missing pickup timestamps.
9. Check missing values again after cleaning.
## Visualizations
The notebook creates the following visualizations:
# Matplotlib / Pandas
- Line chart: Fare over time using the pickup timestamp.
- Bar chart: Total fare by pickup borough.
- Pie chart: Trip distribution by payment method.
- Histogram: Distribution of taxi trip distances.
- Box plot: Tip distribution by pickup borough.
##  Seaborn
- Count plot: Number of trips by pickup borough.
- Scatter plot: Relationship between trip distance and fare, with pickup borough as the colour grouping.
- Heatmap: Correlation between distance, fare, tip, tolls, and total.
- Pair plot: Pairwise relationships between distance, fare, tip, and total, coloured by pickup zone. The notebook focuses on the 15 most common pickup zones for this plot.
- Violin plot: Fare distribution by payment method.
The charts use customized colours, titles, labels, legends, and grid lines to improve readability.
## How to Run the Project
1. Clone or download this repository.
2. Install the required libraries:
   pip install pandas numpy matplotlib seaborn jupyter
3. Open Jupyter Notebook:
   jupyter notebook
4. Open Python DA Assignment 2 - Data Visualization.ipynb.
5. Run the notebook cells from top to bottom.
Note: The notebook loads the Taxis dataset through Seaborn using sns.load_dataset("taxis"). An internet connection may be needed if the dataset is not already cached locally.

## Project File
- Python DA Assignment 2 - Data Visualization.ipynb – notebook containing the data inspection, cleaning steps, and visualizations.
## Skills Demonstrated
- Dataset loading and exploration
- Missing-value handling
- Duplicate checking and removal
- Numerical and categorical data processing
- Data visualization with Matplotlib and Seaborn
- Customizing charts for clear presentation
- Exploring relationships and distributions in data
