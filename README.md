# ₿ Bitcoin Data Pipeline Project

## 🧑‍💻 Role
**Data Engineer — Bitcoin Data Pipeline Project**  

---

## 🧰 Tech Stack
- **Languages & Tools:** Python, AWS S3, Lambda, Glue, Athena  
- **Concepts:** ETL, Data Ingestion, Cloud Automation, Data Analytics

---

## 📘 Project Overview
This project builds a **cloud-based Bitcoin data pipeline** that ingests live market data, transforms it, and stores it for analytics.  

The pipeline automates data collection, processing, and storage using AWS services, enabling efficient querying and reporting of Bitcoin market trends.

---

## ⚙️ Pipeline Workflow

### 1️⃣ Setup
1. Sign up for AWS and set up billing alarms.  
2. Create an **Amazon S3 bucket** to store raw and processed data:
   - `raw_layer` folder with subfolders: `processed` and `unprocessed`  
   - `refined_layer` folder with subfolders: `market_data` and `meta_data`

---

### 2️⃣ Extract Lambda Function (`bitcoin_data_api_extract`)
1. Create an AWS Lambda function named `bitcoin_data_api_extract`.  
2. Configure environment variables (e.g., currency variable).  
3. Add your Python code from the Jupyter notebook.  
4. Install dependencies (`pycoingecko`, `pandas`) via a **Lambda Layer**:  
   - Create a layer zip with required packages  
   - Attach the layer to your Lambda function  
5. Add Python imports:
   ```python
   import os
   from pycoingecko import CoinGeckoAPI
   import boto3
   from datetime import datetime
