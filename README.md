# 📊 Analysis of Unemployment Rate in India

An exploratory data analysis (EDA) project that uses Python to understand how unemployment in India changes across time, states, and rural/urban areas. It was developed as part of the **APSSDC** program (May–Jun 2025).

## 🎯 Objectives
- Track unemployment trends over time (monthly/yearly)
- Identify states and regions with consistently high unemployment
- Study the impact of major events such as the COVID-19 lockdown
- Compare rural and urban unemployment and labour participation
- Turn raw data into clear visuals that can support policy and planning

## 🗂️ Dataset
`Unemployment_in_India.csv` contains:

| Column | Description |
|---|---|
| Region | State / Union Territory |
| Date | Month of observation |
| Frequency | Reporting frequency (monthly) |
| Estimated Unemployment Rate (%) | Share of the labour force that is unemployed |
| Estimated Employed | Estimated number of employed people |
| Estimated Labour Participation Rate (%) | Share of the working-age population in the labour force |
| Area | Rural / Urban |

## 🔄 Workflow
1. **Data acquisition**: load the CSV into a Pandas DataFrame
2. **Cleaning**: remove duplicates, handle missing values, convert dates to datetime
3. **Filtering and grouping**: state-wise averages, monthly averages, high-unemployment subsets (e.g. >15%), regional filters
4. **Visualization**: line plots, bar charts, box plots by region, correlation heatmap, scatter plot (employed vs. unemployment rate)
5. **Insights**: highlight high-risk regions, seasonal patterns, and the pandemic spike

## 🛠️ Tech Stack
Python 3 · Pandas · NumPy · Matplotlib · Seaborn · Plotly (optional) · Jupyter Notebook / Google Colab

## 📁 Repository Contents
- `UnemploymentRate.ipynb` and `unemployment-analysis-with-python.ipynb`: analysis notebooks
- `Unemployment_in_India.csv`: dataset
- `Analysis_of_Unemployment_rate_in_India.pdf` / `.docx`: full project report
- `Analysis_of_Unemploymet_Rate.pptx`: project presentation
- `ABSTRACT.pdf`: project abstract

## 🚀 How to Run
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook
```
Open either notebook and run all cells.

## 💡 Use Cases
- Identifying high-risk states for targeted policy interventions
- Monitoring unemployment trends for economic planning
- Guiding skill-development and vocational training programs
- Supporting evidence-based decision making

## 👥 Team
Mummadi Yuvaraj · Javvaji Navya · Erukala Mythri · Maduturi Gana Priya · Sarvasiddhi Mounika

**Guides:** K. Meenakshi, M. Ruthumma

## 📚 References
- Kaggle: Unemployment Analysis with Python
- Analytics Vidhya: Data Analysis Project for Beginners using Python
