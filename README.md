# Delta Lake com MinIO e SQL Server — Trabalho 2

Pipeline de dados com Apache Spark, Delta Lake, MinIO e SQL Server.
Cenario: Marketplace de Maquinas Pesadas.

**Alunos:** Gabriel Pagnan, Pedro Afonso, Luan
**Professor:** Prof. Jorge Lima da Silva

---

## Pre-requisitos

- Docker Compose v2+
- Python 3.11
- Java 17
- UV
- ODBC Driver 18 for SQL Server

## Configuracao

```bash
# 1. Copiar e editar variaveis de ambiente
cp .env.example .env

# 2. Subir os containers
docker-compose up -d

# 3. Instalar dependencias
uv sync

# 4. Registrar kernel
uv run python -m ipykernel install --user --name spark-delta-minio --display-name "Python (Spark Delta MinIO)"

# 5. Abrir JupyterLab
uv run jupyter lab --allow-root
```

## Executar os Notebooks (em ordem)

| Notebook | Descricao |
|----------|----------|
| `00_setup_sqlserver.ipynb` | Cria tabelas e carrega dados no SQL Server |
| `01_sqlserver_to_minio.ipynb` | Extrai dados para MinIO (landing-zone) |
| `02_csv_to_delta.ipynb` | Converte CSV para Delta Lake (bronze) |
| `03_dml_delta.ipynb` | Operacoes DML com ACID e Time Travel |

## Acesso aos servicos

| Servico | URL |
|---------|-----|
| JupyterLab | http://localhost:8888 |
| MinIO Console | http://localhost:9001 |
| SQL Server | localhost:1433 |
| Spark UI | http://localhost:4040 |

## Documentacao

```bash
uv run mkdocs serve   # http://localhost:8000
```
