# [Lakehouse](https://www.databricks.com/glossary/data-lakehouse)
A data management architecture
- A unified architecture that combines data lakes and data warehouses.
- support ACID transactions on data lake
- enables business intelligence (BI) and machine learning (ML) on all data.
- Introduced by Databricks

Lakehouse data is organized in a *schema-on-read format*
- > Define the schema as needed rather than having a predefined schema
- ? Data harvest

## Load data into a lakehouse
> [Microsoft](https://learn.microsoft.com/en-us/training/modules/get-started-lakehouses/2-fabric-lakehouse): You can follow the ETL (Extract, Transform, Load) process to ingest and transform data before loading to the lakehouse.
- Why not directly load? This is anti-pattern against data lake
- This feature gap in Lakehouse introduce market for Fivetran, Azure Data Factory and other ingestion only solution

## Lakehouse federation
- [definition in Azure](https://learn.microsoft.com/en-us/azure/databricks/query-federation/)

### Catalog federation
- Queries directly access the foreign table in object storage.
- Catalog federation is available for platforms that support direct access to their catalog and storage services.
- The query is only run on Databricks compute
  - catalog federation is more cost-effective and performance-optimized than query federation.
- usecases:
  - migrate to Unity Catalog: need to incrementally phase in data managed from a foreign catalog.
  - a long-term co-exist hybrid model
### Query federation
Unity Catalog queries are pushed down to the foreign database using JDBC. 
- The query is run both in Databricks and using remote compute.
- Use case: ad hoc reporting or proof-of-concept access to operational data stored in external databases.
