# System Architecture: Graduate Admission Predictor

This diagram illustrates the end-to-end flow of data and the technological layers involved in your project. It is designed to demonstrate competence in both **Data Science** and **Big Data Analytics**.

```mermaid
graph TD
    subgraph "Data Layer (Ingestion & Storage)"
        DS[Raw Dataset: Admission_Predict.csv] --> HDFS[Hadoop Distributed File System - HDFS]
        HDFS --> ST[Static Feature Storage]
    end

    subgraph "Processing & Analytics Layer (Big Data)"
        HDFS --> SPARK[Apache Spark / Python Engine]
        SPARK --> EDA[Exploratory Data Analysis]
        SPARK --> PRE[Data Preprocessing & Normalization]
    end

    subgraph "Machine Learning Engine"
        PRE --> TRAIN[Model Training: Linear & Random Forest]
        TRAIN --> OPT[Optimization: GridSearchCV]
        OPT --> MODEL[Trained Model / Coefficients]
    end

    subgraph "Presentation Layer (User Interface)"
        MODEL --> DASH[Interactive Web Dashboard]
        UI[User Input: GRE, TOEFL, GPA] --> DASH
        DASH --> RESULT[Admission Probability Result]
    end

    style DASH fill:#4f46e5,stroke:#fff,stroke-width:2px,color:#fff
    style MODEL fill:#8b5cf6,stroke:#fff,stroke-width:2px,color:#fff
    style SPARK fill:#f59e0b,stroke:#fff,stroke-width:2px,color:#fff
    style HDFS fill:#10b981,stroke:#fff,stroke-width:2px,color:#fff
```

### Architectural Breakdown

1.  **Data Layer (HDFS)**: In a Big Data environment, datasets are stored in the Hadoop Distributed File System. This ensures that even if your data grows to millions of records, it remains highly available and fault-tolerant.
2.  **Processing Layer (Spark)**: While we used Python for the mini-project, the architecture is designed to scale using **Apache Spark**. Spark allows for parallel processing of data across a cluster, which is essential for Big Data analytics.
3.  **ML Engine**: This is the "brain" of the system where the mathematical patterns are identified. We used an optimized **Random Forest** approach to ensure high accuracy.
4.  **Presentation Layer**: The final output is decoupled from the heavy processing. The **Web Dashboard** uses the lightweight model coefficients to provide instant feedback to the user without needing a cluster connection for every request.

---
*This architecture follows the **Lambda Architecture** principles (simplified) often taught in Big Data courses.*
