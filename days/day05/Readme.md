### What resources are utilized on Day-05:
  
1) Capacity: Microsoft Fabric Capacity Made Easy: What You Need to Know [https://youtu.be/agyhv6J_q2c?si=rgIZnPROrSOtasX6]
2) Workspaces: How to Create Workspace in Microsoft Fabric | Step-by-Step Beginner Guide [https://youtu.be/chTzGINYBKQ?si=9tLTUcr7Z8xd96vl]
3) Items: Microsoft Fabric Explained | OneLake, Lakehouse & All Workloads | Complete Beginner Guide [https://youtu.be/BNCur4HFZsU?si=0uln7JNqq6xIlmxs]

	| Item | Purpose |
	|---|---|
	| Lakehouse | Store and process analytical data |
	| Warehouse | SQL-based analytical processing |
	| Notebook | Execute Spark or Python code |
	| Data Pipeline | Orchestrate data movement |
	| Mirrored Database | Replicate source database data |
	| Semantic Model | Define reporting relationships and measures |
	| Power BI Report | Visualize business information |

4) Delta Tables: What Are Delta Tables in Microsoft Fabric? - Full Guide! [https://youtu.be/8-u26TcA4LM?si=DvJYtvHzhL6MNX8R]
5) Lakehouse vs Warehouse: Data Lake vs Data Warehouse vs Data Lakehouse | Explained with Examples For Beginners [https://youtu.be/RyeveISf2rA?si=u640zmMa7b_gyVfa]

	| Feature | Lakehouse | Warehouse |
	|---|---|---|
	| Primary purpose | Data engineering and processing | Structured analytics and reporting |
	| Main processing engine | Apache Spark | T-SQL engine |
	| Data storage | Delta tables and files in OneLake | Delta tables in OneLake |
	| Languages | PySpark, Python, Spark SQL | T-SQL |
	| Data types | Structured and unstructured | Primarily structured |
	| Data transformations | Spark notebooks | SQL procedures and queries |
	| SQL analytics endpoint | Read-only for Delta tables | Warehouse supports SQL writes |
	| Typical users | Data engineers and data scientists | SQL developers and BI analysts |

6) Workspace Roles:

	| Permission | Admin | Member | Contributor | Viewer |
	|---|---|---|---|---|
	| View workspace content | ✅ | ✅ | ✅ | ✅ |
	| Create Fabric items | ✅ | ✅ | ✅ | ❌ |
	| Edit and delete items | ✅ | ✅ | ✅ | ❌ |
	| Run notebooks and pipelines | ✅ | ✅ | ✅ | ❌ |
	| Manage workspace access | ✅ | Limited | ❌ | ❌ |
	| Manage workspace settings | ✅ | Limited | ❌ | ❌ |
	| Delete workspace | ✅ | ❌ | ❌ | ❌ |
	| Assign workspace roles | ✅ | Limited | ❌ | ❌ |

### Notes

1. **Mirroring:** A data replication feature in Fabric that continuously copies data from operational databases into OneLake, storing it in the open Delta Lake format.
2. **Capacity:** The compute resource that runs Fabric workloads. Fabric capacity is measured in Capacity Units (CUs).
3. **Workspace:** A logical container used to organize and manage Fabric resources. It includes lakehouses, warehouses, notebooks, data pipelines, mirrored databases, semantic models, and Power BI reports.
4. **Items:** Individual resources created inside a workspace.
5. **OneLake:** The unified logical data lake for Microsoft Fabric. It is Fabric's storage foundation and supports the open Delta Lake format.
6. **Delta Tables:** Store data in Parquet files (columnar storage files) and a Delta transaction log, enabling time travel and schema enforcement.
7. **SQL Analytics Endpoint:** Provides a T-SQL interface for querying Delta tables stored in OneLake. Fabric automatically creates a SQL analytics endpoint for mirrored databases.
8. **Lakehouse:** Combines the capabilities of a data lake and a data warehouse.
9. **Data Warehouse:** Designed mainly for storing structured data and performing SQL-based analytics. It uses SQL for querying and analytics.
10. **Workspace roles:** Control what users can do inside a workspace and follow role-based access control (RBAC). The four roles are Owner, Member, Contributor, and Viewer, each with its own access controls.

| Fabric Stock Keeping Units | Capacity Units (CUs) | Compute capacity |
|---|---:|---|
| F2 | 2 | Small |
| F4 | 4 | Small |
| F8 | 8 | Medium |
| F16 | 16 | Medium |
| F32 | 32 | Large |
| F64 | 64 | Large |
| F128 | 128 | Very large |
| F256 | 256 | Very large |

