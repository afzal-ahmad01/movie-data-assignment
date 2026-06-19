# Movie Data Analysis Assignment

This repository contains a Python-based data analysis project that explores a comprehensive movie dataset. The analysis is performed within a Jupyter Notebook using the `pandas` library to clean, manipulate, and extract specific insights from the data.

---

## 📁 Repository Structure

* **`Movie_Data_Assignment.ipynb`**: The main Jupyter Notebook containing the Python code, data cleaning steps, and solutions to the assignment questions.
* **`movie.csv`**: The dataset containing detailed information about movies, including titles, release years, certificates, gross earnings, and IMDB ratings.

---

## 🚀 Key Features & Solutions

The project covers several essential data science and analysis workflows:
* **Data Cleaning & Type Casting**: Fixed data type mismatch errors by safely converting string objects (like `Released_Year`) into numeric values using `pd.to_numeric`.
* **Conditional Filtering**: Extracted specific subsets of data, such as movies released between 2010 and 2020 with specific content certificates (`UA` or `A`).
* **Statistical Analysis**: Calculated dataset metrics like the median gross earnings to isolate high-performing vintage movies (released before the year 2000).

---

## 🛠️ Prerequisites & Setup

To run this notebook locally on your machine, ensure you have the following installed:

* Python 3.x
* Pandas Library
* Jupyter Notebook / JupyterLab

### Installation

You can install the required package using pip:

```bash
pip install pandas jupyter
