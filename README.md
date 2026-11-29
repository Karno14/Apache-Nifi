# Apache NiFi ETL Pipeline — PostgreSQL to CSV

Automated ETL data pipeline built with **Apache NiFi 2.12.0** and **PostgreSQL 16** running on **Docker**.  
The pipeline extracts scheduled time-windowed records from PostgreSQL and exports them into timestamped `.csv` files.

## Architecture

![Process Group ETL](Process_group_ETL.png)

![ETL Monitoring Report Score](ETL_Monitoring_Report_Score.png)

```text
GenerateFlowFile (Scheduled: every 5 min)
        │
        ▼
UpdateAttribute (Dynamic startdate, enddate & filename)
        │
        ▼
ExecuteSQLRecord (PostgreSQL JDBC + CSVRecordSetWriter)
        │
        ▼
PutFile (Export timestamped .csv to local output/)
```

## Tech Stack
- **Orchestration / ETL:** Apache NiFi `2.12.0`
- **Database:** PostgreSQL `16-alpine` (JDBC driver `postgresql-42.7.5.jar`)
- **Containerization:** Docker Desktop (WSL2)

## Repository Structure
- `flows/nifi-etl-postgresql-flow.json` — Exported Apache NiFi flow definition
- `README.md` — Project documentation
- `.gitignore` — Excludes Docker WSL disk images, sensitive backups, and generated `.csv` outputs

## How to Run
1. Start PostgreSQL and Apache NiFi containers on the same Docker network (`--network belajar-ssis_default`) with PostgreSQL JDBC driver mounted/installed at `/opt/nifi/nifi-current/drivers/postgresql-42.7.5.jar`.
2. Open NiFi Web UI at `https://localhost:8443/nifi/`.
3. Import `flows/nifi-etl-postgresql-flow.json` (drag a **Process Group** onto the canvas and upload the flow definition, or restore as `flow.json.gz`).
4. Configure and enable **`DBCPConnectionPool`** with your PostgreSQL credentials:
   - **Database Connection URL:** `jdbc:postgresql://postgres-db:5432/belajar_db`
   - **Database Driver Class Name:** `org.postgresql.Driver`
   - **Database Driver Location(s):** `/opt/nifi/nifi-current/drivers/postgresql-42.7.5.jar`
5. Start the flow processors to generate timestamped `.csv` reports in `output/`.
