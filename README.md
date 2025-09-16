# Data Visualization Assignment: Global Suicide Rates Analysis

## 📊 Dataset Description

The dataset used in this project is the **Global Suicide Rates (1985–2016)** dataset, sourced from [Kaggle](https://www.kaggle.com/szamil/who-suicide-statistics).  
It contains records of suicide statistics for various countries over the years, including attributes such as:
- `country`
- `year`
- `sex`
- `age`
- `suicides_no`
- `population`
- `suicides/100k pop`
- `gdp_for_year ($)`

The goal of this project is to analyze global suicide patterns using **Seaborn** and **Matplotlib** visualizations and extract meaningful insights.

---

## 📈 Visualizations and Insights

---

### 1️ Top 20 Countries by Total Suicides (1985–2016)

![bar_plot_suicides_by_country](./screenshots/bar_plot_suicides_by_country.png)

> **Insight:**  
> The bar plot shows that the **Russian Federation**, **United States**, and **Japan** have the highest total suicides in the dataset. This suggests that these countries experience significant social or economic pressures affecting mental health, though population size is a major factor to consider.

---

### 2️ Distribution of Suicide Rates by Age Group

![violin_plot_age_suicide_rate](./screenshots/violin_plot_age_suicide_rate.png)

> **Insight:**  
> The violin plot reveals that suicide rates per 100k population are noticeably higher in the **older age groups (75+)**. The distribution is more spread out, indicating variability in the elderly population. Younger age groups (5-14, 15-24) tend to have lower rates but still include extreme outliers.

---

### 3️ Suicide Rate Density Over Years by Gender

![kde_plot_suicide_density_by_gender](./screenshots/kde_plot_suicide_density_by_gender.png)

> **Insight:**  
> The KDE plot demonstrates that male suicide rates consistently exhibit higher density compared to female rates throughout the years. This indicates that men are generally at a greater risk of suicide globally, and the trend has remained fairly stable over the time period analyzed.

---

## ✅ Dataset File

- The dataset file is included as:  
  `who_suicide_statistics.csv`

---

## 📂 Screenshots

- `bar_plot_suicides_by_country.png`
- `violin_plot_age_suicide_rate.png`
- `kde_plot_suicide_density_by_gender.png`

---

> This project was completed as part of a data visualization assignment using **Google Colab**, **Seaborn**, and **Matplotlib**.
