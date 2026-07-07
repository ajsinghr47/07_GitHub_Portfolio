# Unitywater - Azure Lakehouse and IoT Telemetry Platform

## Business Context
Modernized the enterprise data platform to support operational analytics using SCADA telemetry, FTP weather feeds, and SQL Server data sources.

## Source Systems
- SCADA pump and sensor telemetry, approximately 5 million records per day
- FTP-based weather data files pulled every 30 minutes
- SQL Server operational data extracted daily as batch loads

## Architecture Pattern
- SCADA data ingested using Azure Event Hub and landed into Azure Storage / ADLS
- Event-based Databricks Python notebook jobs processed SCADA telemetry into the Lakehouse
- FTP weather files pulled every 30 minutes and processed using Databricks batch jobs
- SQL Server data pulled daily using Azure Data Factory batch orchestration
- Bronze, Silver, and Gold layers implemented using Medallion Architecture
- Consumption enabled through Azure Data Explorer, Power BI, and business-user analytics

## Role
Enterprise Data Architect responsible for target-state architecture, Lakehouse design, ingestion strategy, data modeling, pipeline design, performance optimization, governance, and team mentoring.

## Outcome
Reduced processing time from approximately 10 days to 6 hours through parallel, regional processing and scalable Databricks job design.
