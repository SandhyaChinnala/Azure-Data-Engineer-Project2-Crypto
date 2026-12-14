# Live REST API Incremental Load & SCD Type 2 Pipeline

## # Azure-Data-Engineer-Project2-Crypto
This is project 2 on azure, related to Crypto analysis

Architecture & Tech Stack:

**Source** : **CoinGecko Public** **REST API** (returns live crypto market metrics that change every minute).

**Ingestion** : Azure Data Factory (REST Linked Service , Dynamic Copy Activity, Azure databricks Job Activities).

**Storage** : Azure Data Lake Gen2 (Bronze = Raw JSON, Silver = Cleaned data, Gold = SCD1 Fact + SCD2 Dimension).

**Transformation** : Azure Databricks (PySpark + `delta.tables.IsDeltaTable` for `MERGE`).

**Reporting** : Power BI Desktop Service connected to the Gold delta tables.

**PHASE1**: API Exploration and ADF Ingestion (Bronze Layer)

**PHASE2**: Silver Layer Standardization (Databricks)

**PHASE3**: Gold Layer - UPSER and SCD Type 2 (Databricks)
**STEP A** : Fact table UPSERT (SCD Type1 - Delta `Merge`)

**STEP B** : Dimension table SCD Type2 (Rank Change History)
