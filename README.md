# Sales-Analysis-By-Azure

## 📚 Overview

This project tells the story of building a complete data analytics solution on Microsoft Azure from scratch
It begins with raw data sitting in a SQL Server and a REST API and ends with interactive Power BI dashboards that bring business insights to life

The goal is to design a pipeline that is scalable secure and automated following the Medallion Architecture model
Data flows through every Azure layer until it becomes clean reliable and ready for decision making

---

## 🚀 Journey & Key Features

Every great system starts with a vision and this one was to turn data chaos into data clarity
Here is what this pipeline delivers

🔗 Connects multiple data sources like SQL Server and REST APIs

⚙️ Automates ETL workflows with Azure Data Factory

🧮 Processes data efficiently using Azure Databricks and PySpark

🏗️ Follows the Medallion Architecture Bronze Silver Gold

📊 Visualizes insights through beautiful Power BI dashboards

💾 Stores everything safely in Azure Data Lake Gen2


---

## 🏗️ Architecture Story

We started by setting up the Azure environment
The architecture is clean modular and built for growth
Data travels from ingestion to transformation and finally to analytics

<img width="2558" height="960" alt="Image" src="https://github.com/user-attachments/assets/834a27b7-6b7f-46a5-86c6-28e4a8dbd036" />

---

## 🛠️ Technologies & Tools

| Category        | Technology           | Purpose                     |
| --------------- | -------------------- | --------------------------- |
| Cloud Platform  | Microsoft Azure      | Infrastructure and Services |
| Database        | Azure SQL Server     | Transactional Data Source   |
| API Integration | REST API             | External Real-time Data     |
| Orchestration   | Azure Data Factory   | ETL Workflow Automation     |
| Storage         | Azure Data Lake Gen2 | Scalable Data Storage       |
| Processing      | Azure Databricks     | Big Data Computation        |
| Languages       | PySpark Python SQL   | Data Transformation         |
| Visualization   | Power BI             | Business Intelligence       |
| Data Format     | Delta Lake Parquet   | Optimized Data Storage      |

---

## 🔁 Pipeline Flow

The pipeline flows like a story
It starts with raw data and ends with insights

1️⃣ Create a **Blob Storage** and a **container** called `sqldata`


<img width="703" height="250" alt="Image" src="https://github.com/user-attachments/assets/73f6e3ea-bddd-452d-b980-fc0fb297eecb" />

<img width="689" height="591" alt="Image" src="https://github.com/user-attachments/assets/4756414f-e984-46b2-98ec-406d65c0b6a0" />

2️⃣ Set up an **Azure SQL Server** and load source data

<img width="1329" height="864" alt="Image" src="https://github.com/user-attachments/assets/b78faf7a-d5d6-487e-809a-d1675ad78081" />

<img width="1328" height="700" alt="Image" src="https://github.com/user-attachments/assets/01c4a9c5-70f7-49f9-a2bc-0149149993cf" />

<img width="1174" height="917" alt="Image" src="https://github.com/user-attachments/assets/780273a6-309f-493a-931c-a65c8a814707" />

<img width="1065" height="916" alt="Image" src="https://github.com/user-attachments/assets/4b6a284a-bd95-4140-a7d1-8e814ce7cc2d" />

<img width="1059" height="913" alt="Image" src="https://github.com/user-attachments/assets/3b759033-e43f-49c7-8269-3b56a06d82fe" />

<img width="1426" height="877" alt="Image" src="https://github.com/user-attachments/assets/44bab4fc-223f-431f-b8b2-b06f66764e01" />

<img width="1327" height="675" alt="Image" src="https://github.com/user-attachments/assets/1f170263-6379-4e53-ab3e-eea0a60e0e98" />



<img width="1728" height="814" alt="Image" src="https://github.com/user-attachments/assets/2b8f25e0-b94f-469a-9348-78269521b2c9" />

<img width="1431" height="675" alt="Image" src="https://github.com/user-attachments/assets/9f7b4502-ce53-4bcf-97f3-b02402a7185a" />

<img width="1118" height="722" alt="Image" src="https://github.com/user-attachments/assets/1718b8fc-c14d-4567-90d5-4956acff7a9d" />

<img width="1401" height="758" alt="Image" src="https://github.com/user-attachments/assets/c88d3e12-2764-45be-8352-d49dc03df805" />

<img width="1389" height="644" alt="Image" src="https://github.com/user-attachments/assets/8f2fddb0-ba50-4202-b48c-8cf48ccc88b3" />

3️⃣ Build a **Data Factory pipeline** to extract data from SQL Server and APIs


<img width="614" height="761" alt="Image" src="https://github.com/user-attachments/assets/f197e509-15dc-467b-8702-d14f1c757202" />

<img width="1291" height="851" alt="Image" src="https://github.com/user-attachments/assets/ad9f43a0-c9db-4a79-8eaf-36b4912ef953" />


<img width="831" height="433" alt="Image" src="https://github.com/user-attachments/assets/6be41580-bf6a-4906-a7c1-94554926df6c" />

<img width="1013" height="658" alt="Image" src="https://github.com/user-attachments/assets/554c8169-5636-4369-8ec2-56f5bf5aca6b" />


4️⃣ Store extracted data in **Azure Data Lake Storage Gen2**


5️⃣ Process and clean data in **Azure Databricks** using PySpark notebooks

<img width="1898" height="598" alt="Image" src="https://github.com/user-attachments/assets/f1bf9732-c578-4320-a35d-eddbdf292105" />


Create compute **Name Ali** Make Running
--

<img width="1903" height="514" alt="Image" src="https://github.com/user-attachments/assets/e4b61351-34ac-4086-8ea3-4ac05b923bfb" />

Create **Workspace and Data Schema** To save  Gold layers
--

<img width="421" height="255" alt="Image" src="https://github.com/user-attachments/assets/b64586d5-b63b-4a6e-96a0-f3052c3992ef" />

<img width="1201" height="907" alt="Image" src="https://github.com/user-attachments/assets/de7514eb-55da-44e4-9d58-4b56c9625c0b" />



6️⃣ Structure data into **Bronze Silver and Gold layers** following the Medallion Architecture

<img width="288" height="641" alt="Image" src="https://github.com/user-attachments/assets/577654d8-2217-43b0-8206-8f0a987e8b55" />

7️⃣ Connect **Power BI** to the Gold layer for visualization and real-time analytics

<img width="1053" height="268" alt="Image" src="https://github.com/user-attachments/assets/03088c8d-941e-44f5-a90e-c505c58a99e5" />

Click on Get Data
--
<img width="400" height="200" alt="Image" src="https://github.com/user-attachments/assets/604eb98e-88b6-4efc-9e6c-792b42d4883c" />






And Click on Azure Databricks and Connetion by Settings and Developer and Access tokens , then create new token 
--

<img width="683" height="658" alt="Image" src="https://github.com/user-attachments/assets/ba395f48-6fc9-4ba3-b7b5-1a539b8f7f57" />

<img width="1034" height="610" alt="Image" src="https://github.com/user-attachments/assets/59065984-f2d2-4909-82fb-71803487cd19" />



<img width="826" height="227" alt="Image" src="https://github.com/user-attachments/assets/9cb5ee86-6ab3-4362-8215-44aed80eaa45" />



---

## 🧩 Prerequisites

Before starting make sure you have

☁️ An Azure subscription with the required permissions

🗄️ An Azure SQL Server instance

💾 An Azure Data Lake Gen2 account

🔷 An Azure Databricks workspace

📈 Power BI Desktop and Service accounts

💡 Basic knowledge of Python PySpark and SQL

---

## ⚙️ Setup & Deployment

Now let’s bring the project to life

1️⃣ Create the storage and SQL Server

2️⃣ Connect Data Factory to orchestrate ETL jobs

3️⃣ Configure Databricks notebooks for transformations

4️⃣ Create Data Lake folders for Bronze Silver Gold layers

5️⃣ Publish the pipeline and monitor it in real time

6️⃣ Connect Power BI and design your dashboard




---

## 📊 Key Metrics & KPIs

The Power BI dashboard tells the final part of the story
It shows what the data wants to say

💰 **Sales Performance** – Revenue trends and top products

📦 **Product Analytics** – Stock and category movements

👥 **Customer Behavior** – Segmentation and patterns

⚙️ **Operational Efficiency** – Data freshness and pipeline success rate

<img width="1163" height="656" alt="Image" src="https://github.com/user-attachments/assets/441904a9-70b3-4278-8208-2dbc24409674" />

<img width="1163" height="660" alt="Image" src="https://github.com/user-attachments/assets/1734383d-a5b0-46e1-8022-d8b6b93975ac" />

<img width="1159" height="652" alt="Image" src="https://github.com/user-attachments/assets/2e3a4dbd-462a-489b-90f2-22a77b21c8fc" />

<img width="1166" height="653" alt="Image" src="https://github.com/user-attachments/assets/2bfa29d1-f002-4f54-a5f3-00ef281a9c46" />

<img width="1160" height="661" alt="Image" src="https://github.com/user-attachments/assets/2276cb53-c3f9-454c-9934-b22ca12110d8" />



---

## 🙏 Acknowledgments

Special thanks to Eng. Mohammed Hamed my who supported and inspired this project
Your guidance turned this idea into reality

---

## 📄 License

This project is licensed under the **MIT License**

---
