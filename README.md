# Project Description: US Graduate Admission Predictor

This repository contains a comprehensive data science project designed to predict a student's probability of admission into US Graduate Schools. This project was developed as part of the **Data Science and Big Data Analytics (DSBDA)** curriculum.

## 📝 Overview
The **Graduate Admission Predictor** is an end-to-end Machine Learning application that analyzes academic parameters (GRE, TOEFL, CGPA) and extra-curricular factors (Research, SOP/LOR) to provide a data-driven acceptance probability. The project bridges the gap between raw statistical analysis and real-world utility through an interactive web-based dashboard.

## 🚀 Key Features
- **Optimized ML Engine**: Utilizes a Tuned Random Forest Regressor and Linear Regression model for high-precision predictions.
- **Automated Hyperparameter Tuning**: Implements `GridSearchCV` to ensure the best possible model performance.
- **Interactive Dashboard**: A modern, responsive "Glassmorphic" UI built with HTML/CSS/JS for real-time predictions.
- **Scalability Roadmap**: Designed with Big Data principles in mind, including a framework for scaling to Apache Spark.
- **Data Visualization**: Detailed Exploratory Data Analysis (EDA) including correlation matrices and feature importance rankings.

## 🛠️ Technology Stack
- **Languages**: Python, HTML5, CSS3, JavaScript.
- **Data Science Libraries**: Pandas, NumPy, Scikit-Learn.
- **Visualization**: Matplotlib, Seaborn, Chart.js.
- **Big Data Context**: Conceptual integration with Hadoop HDFS and Apache Spark.

## 📂 Project Structure
- `Graduate_Admission_Analysis.ipynb`: The core analytical engine and model training.
- `Admission_Dashboard.html`: The user-facing predictive tool.
- `Admission_Predict.csv`: The primary dataset (500 records).
- `System_Architecture.md`: Detailed system flow and Big Data integration map.
- `assets/`: Contains project visualizations and screenshots.

## 🌐 Deployment Instructions
To deploy the interactive dashboard:
1.  **Local Deployment**: Simply open `Admission_Dashboard.html` in any web browser.
2.  **Web Deployment (GitHub Pages / Netlify)**:
    - Upload the project files to a GitHub repository.
    - Connect the repository to **Netlify** or enable **GitHub Pages** in settings.
    - Set `Admission_Dashboard.html` as the entry point (or rename it to `index.html`).
3.  **Hadoop Deployment**:
    - Upload the dataset to HDFS: `hadoop fs -put Admission_Predict.csv /user/ds_analytics/`

---
*Developed by Pratik Shinde*  
*Subject: Data Science and Big Data Analytics (6th Sem)*
