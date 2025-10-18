# 🎬 Netflix Analysis

## 📘 Project Overview
This project explores and analyzes the **Netflix Movies and TV Shows dataset** to uncover insights about content trends, genres, ratings, release years, and countries of origin.  
Using **Python** and powerful data visualization libraries, the notebook aims to answer interesting questions about Netflix’s catalog and its evolution over time.

---

## 🎯 Objectives
- Perform exploratory data analysis (EDA) on the Netflix dataset  
- Clean and preprocess the data for accurate insights  
- Visualize trends and patterns in:
  - Movie vs TV Show distribution  
  - Release year trends  
  - Ratings and content maturity  
  - Top genres and countries  
- Derive insights about Netflix’s content strategy and diversity  

---

## 📂 Dataset
**Dataset Name:** Netflix Movies and TV Shows  
**Source:** [Kaggle - Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)  

**Columns include:**
| Column | Description |
|---------|-------------|
| `show_id` | Unique ID for every title |
| `type` | Movie or TV Show |
| `title` | Title of the show |
| `director` | Director of the show |
| `cast` | Main actors involved |
| `country` | Country of production |
| `date_added` | Date when added to Netflix |
| `release_year` | Year of release |
| `rating` | Content rating (e.g., TV-MA, PG, R) |
| `duration` | Duration (in minutes or seasons) |
| `listed_in` | Genre(s) |
| `description` | Summary of the content |

---

## 🧹 Data Preprocessing
- Handled missing or null values  
- Cleaned and standardized categorical columns  
- Extracted and formatted `duration`, `country`, and `date_added`  
- Removed duplicates and irrelevant entries  

---

## 📊 Exploratory Data Analysis (EDA)
The notebook includes:
- Distribution of **Movies vs TV Shows**  
- Trend of content releases over the years  
- **Top 10 countries** contributing content  
- **Most common ratings** and maturity levels  
- **Frequent genres** and categories  
- Analysis of **popular directors and actors**

---

## 📈 Visualizations
Visualized using:
- **Matplotlib**
- **Seaborn**
- **Plotly (optional)**

Example plots:
- Bar charts showing content type distribution  
- Line charts for release year trends  
- Heatmaps for correlations  
- Word clouds for popular genres  

---

## 🧠 Insights
- Netflix’s library is dominated by **Movies** over **TV Shows**  
- Majority of content was released between **2015–2021**  
- **United States and India** are the top contributors  
- Common ratings include **TV-MA** and **TV-14**  
- Drama and Comedy are the most frequent genres  

---

## 🛠️ Tools & Technologies
- **Python 3.x**
- **Jupyter Notebook**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Plotly** (optional)

---
