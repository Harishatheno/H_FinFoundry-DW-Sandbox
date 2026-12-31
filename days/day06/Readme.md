# Resources Utilized on Day-06 [2026-12-30]

1. **Delta Tables:** Delta Tables in Microsoft Fabric: A Beginner's Guide By 2025 | Fabric | Microsoft | Taik18 [https://youtu.be/SE_Aop70gfE?si=U9e63ujHTJctmLYk]

2. **Mirroring:** 12. Microsoft Fabric Mirroring | Create a Mirrored Database [https://youtu.be/KlDaLSD1a7Y?si=NFvTD0LYc308QoUm]

## Notes

### 1. Mirroring

Mirroring continuously replicates data from a source database into delta tables in OneLake, without requiring traditional ETL pipelines.

- **Stage 1: Initial Snapshots**  
  Copies the existing data from selected tables into OneLake as Delta tables.
- **Stage 2: Continuous Change Replication**  
  Tracks changes in the source database and pulls only subsequent changes instead of the entire table.

Replication computes are free: Fabric does not charge Fabric capacity consumption for the mirroring replication process. This reduces the need for custom ingestion pipelines.

Mirroring tables represent the current state of the source data, not a complete historical record of every change. Delta Logs track changes in a Delta table, subject to retention policies.

### 2. Microsoft Fabric Delta Lake retention policies

There are two important retention policies:

1. **Data file retention:** How long deleted or outdated data files are preserved.
2. **Transaction log retention:** How long the history of table changes is preserved.

For Microsoft Fabric Lakehouse:

- **7 days** is the default retention threshold for obsolete data files.
- **30 days** is the default transaction log retention.
- **90 days, 180 days, or 365 days** can be configured.
- Longer retention requires additional storage and appropriate maintenance settings.

| Retention type | Default period | Maximum limit |
| --- | --- | --- |
| Data file retention (`delta.deletedFileRetentionDuration`) | **7 days** | No fixed maximum defined by Delta Lake |
| Transaction log retention (`delta.logRetentionDuration`) | **30 days** | No fixed maximum defined by Delta Lake |
| Time Travel | Depends on available data files and transaction logs | No universal fixed maximum |

### 3. Cross-tenant mirroring limitation

Cross-tenant mirroring is not supported for Azure SQL Databases when the source database and Microsoft Fabric workspaces belong to different Microsoft Entra ID tenants.

#### Same tenant vs. cross tenant

| Scenario | Supported? |
| --- | --- |
| Azure SQL Database → Fabric in same tenant | ✅ Yes |
| Azure SQL Database → Fabric in different tenant | ❌ No |
| Azure SQL Database → Fabric in different Azure subscriptions but same tenant | ✅ Yes, subject to configuration |
| Fabric SQL Database → another workspace through built-in mirroring | ❌ No, mirroring is restricted to its own workspace |

Azure SQL mirroring depends on:

- Microsoft Entra ID authentication
- Managed identities
- Database permissions
- OneLake replication authorization

Cross-tenant identity and authorization requirements prevent the supported Azure SQL mirroring workflow from operating across separate Entra tenants.

#### Alternative solutions

- **Fabric Data Factory pipelines:** Copy data from the source database into a Fabric Lakehouse.
- **Dataflows Gen2:** Ingest and transform data using supported connections.
- **Custom CDC pipelines:** Capture database changes and apply them to Delta tables.

#### Comparing solutions

##### Based on feature

| Feature | Fabric Data Factory Pipelines | Dataflows Gen2 | Custom CDC Pipelines |
| --- | --- | --- | --- |
| Primary purpose | Data ingestion and orchestration | Data ingestion and transformation | Capture and replicate data changes |
| Cross-tenant transfer | ✅ With access configuration | ✅ With access configuration | ✅ With access configuration |
| Initial full data load | ✅ | ✅ | ✅ Requires initial-load design |
| Incremental loading | ✅ Configurable | ✅ Supported in applicable scenarios | ✅ Native to CDC |
| Near-real-time synchronization | ❌ Typically scheduled | ❌ Typically scheduled | ✅ Possible |
| INSERT handling | ✅ | ✅ | ✅ |
| UPDATE handling | ✅ Requires appropriate logic | ✅ Depends on destination configuration | ✅ |
| DELETE handling | ⚠️ Requires additional logic | ⚠️ Requires additional logic | ✅ |
| Data transformation | ✅ Basic to advanced | ✅ Strong Power Query support | ✅ Custom |
| Setup complexity | Low to medium | Low to medium | High |
| Coding required | Usually minimal | Usually no code | Usually yes |
| Operational maintenance | Low to medium | Low to medium | High |
| Best suited for | Batch and incremental ingestion | Data cleaning and transformation | Continuous change synchronization |

##### Based on cost

| Cost factor | Fabric Data Factory Pipelines | Dataflows Gen2 | Custom CDC Pipelines |
| --- | --- | --- | --- |
| Relative operating cost | 🟢 Low to medium | 🟡 Medium | 🟡 Medium to high |
| Initial development cost | 🟢 Low | 🟢 Low | 🔴 High |
| Fabric capacity consumption | Copy activity and orchestration | Dataflow execution and transformations | Spark, streaming, or pipeline compute |
| Storage cost | OneLake destination data | OneLake destination and possible staging data | OneLake data and CDC checkpoints |
| Source Azure SQL cost | Query and data extraction workload | Query and transformation workload | CDC capture and log processing |
| Network transfer cost | Possible Azure egress charges | Possible Azure egress charges | Possible Azure egress charges |
| Maintenance cost | Low to medium | Low to medium | High |
| Cost of frequent synchronization | Increases with execution frequency | Increases with refresh frequency | Depends on change volume and architecture |
| Most cost-effective use case | Scheduled bulk/incremental copying | Transformation-heavy workloads | High-frequency change replication |

### 4. Azure Data Factory vs. Fabric Data Factory

- **Azure Data Factory:** A standalone Azure service designed for enterprise data integration and orchestration.
- **Fabric Data Factory:** An integrated data engineering service within Microsoft Fabric, designed to work closely with OneLake, Lakehouses, Warehouses, and Power BI.

#### Architecture difference

**Azure Data Factory**  
A typical workflow:

1. Read data from Azure SQL Database.
2. Transform or copy the data.
3. Load it into Azure Data Lake Storage Gen2.
4. Use another service, such as Fabric, for analytics.

**Fabric Data Factory**  
A typical workflow:

1. Read data from Azure SQL Database.
2. Use a Fabric Data Factory pipeline.
3. Load data directly into a Fabric Lakehouse.
4. Store the data as Delta tables.
5. Analyze it using Fabric SQL, Spark, or Power BI.

Fabric simplifies integration with its analytics workloads.

### 5. Change Data Capture

**CDC (Change Data Capture)** is a technique used to identify and capture changes made to a database, including:

1. **INSERT:** New records added.
2. **UPDATE:** Existing records modified.
3. **DELETE:** Existing records removed.

Instead of copying an entire database repeatedly, CDC allows you to process only the changes.

# My Understanding:

*1) Why can't the mirror alone answer "how long did applications sit in Submitted status last month?"*
	
	Because Microsoft Fabric Mirroring primarily maintains the current state of source data, not the complete history of every status change. 
	What can we do then…
		○ Enable Change Data Capture (CDC) or maintain a status-history table at the source.
		○ Store status transitions with timestamps in a Fabric Lakehouse.
		○ Calculate the duration between entering and leaving each status.
		
*2) What kinds of column are not mirrored, and what does the design do for tables that need them?*
	
	Depending upon Source Database, Some column types aren't supported by Fabric Mirroring
	Azure SQL Database mirroring, unsupported types include:
		• geometry
		• geography
		• hierarchyid
		• sql_variant
	What can we do then…
		1. Create a source-side view or staging table that converts unsupported values into supported data types.
		2. Use a Fabric Data Factory pipeline to copy the transformed data into a Lakehouse.
		3. Maintain those tables separately from the mirrored tables.
	
*3) What is a shortcut, and is any data copied when you create one?*
	
	A shortcut in Microsoft Fabric is a reference to data stored in another location. Basically it allows Fabric to access existing data without physically copying it.
	
