# 🚀 Airflow S3 → PostgreSQL ETL Pipeline

![Python](https://img.shields.io/badge/Python-3.8-blue?logo=python)
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-Orchestration-red?logo=apache-airflow)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue?logo=postgresql)
![Docker](https://img.shields.io/badge/Docker-Containerized-blue?logo=docker)
![AWS](https://img.shields.io/badge/AWS-S3-orange?logo=amazonaws)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

---

# 📌 Project Overview

This project demonstrates an **end-to-end Data Engineering ETL pipeline** that extracts raw grocery dataset data from **AWS S3**, transforms the data using **Python (Pandas)**, and loads the cleaned dataset into **PostgreSQL**.

The entire pipeline is orchestrated using **Apache Airflow** and deployed using **Docker containers**.

---

# 🏗️ Architecture Diagram

```mermaid
flowchart LR

    S3[AWS S3 Bucket\nBlinkIT Dataset]

    Airflow[Apache Airflow\nDAG Orchestrator]

    ETL[Python ETL Script\nPandas Transformation]

    DB[(PostgreSQL Database)]

    Client[pgAdmin / VS Code\nSQL Query Interface]

    S3 -->|Extract| Airflow
    Airflow -->|Run Task| ETL
    ETL -->|Load Clean Data| DB
    DB -->|Query| Client
```

---

# 🛠️ Tech Stack

| Technology | Purpose |
|-----------|--------|
| 🐍 Python | Data processing |
| 🌬 Apache Airflow | Workflow orchestration |
| ☁ AWS S3 | Raw data storage |
| 🐘 PostgreSQL | Data warehouse |
| 🐳 Docker | Containerization |
| 📊 Pandas | Data transformation |
| 🧠 pgAdmin / VS Code | Database querying |

---

# 📂 Project Structure

```
airflow-s3-postgres-etl-pipeline
│
├── dags
│   └── etl_pipeline.py
│
├── scripts
│   └── etl_script.py
│
├── docker-compose.yml
│
├── Dockerfile
│
├── requirements.txt
│
└── README.md
```

---

# ⚙️ ETL Pipeline Workflow

## 1️⃣ Extract

The pipeline extracts the dataset from **AWS S3** using Airflow's `S3Hook`.

Example:

```python
s3 = S3Hook(aws_conn_id="aws_default")

file_obj = s3.get_key(
    key="BlinkIT-Grocery-Data.csv",
    bucket_name="akash1237"
)

df = pd.read_csv(file_obj.get()["Body"])
```

---

## 2️⃣ Transform

Data cleaning operations are performed using **Pandas**.

Operations include:

- Removing duplicate rows
- Handling missing values
- Standardizing column names

Example:

```python
df = df.drop_duplicates()
df = df.fillna("Unknown")
df.columns = [c.lower().replace(" ", "_") for c in df.columns]
```

---

## 3️⃣ Load

The cleaned dataset is loaded into **PostgreSQL**.

Example:

```python
conn = psycopg2.connect(
    host="postgres",
    database="airflow",
    user="airflow",
    password="airflow"
)
```

The pipeline dynamically creates the table and inserts the transformed data.

---

# 🐳 Running the Project

## 1️⃣ Start Docker Containers

Run the following command inside the project directory:

```
docker compose up -d
```

This will start:

- Apache Airflow
- PostgreSQL database

---

## 2️⃣ Open Airflow Web UI

Open your browser:

```
http://localhost:8080
```

Login credentials:

```
username: admin
password: admin
```

---

## 3️⃣ Trigger the DAG

Navigate to:

```
DAGs → s3_to_postgres_pipeline
```

Click:

```
Trigger DAG
```

---

# 🗄️ Verify Data in PostgreSQL

Connect using **pgAdmin or VS Code**.

Connection details:

```
Host: 127.0.0.1
Port: 5433
Database: airflow
User: airflow
Password: airflow
```

Run query:

```sql
SELECT * FROM blinkit_data LIMIT 10;
```

---

# 📊 Example Output

```
item_identifier | item_weight | item_fat_content | item_visibility
-------------------------------------------------------------------
FDA15           | 9.3         | Low Fat          | 0.016
DRC01           | 5.92        | Regular          | 0.019
```

---

# 🎯 Key Learnings

✔ Building ETL pipelines using **Apache Airflow**  
✔ Integrating **AWS S3 with Airflow DAGs**  
✔ Containerizing data pipelines using **Docker**  
✔ Loading transformed data into **PostgreSQL**  
✔ Querying data using **pgAdmin / VS Code**

---

# 🔮 Future Improvements

- Add **data validation checks**
- Implement **incremental data loading**
- Add **data quality monitoring**
- Build **analytics dashboards with Power BI**

---

# 👨‍💻 Author

**Akash Soni**

📍 Bhopal, India  
💡 Aspiring Data Engineer  

---

⭐ If you like this project, please **star the repository**!
