<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B3D2E,100:006747&height=200&section=header&text=Mahammad%20Hajiyev&fontSize=60&fontColor=ffffff&fontAlignY=38&desc=Data%20Analytics%20Engineer&descSize=18&descAlignY=60" width="100%" alt="Mahammad Hajiyev, Data Analytics Engineer" />

<p>
  <a href="https://www.linkedin.com/in/mahammad-hajiyev-75347513b/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:mhajiyev99@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

</div>

## 👨‍💻 About me

I'm a Data Analyst who works directly with campus departments to understand their data needs and deliver reports and dashboards that support decisions across Northwest Missouri State University. Outside of work, I build data pipelines end to end, from ingestion and orchestration to modeling and reporting.

- 📊 **Data Analyst @ Northwest Missouri State University**, Office of Institutional Research and Effectiveness
- 🎓 **M.S. Data Analytics** (in progress), Northwest Missouri State University
- 🎓 **B.S. Management Information Systems**, Northwest Missouri State University

---

## 🚀 Featured Projects

### [ERP Data Lakehouse Pipeline](https://github.com/MahammadHajiyev2024/erp-analytics-pipeline)

An end-to-end ELT pipeline for a fictional UK retailer. Python extractors pull data incrementally from an ERPNext REST API into a Databricks lakehouse. dbt builds bronze, silver, and gold layers with a star schema, Airflow runs the pipeline daily, and Power BI reports on the result. GitHub Actions runs linting, 170+ tests, and a full dbt build on every pull request.

![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logoColor=black)

### [Real-Time Cart Abandonment Pipeline](https://github.com/MahammadHajiyev2024/kafka-spark-cart-abandonment)

A streaming pipeline that detects abandoned shopping carts in simulated e-commerce traffic. Kafka carries the click events, and Spark Structured Streaming groups them into sessions, flags abandoned carts, and sends an alert for each one. Results land in bronze, silver, and gold Delta Lake tables, a Streamlit dashboard shows conversion and abandonment, and Prometheus and Grafana monitor the jobs. Stopping jobs in the middle of a batch lost or duplicated no events.

![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-00ADD4?style=flat&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

### [Macroeconomic Analytics Pipeline](https://github.com/MahammadHajiyev2024/fred-duckdb-pipeline)

A small Python pipeline that tracks the 10-year US Treasury yield and WTI crude oil prices. It downloads both daily series from FRED, lines them up by date, fills holiday gaps with pandas, and loads them into a DuckDB table. Running it again updates existing dates instead of duplicating them. A Jupyter notebook charts both series and how closely they move together over time.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat&logo=duckdb&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

---

## 🛠️ Tech Stack

| Area | Tools |
| :--- | :--- |
| **💻 Programming and Querying** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-336791?style=flat&logoColor=white) |
| **📈 BI and Reporting** | ![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logoColor=black) ![Workday Reporting](https://img.shields.io/badge/Workday%20Reporting-0875E1?style=flat&logoColor=white) ![WebFOCUS](https://img.shields.io/badge/WebFOCUS-1F4E79?style=flat&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white) |
| **⚙️ Data Engineering and Streaming** | ![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat&logo=apachespark&logoColor=white) ![Delta Lake](https://img.shields.io/badge/Delta%20Lake-00ADD4?style=flat&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat&logo=duckdb&logoColor=black) ![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white) ![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat&logo=apachekafka&logoColor=white) ![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white) |
| **☁️ Cloud and Platforms** | ![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white) ![Microsoft Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=flat&logoColor=white) |
| **🏢 Enterprise Systems** | ![Workday](https://img.shields.io/badge/Workday-F38B00?style=flat&logoColor=white) ![Ellucian Banner](https://img.shields.io/badge/Ellucian%20Banner-5B2C83?style=flat&logoColor=white) |

---

## 🏆 Certifications

<a href="https://learn.microsoft.com/api/credentials/share/en-us/MahammadHajiyev-8128/A379D7AB08D781A1?sharingId=5D2D25B17CDFBEA0"><img src="https://img.shields.io/badge/Microsoft%20Certified-Power%20BI%20Data%20Analyst%20Associate-F2C811?style=for-the-badge&labelColor=0078D4" alt="Power BI Data Analyst Associate" /></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:006747,100:0B3D2E&height=100&section=footer" width="100%" alt="" />
