# Delta Lake

## Por que Delta Lake na camada Bronze?

Após a extração para o MinIO como CSV puro (landing zone), o Delta Lake é utilizado na
**camada bronze** para transformar arquivos estáticos em uma superfície de dados confiável:

- **ACID**: garantia de consistência em INSERTs, UPDATEs e DELETEs concorrentes
- **Time Travel**: acesso a qualquer versão histórica via `versionAsOf` ou `timestampAsOf`
- **Schema enforcement**: rejeita gravações que violam o schema definido
- **Auditoria**: o `_delta_log` registra cada operação com metadados completos

---

## Estrutura física no MinIO

Cada tabela Delta ocupa um diretório no bucket `bronze`:

```
bronze/
├── anuncio/
│   ├── _delta_log/
│   │   ├── 00000000000000000000.json   ← CREATE (carga inicial)
│   │   ├── 00000000000000000001.json   ← UPDATE
│   │   └── 00000000000000000002.json   ← INSERT
│   └── part-00000-*.snappy.parquet
└── proposta/
    ├── _delta_log/
    └── part-*.snappy.parquet
```

O diretório `_delta_log/` é o que diferencia uma tabela Delta de um diretório Parquet comum.
Sem ele, o Spark trata os arquivos como tabela externa simples sem ACID.

---

## Operações demonstradas no Notebook 03

| Operação | Tabela | Detalhe |
|----------|--------|---------|
| `UPDATE` | `anuncio` | Anúncio id=2 entra em negociação; preço ajustado |
| `INSERT` | `proposta` | Nova proposta id=7 adicionada com schema explícito |
| `DELETE` | `proposta` | Proposta id=1 removida (recusada) |
| `DESCRIBE HISTORY` | `anuncio` | Lista todas as versões com timestamp e operação |
| `Time Travel` | `anuncio` | Lê versão 0 (antes do UPDATE) via `.option("versionAsOf", 0)` |

---

## Configuração Spark necessária

Para usar Delta Lake com MinIO, a `SparkSession` precisa de duas configurações além do padrão:

```python
.config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
.config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
```

E para o S3A apontar para o MinIO em vez da AWS:

```python
.config("spark.hadoop.fs.s3a.endpoint", "http://localhost:9020")
.config("spark.hadoop.fs.s3a.path.style.access", "true")   # obrigatório no MinIO
```

> `path.style.access = true` é obrigatório porque o MinIO não suporta o endereçamento
> virtual-host (`bucket.endpoint`) que a AWS usa por padrão.
