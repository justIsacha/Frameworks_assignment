# CORD-19 Data Exploration

This repository contains exploratory work and analysis scripts for the **COVID-19 Open Research Dataset (CORD-19)**.  
The dataset is provided by the Allen Institute for AI in collaboration with several partners to support research on COVID-19 and related coronaviruses.

---

## 📂 Repository Structure
- `cord_19.py` — Python script for loading and exploring the `metadata.csv` file.  
- `covid-19.pdf` — Reference material or documentation.  
- `README.md` — Project documentation.


---

## 📊 Dataset Overview
- Source: [CORD-19 Dataset](https://www.semanticscholar.org/cord19)  
- File used: `metadata.csv`  
- Size: ~ several hundred thousand records (varies by release).  
- Key fields:  
  - `cord_uid` (unique identifier)  
  - `title`  
  - `abstract`  
  - `publish_time`  
  - `authors`  
  - `journal`  
  - `doi`

---

## 🚀 Tasks Implemented
1. **Data Loading**  
   - Load `metadata.csv` into a pandas DataFrame.  
   - Handle missing values and inconsistent datatypes.  

2. **Basic Exploration**  
   - Inspect structure, columns, and row counts.  
   - Summarize publication date ranges.  
   - Check null distributions and duplicates.  

3. **Next Steps**  
   - Text mining on abstracts and titles.  
   - Journal and author analysis.  
   - Visualizations of publication trends.  

---

## ⚙️ Requirements
- Python 3.8+  
- Dependencies:  
  ```bash
  pip install pandas matplotlib seaborn
