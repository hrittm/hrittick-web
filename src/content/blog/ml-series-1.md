---
title: "ML Series 00"
description: "How to Explore and Understand Your Data"
pubDate: 2026-10-25
draft: false
---


Welcome to **Part 1** of my hands-on Machine Learning series! If you are new to ML, the biggest surprise is often this: **you will spend way more time looking at and preparing data than actually training fancy AI models.**

Before building a model that predicts housing prices or stock trends, you first need to get familiar with your dataset. In this post, we’ll cover:

1. Loading data into Python using **Pandas**.
2. Understanding **Features** vs. **Target**.
3. Inspecting your dataset using `.head()` and `.describe()`.

---

## 1. Bringing Data into Python with Pandas

In data science, **Pandas** is the go-to Python library for reading and manipulating tabular data (like spreadsheets or `.csv` files).

Let’s start by importing Pandas and loading a housing dataset:

```python
import pandas as pd

# Define the file path to your dataset
file_path = 'melbourne_housing_data.csv'

# Read the CSV file into a Pandas DataFrame
melbourne_data = pd.read_csv(file_path)

```

Think of a **DataFrame** as a supercharged Excel spreadsheet inside Python.

---

## 2. Terminology Check: Target vs. Features

Before doing anything else, you need to ask yourself two simple questions:

1. **What are we trying to predict?**
This is called the **Target** (conventionally saved as variable `y`). For housing data, our target is usually `Price`.
2. **What information are we using to make that prediction?**
These are called **Features** (conventionally saved as variable `X`). Features include things like number of bedrooms, square footage, building age, and location.

```python
# Selecting the Target (y)
y = melbourne_data.Price

# Selecting Features (X)
melbourne_features = ['Rooms', 'Bathroom', 'Landsize', 'Lattitude', 'Longtitude']
X = melbourne_data[melbourne_features]

```

> **Pro Tip:** Capitalization matters! `y` is lower-case because it’s a single column (a 1D vector). `X` is upper-case because it’s a table of multiple columns (a 2D matrix).

---

## 3. Taking a First Look: `.head()` and `.describe()`

When you get a new dataset, never assume it’s clean or complete. Always perform a quick check.

### Seeing a Preview with `.head()`

To see the first few rows of your features table, use `.head()`:

```python
X.head()

```

**What to look for:**

* Are the values formatted correctly?
* Do you see missing values (`NaN`)?
* Do the numbers match what you expect in the real world?

### Summary Statistics with `.describe()`

To get a quick high-level overview of numerical summary statistics across all columns, use `.describe()`:

```python
X.describe()

```

This output gives you:

* `count`: The number of non-missing rows.
* `mean`: The average value.
* `std`: Standard deviation (how spread out the data is).
* `min` / `max`: The minimum and maximum values.
* `25%`, `50%`, `75%`: Percentiles.

> **What to spot:** If the `count` is lower for one column than the others, that means you have missing data in that column! We will handle missing data in later posts, but finding it early saves hours of headaches.

---

## Wrap-Up & Next Steps

That’s all it takes to get started! In this post, we learned how to:

* Load datasets into Python using Pandas `read_csv()`.
* Identify our **Target (`y`)** and **Features (`X`)**.
* Briefly inspect data for missing values and summary stats.

In **Part 2**, we will take these features and target, feed them into our very first machine learning algorithm (**Decision Trees**), and make our first predictions!
