# Day 07 Notes — 2026-12-31

## 1. File Load

File loading is the process of reading source files (CSV, JSON, Parquet, etc.) and loading their data into Bronze Delta tables.

The Bronze layer is the first stage of the Medallion Architecture, where source data is preserved with minimal transformation.

### Architecture

1. **Source files:** Receive CSV, JSON, or Parquet files.
2. **Landing zone:** Store the original files in the Lakehouse Files area.
3. **Fabric Notebook:** Read files using PySpark.
4. **Metadata enrichment:** Add four audit columns.
5. **Bronze Delta table:** Store the loaded records.
6. **File archive:** Move successfully processed files to an archive folder.

### Bronze Load Metadata Columns

| Column | Data type | Purpose |
| --- | --- | --- |
| `_batch_id` | `STRING` | Identifies the ingestion batch |
| `_load_ts` | `TIMESTAMP` | Records when the data was loaded |
| `_source` | `STRING` | Identifies the originating system |
| `_file_name` | `STRING` | Records the source file name |

Suppose `customers.csv` contains:

| CustomerID | Name | City |
| --- | --- | --- |
| 101 | Rahul | Pune |
| 102 | Amit | Mumbai |

After Bronze ingestion, the table contains:

| CustomerID | Name | City | `_batch_id` | `_load_ts` | `_source` | `_file_name` |
| --- | --- | --- | --- | --- | --- | --- |
| 101 | Rahul | Pune | B001 | 2026-12-31 10:00:00 | CRM | customers.csv |
| 102 | Amit | Mumbai | B001 | 2026-12-31 10:00:00 | CRM | customers.csv |

## 2. NotebookUtils File Commands

`notebookutils.fs` is a Microsoft Fabric utility for managing files and directories in Lakehouses and supported storage systems.

Microsoft documents commands for listing, copying, moving, deleting, and inspecting files.

| Command | Description |
| --- | --- |
| `notebookutils.fs.ls()` | List files and folders |
| `notebookutils.fs.mkdirs()` | Create directories |
| `notebookutils.fs.cp()` | Copy files |
| `notebookutils.fs.mv()` | Move files |
| `notebookutils.fs.rm()` | Delete files |
| `notebookutils.fs.exists()` | Check whether a file exists |
| `notebookutils.fs.head()` | Read the beginning of a file |
| `notebookutils.fs.put()` | Write text to a file |
| `notebookutils.fs.fastcp()` | Copy large files efficiently |
