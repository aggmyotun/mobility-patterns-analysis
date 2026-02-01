# Big Data Mobility: Parallel Processing & Travel Pattern Analysis

## 🧠 Background & Motivation

**Big Data Mobility** is a data analytics project focused on analysing large-scale transportation and mobility data from the **U.S. Bureau of Transportation Statistics (BTS)**. As mobility datasets continue to grow rapidly, traditional serial data processing methods become slow and inefficient.

This project explores how **big data analytics and parallel processing** can improve performance, insight generation, and decision-making in transportation planning. The goal is to analyse massive travel datasets efficiently while extracting meaningful insights into travel behaviour.

---

## 🚀 Features

### 📊 Large-Scale Data Analysis
- Analyses millions of travel records from BTS datasets.
- Examines population staying at home versus travelling.
- Studies trip frequency across multiple distance categories.

### ⚡ Parallel vs Serial Processing
- Compares **Pandas (serial processing)** with **Dask (parallel processing)**.
- Measures computation time and processing efficiency.
- Demonstrates scalability using multiple processors.

### 🧮 Predictive & Statistical Insights
- Generates descriptive statistics such as mean and trends.
- Identifies travel behaviour patterns based on trip distance.
- Tests hypotheses related to parallel processing efficiency.

### 📈 Data Visualisation
- Weekly trends of population staying at home.
- Comparison between people travelling and staying at home.
- Distribution of trips by distance range.
- Performance comparison charts for Pandas vs Dask.

---

## 🛠️ Tools and Technologies Used

- **Python** – Core programming language
- **Pandas** – Serial data processing and analysis
- **Dask** – Parallel and distributed data processing
- **Matplotlib** – Data visualisation
- **CSV Datasets** – Bureau of Transportation Statistics (BTS) data
- **Parallel Computing Techniques** – Multi-processor execution
- **GitHub** – Version control and collaboration

---

## 🧩 Architecture & Workflow

### Data Processing Pipeline

1. **Data Acquisition**
   - Load BTS datasets using Pandas and Dask.
   - Support large-scale CSV data.

2. **Data Pre-processing**
   - Identify dependent and independent variables.
   - Handle missing values and prepare data for analysis.

3. **Data Cleaning**
   - Detect and remove duplicate records.
   - Handle NaN values and optimise data types.

4. **Data Processing**
   - Perform serial processing using Pandas.
   - Implement parallel processing using Dask.
   - Compare performance and computation times.

5. **Data Analysis & Visualisation**
   - Conduct statistical analysis and trend exploration.
   - Create visualisations to communicate insights clearly.

---

## 📁 Project Structure

The project follows a modular structure for clarity and scalability:

- **data/** – Raw BTS datasets (`Tripfulldata.csv`, `traveldistance.csv`)
- **scripts/** – Python scripts for each project stage  
  - `data_acquisition.py`  
  - `data_preprocessing.py`  
  - `data_cleaning.py`  
  - `parallel_computing.py`  
  - `data_analysis.py`  
  - `data_visualisation.py`
- **plots/** – Generated charts and figures
- **report/** – Project report and documentation
- **README.md** – Project overview

---

## 📊 Results & Findings

- Parallel processing with **Dask** significantly reduced computation time.
- Performance improved as the number of processors increased.
- Clear mobility patterns were identified, including:
  - Weekly home-stay behaviour
  - Travel frequency by distance category
  - Trends in population mobility
- Visualisations made complex datasets easier to interpret.

---

## ✅ Conclusion

**Big Data Mobility** demonstrates how parallel processing and big data analytics can enhance transportation data analysis. By comparing serial and parallel approaches, the project highlights the efficiency gains of distributed computing when handling large datasets.

The project supports data-driven decision-making in transportation planning and policy development by providing faster analysis, clearer insights, and effective visual communication of results.
