# Arquitetura do Pipeline

## Visao Geral

O pipeline segue a **Arquitetura Medallion**, movendo os dados em camadas progressivas de qualidade.

```mermaid
graph LR
    SQL["SQL Server\n(Fonte)"]
    LZ["MinIO\nLanding Zone\n(CSV bruto)"]
    BR["MinIO\nBronze\n(Delta Lake)"]
    NB["Spark\nNotebooks"]

    SQL -->|"01 - Extracao\npyodbc + Spark"| LZ
    LZ -->|"02 - Conversao\nSpark + Delta"| BR
    BR -->|"03 - DML\nINSERT/UPDATE/DELETE"| BR
    NB -.->|"orquestra"| SQL
    NB -.->|"orquestra"| LZ
    NB -.->|"orquestra"| BR
```

## Camadas

| Camada | Storage | Formato | Notebook |
|--------|---------|---------|----------|
| Origem | SQL Server | Tabelas relacionais | `00_setup_sqlserver` |
| Landing Zone | MinIO (`landing-zone`) | CSV | `01_sqlserver_to_minio` |
| Bronze | MinIO (`bronze`) | Delta Lake (Parquet + `_delta_log`) | `02_csv_to_delta` + `03_dml_delta` |

## Infraestrutura (Docker)

```mermaid
graph TB
    DC["docker-compose.yml"]
    SQL["SQL Server 2022\nlocalhost:1433"]
    MINIO["MinIO\nAPI: localhost:9020\nConsole: localhost:9001"]
    DC --> SQL
    DC --> MINIO
```

- **SQL Server**: banco relacional de origem com 9 tabelas do marketplace
- **MinIO**: object storage S3-compativel para landing zone e camada bronze
