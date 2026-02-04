# Exploratory Data Analysis (EDA) on Iris Dataset

## 1. Project Title
**Exploratory Data Analysis of the Iris Flower Dataset**

## 2. Introduction
The Iris flower dataset is one of the most famous datasets in the field of data science and machine learning. Collected by botanist Ronald Fisher in 1936, it serves as a canonical example for classification problems and pattern recognition. 

The primary purpose of this project is to perform **Exploratory Data Analysis (EDA)**. EDA is a critical step in the data science pipeline that allows us to understand the underlying structure of the data, and test underlying assumptions. By visualizing and analyzing the data before applying machine learning models, we can gain valuable insights into feature importance and class separability.

## 3. Dataset Description
- **Source**: The dataset used in this project is the classic Iris dataset, often found in the UCI Machine Learning Repository. A local copy `iris.csv` is included in this repository.
- **Number of Samples**: 150 (50 samples for each of the 3 species)
- **Number of Classes**: 3 (Iris-setosa, Iris-versicolor, Iris-virginica)
- **Features**:
  - **Sepal Length (cm)**: The length of the sepal.
  - **Sepal Width (cm)**: The width of the sepal.
  - **Petal Length (cm)**: The length of the petal.
  - **Petal Width (cm)**: The width of the petal.
  - **Species**: The target variable identifying the flower species.

## 4. Tools and Technologies Used
The analysis is performed using **Python** and standard data science libraries:
- **Pandas**: For data manipulation and analysis (loading the CSV, cleaning data).
- **NumPy**: For numerical computations.
- **Matplotlib**: For basic plotting and visualization.
- **Seaborn**: For statistical data visualization (heatmaps, pair plots).

## 5. Exploratory Data Analysis Steps
The project follows a structured approach to EDA:
1.  **Data Loading and Inspection**: Loading `iris.csv` into a Pandas DataFrame and inspecting the first few rows, data types, and shape.
2.  **Statistical Summary**: Generating descriptive statistics (mean, median, std, min, max) to understand central tendencies and spread.
3.  **Univariate Analysis**: Analyzing individual features to understand their distributions.
4.  **Bivariate and Multivariate Analysis**: Exploring relationships between pairs of variables and how they distinguish between species.

## 6. Visualizations
Visualizations play a key role in interpreting the data. The following plots are generated:
- **Histograms**: To visualize the distribution of each feature.
- **Box Plots**: To detect outliers and compare distributions across species.
- **Pair Plots**: To define the relationship between every pair of features, colored by species.
- **Violin Plots**: To visualize the distribution of the data and its probability density.

## 7. Key Insights and Observations
- **Species Separability**: *Iris-setosa* is easily separable from the other two species based on petal length and petal width.
- **Overlap**: *Iris-versicolor* and *Iris-virginica* show some overlap in their feature distributions, making them harder to distinguish compared to *Iris-setosa*.
- **Outliers**: Some outliers were observed in sepal width for *Iris-setosa*.


## 8. Conclusion
This EDA confirms that the Iris dataset is balanced and relatively clean. The analysis highlights that petal dimensions are the most discriminative features for classifying the species. Understanding these relationships is crucial before training any classification model.

## 9.How to Run the Project
To reproduce this analysis on your local machine:

1.  **Clone the Repository**:
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2.  **Install Dependencies**:
    Ensure you have Python installed, then run:
    ```bash
    pip install pandas numpy matplotlib seaborn jupyter
    ```

3.  **Run the Notebook**:
    Launch Jupyter Notebook and open the file:
    ```bash
    jupyter notebook "1.1. Exploratory Data Analysis.ipynb"
    ```
