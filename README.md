<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=CB202D&height=220&section=header&text=ZOMATO%20DATA%20ANALYSIS&fontSize=38&fontColor=ffffff&fontAlignY=38&desc=Exploratory%20Data%20Analysis%20%7C%20Python%20%7C%20Business%20Insights&descAlignY=60&descSize=16" width="100%" alt="Zomato Project Banner"/>

# 🍽️ Zomato Restaurant Data Analysis

### Exploring Restaurant Trends, Customer Preferences & Business Insights

<img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas" alt="Pandas"/>
<img src="https://img.shields.io/badge/EDA-Data%20Analytics-CB202D?style=for-the-badge" alt="EDA"/>
<img src="https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge" alt="Completed"/>

</div>

---

# 📌 1. Project Overview

The **Zomato Restaurant Data Analysis** project focuses on exploring restaurant data to understand customer preferences, restaurant performance, pricing patterns, customer ratings, and service availability.

The objective is to transform raw restaurant data into meaningful insights using Python and its data analysis libraries.

Through data cleaning, exploratory data analysis (EDA), statistical exploration, and visualization, this project identifies important patterns and business trends that can help understand the restaurant industry.

### 📊 Project at a Glance

| Project Details | Information |
|---|---|
| Project Name | Zomato Restaurant Data Analysis |
| Domain | Food & Restaurant Analytics |
| Project Type | Exploratory Data Analysis |
| Dataset Size | 148 Restaurant Records |
| Programming Language | Python |
| Development Environment | Google Colab |
| Visualization | Matplotlib & Seaborn |
| Project Status | Completed |

---

# 🎯 2. Project Objectives

The main objectives of this project are:

- Understand restaurant distribution and categories.
- Analyze customer ratings and voting patterns.
- Explore online ordering and table booking services.
- Identify restaurant pricing trends.
- Compare restaurant ratings across different categories.
- Examine relationships between numerical variables.
- Discover affordable and highly rated restaurants.
- Generate actionable business insights from the dataset.

---

# 🛠️ 3. Technologies & Tools

<div align="center">

<img src="https://skillicons.dev/icons?i=python,jupyter&theme=light" height="65" alt="Python and Jupyter"/>

<img src="https://cdn.simpleicons.org/pandas/150458" height="55" alt="Pandas"/>
&nbsp;&nbsp;
<img src="https://cdn.simpleicons.org/numpy/013243" height="55" alt="NumPy"/>
&nbsp;&nbsp;
<img src="https://cdn.simpleicons.org/googlecolab/F9AB00" height="55" alt="Google Colab"/>

</div>

| Technology | Purpose |
|---|---|
| Python | Programming and data analysis |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Google Colab | Notebook development |

---

# 📂 4. Dataset Description

The dataset contains **148 restaurant records** and provides information about restaurant names, customer ratings, votes, pricing, and available services.

### Dataset Features

| Column Name | Description | Data Type |
|---|---|---|
| Restaurant Name | Name of the restaurant | Categorical |
| Online_Order | Online ordering availability | Categorical |
| Book_Table | Table booking availability | Categorical |
| Rate | Customer rating | Numerical |
| Votes | Number of customer votes | Numerical |
| Approx_Cost (For Two People) | Estimated dining cost for two | Numerical |
| Listed_In (Type) | Restaurant category | Categorical |

---

# 🔍 5. Project Workflow

The project follows a structured Exploratory Data Analysis workflow.

### 🧹 Step 1: Data Understanding

- Import dataset using Pandas.
- Examine dataset shape and structure.
- Understand column names and data types.
- Generate descriptive statistics.
- Identify numerical and categorical features.

### 🧽 Step 2: Data Cleaning & Preprocessing

- Identify missing values.
- Detect duplicate records.
- Clean and transform rating values.
- Convert columns into appropriate data types.
- Check data consistency.
- Prepare data for further analysis.

### 📊 Step 3: Exploratory Data Analysis

**Univariate Analysis**
- Restaurant rating distribution.
- Customer votes distribution.
- Restaurant category distribution.
- Approximate cost distribution.

**Bivariate Analysis**
- Ratings vs Votes.
- Online Ordering vs Ratings.
- Restaurant Type vs Ratings.
- Restaurant Type vs Approximate Cost.
- Table Booking vs Ratings.

**Multivariate Analysis**
- Correlation between numerical features.
- Comparison of multiple restaurant attributes.
- Analysis of customer preferences and service availability.

### 🎨 Step 4: Data Visualization

Used Matplotlib and Seaborn to create charts and visual representations for identifying patterns and trends.

### 💡 Step 5: Business Insights

Summarized the findings into meaningful observations to understand restaurant performance, customer preferences, and pricing trends.

---


# 📈 6. Key Business Insights

Based on the analysis of 148 restaurant records, the following insights were identified.

| No. | Business Area | Key Finding |
|:---:|---|---|
| 01 | 📱 Online Ordering | 60.8% of restaurants do not offer online ordering. |
| 02 | 🪑 Table Booking | Only 5.4% provide table booking facilities. |
| 03 | 🏆 Customer Votes | Empire Restaurant leads with 4,884 votes. |
| 04 | ⭐ Ratings | 75.7% of restaurants have ratings between 3 and 4. |
| 05 | 🍽️ Restaurant Types | Dining dominates with 110 records. |
| 06 | 💰 Pricing | Moderate-priced restaurants represent 41.2%. |
| 07 | 🔥 Online vs Ratings | Online-order restaurants average 3.86 compared to 3.49. |
| 08 | 🥇 Average Cost | Buffet restaurants have the highest average cost at ₹671. |
| 09 | 💎 Budget Restaurants | 18 restaurants have ratings ≥4 and cost ≤₹500. |
| 10 | 🚀 Restaurant Performance | Onesta has a 4.6 rating and 2,556 votes. |

---

# 🧠 7. Business Insights & Interpretation

### 📱 1. Online Ordering Trends

Approximately 60.8% of restaurants do not provide online ordering services.

**Business Interpretation:** There may be an opportunity for restaurants to expand their online ordering presence and reach more customers.

### 🪑 2. Table Booking Availability

Only 5.4% of restaurants offer table booking facilities.

**Business Interpretation:** Reservation services are relatively uncommon in this dataset, suggesting an opportunity for restaurants to introduce or improve reservation facilities.

### 🏆 3. Customer Engagement

Empire Restaurant has the highest number of votes, with 4,884, followed by Meghana Foods with 4,401.

**Business Interpretation:** These restaurants demonstrate strong customer engagement based on the number of recorded votes.

### ⭐ 4. Customer Ratings

Around 75.7% of restaurants have ratings between 3 and 4.

**Business Interpretation:** Most restaurants receive moderate to good customer ratings, indicating scope for improving customer experience.

### 🍽️ 5. Restaurant Category Distribution

Dining is the largest category, with 110 out of 148 restaurant records.

**Business Interpretation:** Dining establishments dominate the dataset compared to other restaurant categories.

### 💰 6. Pricing Patterns

Moderately priced restaurants account for 41.2% of the dataset.

**Business Interpretation:** The moderate pricing segment represents the largest group, suggesting that mid-range dining is common in this dataset.

### 🔥 7. Online Ordering and Ratings

Restaurants offering online ordering have an average rating of 3.86, compared to 3.49 for restaurants without online ordering.

**Business Interpretation:** Online ordering restaurants show higher average ratings. However, this relationship does not establish that online ordering causes higher customer ratings.

### 🥇 8. Restaurant Category vs Cost

Buffet restaurants have the highest average cost, approximately ₹671 for two people.

**Business Interpretation:** Buffet restaurants are relatively more expensive compared to other listed categories.

### 💎 9. Budget-Friendly Restaurants

18 restaurants have ratings of 4 or above and an approximate cost of ₹500 or less for two people.

**Business Interpretation:** Customers can identify affordable restaurants that also receive strong ratings.

### 🚀 10. Onesta Performance

Onesta has a rating of 4.6, 2,556 votes, and an approximate cost of ₹600 for two people.

**Business Interpretation:** Onesta combines a high customer rating with substantial customer engagement.

---

# 📌 8. Overall Conclusion

The Zomato EDA project provides an overview of restaurant distribution, customer ratings, pricing patterns, and service availability.

The analysis highlights several important observations:

- Offline ordering is more common than online ordering.
- Dining is the dominant restaurant category.
- Moderate-priced restaurants form the largest pricing segment.
- Restaurants offering online ordering have higher average ratings in this dataset.
- Buffet restaurants have the highest average cost.
- Several affordable restaurants also maintain ratings of 4 or above.

Overall, this project demonstrates how Exploratory Data Analysis can transform raw data into meaningful business insights and support data-driven decision-making.

---

# 🚀 9. Future Scope

This project can be extended further by:

- Building an interactive Power BI dashboard.
- Performing deeper statistical analysis.
- Applying machine learning to predict restaurant ratings.
- Developing restaurant recommendation systems.
- Analyzing customer preferences across different locations.
- Working with a larger and more detailed restaurant dataset.

---

# 📁 10. Repository Structure

```text
Zomato-EDA/
│
├── images/
│   ├── rating_distribution.png
│   ├── restaurant_types.png
│   ├── pricing_analysis.png
│   └── online_order_analysis.png
│
├── Zomato_EDA.ipynb
├── zomato.csv
└── README.md
```

---

# ▶️ 11. How to Run This Project

**Step 1:** Clone the repository.

```bash
git clone https://github.com/Yash-Talreja/Zomato-EDA.git
```

**Step 2:** Navigate to the project directory.

```bash
cd Zomato-EDA
```

**Step 3:** Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**Step 4:** Open the Jupyter Notebook.

```bash
jupyter notebook
```

Alternatively, upload the notebook to Google Colab and execute the cells.

---

# 👨‍💻 12. About Me

<div align="center">

<img src="https://img.shields.io/badge/YASH-TALREJA-CB202D?style=for-the-badge&labelColor=222222" alt="Yash Talreja"/>

### Aspiring Data Analyst

**Python | SQL | Excel | Power BI | Data Science**

I am passionate about data analytics, data visualization, and transforming raw datasets into meaningful business insights.

<a href="https://github.com/Yash-Talreja">
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</a>

<a href="https://www.linkedin.com/">
<img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>

</div>

---

<div align="center">

### ⭐ If you found this project interesting, please consider giving it a star!

<img src="https://capsule-render.vercel.app/api?type=waving&color=CB202D&height=110&section=footer" width="100%" alt="Footer Banner"/>

**Made with ❤️ by Yash Talreja**

</div>
