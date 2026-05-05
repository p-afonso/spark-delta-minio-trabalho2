# Trabalho 2 — Delta Lake com MinIO e SQL Server

Pipeline de dados com Arquitetura Medallion: SQL Server → MinIO (CSV) → Delta Lake (Bronze).  
Cenário: Marketplace de Máquinas Pesadas.

**Alunos:** Gabriel Pagnan, Pedro Afonso, Luan  
**Professor:** Prof. Jorge Lima da Silva  
**Documentação técnica:** `uv run mkdocs serve` → http://localhost:8000

---

## Pré-requisitos

- Docker Compose v2+
- Java 17 (`sudo apt install openjdk-17-jdk-headless`)
- [UV](https://docs.astral.sh/uv/getting-started/installation/) (gerencia Python 3.11 automaticamente)
- [ODBC Driver 18 for SQL Server](https://learn.microsoft.com/pt-br/sql/connect/odbc/linux-mac/installing-the-microsoft-odbc-driver-for-sql-server)

---

## Setup

```bash
# 1. Copiar e configurar variáveis de ambiente
cp .env.example .env

# 2. Subir a infraestrutura (SQL Server + MinIO)
docker-compose up -d

# 3. Instalar dependências Python (cria venv com Python 3.11)
uv sync

# 4. Registrar o kernel Jupyter
uv run python -m ipykernel install --user \
    --name spark-delta-minio \
    --display-name "Python (Spark Delta MinIO)"

# 5. Abrir JupyterLab
uv run jupyter lab
```

---

## Execução

Execute os notebooks em ordem com o kernel **Python (Spark Delta MinIO)**:

| Notebook | Descrição |
|----------|-----------|
| `00_setup_sqlserver.ipynb` | Cria o banco `MarketplaceDB` e carrega os dados iniciais via CSV |
| `01_sqlserver_to_minio.ipynb` | Extrai todas as tabelas → MinIO `landing-zone` em formato CSV |
| `02_csv_to_delta.ipynb` | Converte os CSVs → Delta Lake no bucket `bronze` |
| `03_dml_delta.ipynb` | INSERT, UPDATE, DELETE, Time Travel e análise de tabelas gerenciadas |

---

## Serviços

| Serviço | Endereço |
|---------|----------|
| JupyterLab | http://localhost:8888 |
| MinIO Console | http://localhost:9001 |
| SQL Server | `localhost:1433` |
| Spark UI (durante execução) | http://localhost:4040 |
