# novaretail-revenue-drivers-analysis
End-to-end behavioral data analysis of an e-commerce platform to identify key revenue drivers.   Using Python and correlation techniques, this project reveals that purchase frequency—not traffic or marketing spend—is the main driver of revenue, providing actionable insights for growth and conversion optimization.

📌 Overview

This project analyzes customer behavioral data from an e-commerce platform (NovaRetail+) to identify the key factors associated with revenue generation.
Using Python and multiple correlation techniques, the analysis combines statistical methods and visual exploration to uncover actionable business insights.

⚠️ This is a correlational (exploratory) analysis — correlation does not imply causation.

🎯 Business Objective

To answer the following question:
Which customer behavior factors are most strongly associated with annual revenue generation?

📊 Dataset
Source: Simulated business dataset (bootcamp environment)
Rows: 15,000
Columns: 12
Key Variables:
Variable	Description
ingreso_anual	Annual revenue generated per customer (target)
compras_mes	Number of monthly purchases
visitas_mes	Monthly visits to platform
gasto_publicidad_dirigida	Targeted advertising spend
satisfaccion	Customer satisfaction score (1–5)
miembro_premium	Premium subscription (0/1)
abandono	Churn indicator (0/1)
region	Geographic region
tipo_dispositivo	Device type

⚙️ Methodology
1. Data Exploration
Data validation (.info(), .describe())
Variable type verification
Distribution analysis
2. Exploratory Data Analysis (EDA)
Correlation heatmap
Scatterplots for key relationships
Detection of dispersion, patterns, and outliers
3. Statistical Analysis
Pearson correlation → linear relationships
Spearman correlation → monotonic relationships
Point-biserial correlation → binary vs numeric
Cramér’s V → categorical relationships

🧰 Tech Stack
Python 3.x
Libraries:
pandas
numpy
seaborn
matplotlib
scipy

📈 Key Visualizations
🔹 Revenue vs Purchase Frequency

Strong linear relationship — primary revenue driver

🔹 Revenue vs Platform Engagement

Moderate relationship with high variability

🔹 Revenue vs Marketing Spend

Weak and inconsistent relationship

🔹 Correlation Heatmap

Global overview of relationships between variables

💡 Key Insights
compras_mes is the strongest driver of ingreso_anual (r ≈ 0.97)
visitas_mes has moderate influence (r ≈ 0.34)
gasto_publicidad_dirigida shows weak correlation (r ≈ 0.20)
miembro_premium has limited impact on revenue
No meaningful association between region and tipo_dispositivo

💼 Business Recommendations
1. Focus on Increasing Purchase Frequency
Loyalty programs
Retargeting strategies
Incentives for repeat purchases
2. Improve Conversion (Not Just Traffic)
UX optimization
Personalization
Recommendation systems
3. Optimize Marketing Spend
Prioritize high-conversion segments
Reduce inefficient targeting

📉 Limitations
Correlation ≠ causation
Some variables are structurally related (e.g., purchases → revenue)
No temporal or experimental analysis
Limited segmentation analysis

🚀 Future Work
Segment analysis (by region, premium status, device)
A/B testing for causal inference
Predictive modeling (revenue forecasting)
Customer lifetime value (CLV) modeling
🧠 Key Takeaway

Revenue is primarily driven by customer behavior (purchases) rather than demographic or categorical factors.
