# 📊 Matplotlib Learning Journey

## 📌 Introduction

This repository contains my practical learning and notes on **Matplotlib**, a powerful Python library used for data visualization.
I studied Matplotlib as part of my data science foundation, along with NumPy and Pandas.

---

## 🎯 What I Learned

###  Matplotlib Basics

* Understanding how to create simple plots using `plt.plot()`
* Working with X and Y data
* Displaying graphs using `plt.show()`

---

###  Basic Plotting

* Line plots
* Using markers (`marker='o'`, `marker='s'`)
* Multiple lines in one graph
* Using loops to generate multiple plots

---

###  Graph Customization

* Titles (`plt.title()`)
* Axis labels (`plt.xlabel()`, `plt.ylabel()`)
* Grid (`plt.grid(True)`)
* Legends (`plt.legend()`)

---

###  Different Plot Types

* Line chart
* Bar chart (`plt.bar()`)
* Scatter plot (`plt.scatter()`)
* Histogram (`plt.hist()`)
* Pie chart (`plt.pie()`)

---

###  NumPy + Matplotlib

* Visualizing mathematical functions:

  * `sin`, `cos`, `tan`
  * exponential (`np.exp`)
  * square root (`np.sqrt`)
* Understanding how continuous graphs work

---

###  Multiple Plots & Subplots

* Using `plt.subplot()` for multiple graphs
* Using `plt.subplots()` (professional method)
* Understanding rows, columns, and positions

---

###  Object-Oriented Plotting

* Using `fig` and `ax`
* Writing cleaner and more structured code:

  ```python
  fig, ax = plt.subplots()
  ax.plot(x, y)
  ```
* Better control over graphs

---

###  Pandas Visualization

* Plotting directly from DataFrames
* Using real datasets
* Understanding `.head()`,

###  Advanced Visualization

* Annotations (plt.annotate())
* Axis limits (plt.xlim(), plt.ylim())
* Custom ticks (plt.xticks(), plt.yticks())

### Real-World Data Visualization

* Working with CSV datasets
* Cleaning and organizing data
* Using:
  * sort_values()
  * groupby()
  * mean()

* Creating meaningful graphs from real-world data
  Example:
      avg_price = df.groupby("Year")["Selling_Price"].mean()
      plt.plot(avg_price.index, avg_price.values)


### Key Concepts I Understood
  * Difference between raw data and summarized data
  * Importance of data visualization in analysis
  * How to make graphs clean and readable
  * Understanding trends, patterns, and distributions

### Skills Gained
  * Data visualization using Python
  * Handling real datasets
  * Creating professional graphs
  * Preparing data for analysis and machine learning

### Tools Use
  * Python
  * NumPy
  * Pandas
  * Matplotlib

### Conclusion
    This learning helped me build a strong foundation in data visualization.
    I can now create clear and meaningful graphs from raw data, which is essential for data analysis and machine learning.
