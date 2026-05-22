# COVID-19 Data Engineering Pipeline on Azure

## Project Overview
This project demonstrates an end-to-end cloud data engineering pipeline built on Microsoft Azure to ingest, transform, and serve COVID-19 public datasets for analytics, reporting, and downstream machine learning use cases.

The solution integrates multiple Azure services to simulate a real-world data engineering workflow involving ingestion, transformation, storage, and data serving.

---

## Architecture

Data Flow:

HTTP Data Sources / Azure Blob Storage
        ↓
Azure Data Factory (Ingestion)
        ↓
Azure Data Lake Storage Gen2 (Raw Layer)
        ↓
ADF Data Flows + Azure Databricks (Transformation)
        ↓
Azure Data Lake Storage Gen2 (Curated Layer)
        ↓
Azure SQL Database
        ↓
Power BI Reporting / Analytics

---

## Technologies Used

- Azure Data Factory (ADF)
- Azure Databricks
- Azure Data Lake Storage Gen2
- Azure Blob Storage
- Azure SQL Database
- Power BI
- PySpark
- ADF Data Flows
- SQL

---

## Data Sources

The project ingests COVID-19 datasets from:

- Public web sources using ADF HTTP connectors
- Azure Blob Storage files

Example datasets include:

- COVID case data
- Population data
- Hospital / healthcare datasets
- Reference lookup datasets

---

## Key Features

### Data Ingestion
- Ingested structured datasets from external HTTP endpoints and Azure Blob Storage
- Centralized raw data storage in Azure Data Lake Storage Gen2

### Data Transformation
- Applied transformations using:
  - Azure Data Factory Data Flows
  - Azure Databricks (PySpark)

Transformation activities included:
- Data cleansing
- Schema standardization
- Column transformations
- Data enrichment
- Joins across multiple datasets

### Data Serving
- Stored transformed datasets in ADLS Gen2 for advanced analytics and ML use cases
- Published curated subsets to Azure SQL Database for reporting

### Reporting
- Enabled Power BI reporting using curated Azure SQL datasets