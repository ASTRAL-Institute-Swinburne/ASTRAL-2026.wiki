This guide introduces three of the most important libraries used for data analysis and visualisation:

* **NumPy** – working with numbers and arrays
* **Pandas** – opening and processing CSV data
* **Matplotlib** – creating graphs and plots

By the end of this guide, you will be able to:

* Open a CSV file
* Inspect and clean data
* Perform simple calculations
* Create clear and informative plots

---

# 1. Installing the Libraries

If you are using Anaconda, these libraries are already installed. Otherwise, install them using:

```bash
pip install numpy pandas matplotlib
```

## 2. Importing the Libraries

In almost all projects, these libraries are imported using standard names:

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

This makes code easier to read and is standard practice.

## 3. What Is a CSV File?

A **CSV (Comma-Separated Values)** file is a text file that stores data in rows and columns.

Example (`data.csv`):

```text
Time,Temperature
0,22.1
1,22.4
2,22.8
3,23.0
```

Each column has a **header**, and each row contains data values.

## 4. Opening a CSV File with Pandas

`pandas` uses a data structure called a **DataFrame**, which looks like a table.

```python
df = pd.read_csv("data.csv")
```

### Viewing the Data

```python
df.head()      # First 5 rows
df.tail()      # Last 5 rows
df.info()      # Data types and size
df.describe()  # Summary statistics
```


# 5. Accessing Columns and Rows

## Access a Column

```python
temperature = df["Temperature"]
```

## Access Multiple Columns

```python
subset = df[["Time", "Temperature"]]
```

## Access a Row by Index

```python
first_row = df.iloc[0]
```

---

# 6. Basic Data Processing

## Checking for Missing Data

```python
df.isna().sum()
```

## Removing Missing Data

```python
df_clean = df.dropna()
df_clean = df.dropna(subset=['column_name']) # Removes rows only if data from a particular column is missing
```

### Creating a New Column

```python
df["Temp_K"] = df["Temperature"] + 273.15
```

## 7. Introduction to NumPy

NumPy is used for **fast numerical calculations**.

### Converting a Column to a NumPy Array

```python
temp_array = df["Temperature"].to_numpy()
```

### Common NumPy Operations

```python
np.mean(temp_array) # Get the average
np.max(temp_array) # Get the maximum value
np.min(temp_array) # Get the minimum value
np.std(temp_array) # Get the standard deviation
```

## Numerical calculations using numpy

```python

temp_array = np.array([1,2,3,4,5])
result = 2 * temp_array # Produces the following array [2,4,6,8,10]

```

## Filtering data using a condition

`numpy` has the ability to create masks. These masks allows data to be filtered based on a condition provided.

```python

mask = brightness > 7 # This is the mask
data_filtered = data[mask] # This is how you apply a mask

```

You can apply a mask on a `numpy` array or a `pandas` DataFrame.

# 8. Creating Your First Plot with Matplotlib

## Simple Line Plot

```python
plt.plot(df["Time"], df["Temperature"])
plt.xlabel("Time (s)")
plt.ylabel("Temperature (°C)")
plt.title("Temperature vs Time")
plt.show()
```

# 9. Common Plot Types

## Scatter Plot

```python
plt.scatter(df["Time"], df["Temperature"])
plt.xlabel("Time")
plt.ylabel("Temperature")
plt.show()
```

## Histogram

```python
plt.hist(df["Temperature"], bins=10)
plt.xlabel("Temperature")
plt.ylabel("Frequency")
plt.show()
```

# 10. Improving Plot Quality

Good plots should be **clear and readable**.

```python
plt.figure(figsize=(8, 5)) # Create a figure with a certain size
plt.plot(df["Time"], df["Temperature"]) # plot inside the given figure
plt.grid(True)
plt.tight_layout() # Reduce the padding around the plot
plt.show()
```

# 11. Saving Plots to a File

```python
plt.plot(df["Time"], df["Temperature"])
plt.savefig("temperature_plot.png", dpi=300)
plt.close()
```

# Creating subplots

```python

plt.figure(figsize=(12,8))
plt.subplot(2,2,1) # Create a grid with 2 rows, 2 columns and plot in the first cell
plt.scatter(x,y) # This is plotted in the first cell
# Rest of the code as above

```

# 12. Typical Beginner Workflow

1. Import libraries
2. Load CSV data with Pandas
3. Inspect and clean data
4. Perform calculations (NumPy)
5. Plot results (Matplotlib)
6. Save or present results

---

# 13. Common Errors and Tips

* **File not found error**: Check the file path
* **KeyError**: Column name may be misspelled
* **Nothing appears on plot**: Did you call `plt.show()`?

# 14. Where to Go Next

Once you are comfortable with the basics, explore:

* Multiple plots on one figure
* Error bars
* Data filtering and grouping
* Reading Excel files
* Exporting processed data to new CSV files

# Final Note

These three libraries form the foundation of **scientific computing and data analysis in Python**. Mastering them will help you in physics, astronomy, engineering, data science, and beyond.
