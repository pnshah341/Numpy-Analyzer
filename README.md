<div align="center">

# 📊 NumPy Analyzer

### A Menu-Driven Data Analysis Toolkit using Python, NumPy & OOP

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Array%20Computing-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![Project](https://img.shields.io/badge/Project-PR.%208-success)

**Create • Calculate • Combine • Search • Analyze**

</div>

---

## 📌 About The Project

**NumPy Analyzer** is a beginner-friendly, menu-driven Python project that uses the **NumPy library** and **Object-Oriented Programming (OOP)** concepts.

It allows users to create and manage 1D, 2D and 3D arrays, perform mathematical operations, search and filter values, and calculate statistical results through a simple console menu.

## 🎯 Project Objective

To develop a NumPy Analyzer that integrates NumPy functionalities and OOP principles in one toolkit. The program performs common data operations, statistical analysis and mathematical computations on datasets using NumPy arrays.

## ✨ Features

| Feature | What it does |
|---|---|
| 🔢 Array Creation | Create 1D, 2D and 3D arrays |
| 🎯 Indexing & Slicing | Access individual elements, rows, columns and array ranges |
| ➕ Mathematical Operations | Addition, subtraction, multiplication and division |
| ✖️ Dot & Matrix Product | Dot product and matrix multiplication on compatible 2D arrays |
| 🔗 Combine & Split | Concatenate arrays and split an array into smaller parts |
| 🔍 Search | Find a specific value and its index |
| ↕️ Sort | Sort values in ascending or descending order |
| 🧹 Filter | Select values using a user-defined condition |
| 📈 Aggregates | Sum, mean, median, standard deviation and variance |
| 📊 Statistics | Minimum, maximum, percentiles and correlation coefficients |
| 🧩 OOP Concepts | Constructors, encapsulation, private methods, class methods and static methods |
| 🖥️ Menu Interface | Select operations from a menu and exit safely |

## 🛠️ Technologies Used

- **Python 3** – Main programming language
- **NumPy** – Array handling and numerical calculations
- **Jupyter Notebook** – Development environment
- **Markdown** – Project documentation

## 🧠 OOP Concepts Implemented

The project uses a class named `DataAnalytics`.

- **Class & Object:** `DataAnalytics` groups the project operations; an object is created in `main()`.
- **Constructor:** `__init__()` initializes the array.
- **Encapsulation:** The array is stored in the private attribute `__array`.
- **Private Method:** `__show_array()` is used internally to display the current array.
- **Class Method:** `from_list()` creates an object from a list.
- **Static Method:** `is_valid_choice()` checks whether a menu choice is within a specified range.

## 📂 Project Structure

```text
NumPy-Analyzer/
│
├── NumPy_Analyzer_Project.ipynb
├── README.md
└── screenshots/
    ├── 01-array-creation.jpg
    ├── 02-indexing-slicing.jpg
    ├── 03-mathematical-operations.jpg
    ├── 04-combine-arrays.jpg
    ├── 05-search-sort-filter.jpg
    ├── 06-statistics-menu.jpg
    ├── 07-mean-result.jpg
    └── 08-exit-screen.jpg
```

## ⚙️ Installation & Setup

### 1. Install Python

Install Python 3 if it is not already installed.

### 2. Install NumPy

```bash
pip install numpy
```

### 3. Install Jupyter Notebook (if required)

```bash
pip install notebook
```

### 4. Open the Project

```bash
jupyter notebook
```

Open `NumPy_Analyzer_Project.ipynb` and run the cells from top to bottom.

## ▶️ How to Use

1. Run the notebook cells in order.
2. The main menu appears in the final code cell.
3. Enter the number of the operation you want to perform.
4. Follow the prompts and enter the requested values.
5. Select **6** from the main menu to exit.

---

## 🖥️ Project Output & Screenshots

The following screenshots are captured from the NumPy Analyzer program and show its main features.

### 1. Welcome Menu & 2D Array Creation

<p align="center">
  <img src="screenshots/01-array-creation.jpg" alt="Welcome menu and 2D array creation" width="850">
</p>

### 2. Indexing & Slicing

<p align="center">
  <img src="screenshots/02-indexing-slicing.jpg" alt="Array slicing output" width="850">
</p>

### 3. Mathematical Operations – Addition

<p align="center">
  <img src="screenshots/03-mathematical-operations.jpg" alt="Array addition output" width="850">
</p>

### 4. Combine Arrays

<p align="center">
  <img src="screenshots/04-combine-arrays.jpg" alt="Combined array output" width="850">
</p>

### 5. Search, Sort & Filter

<p align="center">
  <img src="screenshots/05-search-sort-filter.jpg" alt="Array sorting output" width="850">
</p>

### 6. Aggregate & Statistical Operations

<p align="center">
  <img src="screenshots/06-statistics-menu.jpg" alt="Aggregate and statistics menu" width="850">
</p>

### 7. Mean Calculation Result

<p align="center">
  <img src="screenshots/07-mean-result.jpg" alt="Mean calculation result" width="850">
</p>

### 8. Exit Screen

<p align="center">
  <img src="screenshots/08-exit-screen.jpg" alt="NumPy Analyzer exit screen" width="850">
</p>

---

## 📐 Assumptions & Notes

- Array elements are entered as numeric values.
- For element-wise mathematical operations, the second array must have the same shape as the original array.
- For concatenation, arrays are combined along **axis 0** and must have compatible dimensions.
- Splitting is performed along **axis 0**. The first dimension must be divisible by the selected number of parts.
- Sorting is performed along the last axis (row-wise for a 2D array).
- Filtering in this version selects values greater than the entered limit.
- Correlation is calculated between arrays containing the same number of elements.
- Dot product and matrix multiplication require compatible 2D array dimensions.
- Division by zero is not allowed.

## 📚 What I Learned

- Creating and manipulating NumPy arrays.
- Applying mathematical and statistical functions.
- Using indexing, slicing, sorting and filtering.
- Combining and splitting arrays.
- Applying OOP concepts in a practical Python project.
- Building a menu-driven console application.
- Writing project documentation using Markdown.

## 🏁 Conclusion

The **NumPy Analyzer** project brings together NumPy array operations, mathematical calculations, statistical functions and OOP concepts in a single menu-driven application. It provides practical experience in Python programming and basic data analysis.

---

<div align="center">

**PR. 8 – NumPy Analyzer**

*Made with Python, NumPy & Jupyter Notebook* 💙

</div>
