# Arquitetura

## Medallion Architecture

O pipeline move os dados por camadas progressivas de qualidade e estrutura:

```mermaid
graph LR
    SQL["SQL Server 2022\nMarketplaceDB\n11 tabelas"]
    LZ["MinIO\nlanding-zone\nCSV bruto"]
    BR["MinIO\nbronze\nDelta Lake"]

    SQL -->|"pyodbc → Spark\nNotebook 01"| LZ
    LZ -->|"Spark + Delta\nNotebook 02"| BR
    BR -->|"DML + Time Travel\nNotebook 03"| BR
```

| Camada | Bucket | Formato | Responsável |
|--------|--------|---------|-------------|
| Origem | SQL Server (`MarketplaceDB`) | Tabelas relacionais | Notebook 00 |
| Landing Zone | `landing-zone` | CSV (um diretório por tabela) | Notebook 01 |
| Bronze | `bronze` | Delta Lake (Parquet + `_delta_log/`) | Notebooks 02–03 |

---

## Infraestrutura

Dois containers gerenciados pelo `docker-compose.yml`:

```mermaid
graph TB
    DC["docker-compose.yml"]
    SQL["SQL Server 2022\nlocalhost:1433\nSA_PASSWORD: Spark@2025!"]
    MINIO["MinIO\nAPI → localhost:9020\nConsole → localhost:9001"]
    DC --> SQL
    DC --> MINIO
```

Ambos usam volumes nomeados (`sqlserver-data`, `minio-data`) para persistência entre reinicializações.

---

## Fluxo de dados no Notebook 01

O padrão de extração é intencional: **pyodbc → pandas → Spark**, em vez de JDBC direto.

```
SQL Server
  └─ pyodbc (ODBC Driver 18)
       └─ pandas DataFrame
            └─ spark.createDataFrame()
                 └─ .write.csv() → s3a://landing-zone/{tabela}/
```

Essa escolha evita a necessidade de configurar o driver JDBC do SQL Server no classpath do Spark,
simplificando o ambiente de desenvolvimento. A limitação é que a paralelização ocorre apenas na
etapa de escrita, não na leitura.
