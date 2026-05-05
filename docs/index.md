# Delta Lake com MinIO e SQL Server

## Contextualizacao do Trabalho

Este trabalho foi desenvolvido como requisito parcial para a disciplina de **Engenharia de Dados** na Pos-Graduacao.
O objetivo e demonstrar na pratica a construcao de um **pipeline de dados** utilizando
**Apache Spark + Delta Lake + MinIO + SQL Server**, seguindo a **Arquitetura Medallion**.

### Alunos

| Nome |
|------|
| Gabriel Pagnan |
| Pedro Afonso |
| Luan |

**Professor:** Prof. Jorge Lima da Silva

### Repositorio de Referencia

- [spark-delta-minio-sqlserver](https://github.com/jlsilva01/spark-delta-minio-sqlserver)

---

## Cenario: Marketplace de Maquinas Pesadas

O mesmo cenario do Trabalho 1 e utilizado aqui, porem agora com uma arquitetura de dados mais robusta.
Os dados do marketplace sao armazenados em **SQL Server**, extraidos para o **MinIO** em formato CSV
(landing zone) e convertidos para **Delta Lake** (camada bronze).

---

## Tecnologias Utilizadas

| Tecnologia | Versao | Papel |
|------------|--------|-------|
| Apache Spark | 3.5.3 | Motor de processamento distribuido |
| Delta Lake | 3.2.0 | Formato ACID sobre Parquet |
| MinIO | latest | Object storage S3-compativel |
| SQL Server | 2022 | Banco de dados relacional de origem |
| Python | 3.11 | Linguagem principal |
| Docker Compose | v2+ | Orquestracao dos containers |
| UV | latest | Gerenciador de pacotes Python |

---

## Estrutura do Repositorio

```
spark-trabalho-2/
+-- docker-compose.yml       <- SQL Server + MinIO
+-- pyproject.toml           <- Dependencias Python
+-- .env.example             <- Variaveis de ambiente
+-- mkdocs.yml               <- Configuracao da documentacao
+-- notebooks/
|   +-- 00_setup_sqlserver.ipynb    <- Criacao das tabelas
|   +-- 01_sqlserver_to_minio.ipynb <- Extracao para MinIO
|   +-- 02_csv_to_delta.ipynb       <- Conversao para Delta Lake
|   +-- 03_dml_delta.ipynb          <- Operacoes DML
+-- data/                    <- CSVs com dados iniciais
+-- docs/                    <- Documentacao MkDocs
```
