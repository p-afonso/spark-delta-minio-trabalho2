# Pipeline

## Notebooks em detalhe

### Notebook 00 — Setup SQL Server

Cria o schema `dbo` no banco `MarketplaceDB` e carrega os 11 CSVs de `data/` via `pyodbc`.
As tabelas não possuem foreign keys definidas — as relações são lógicas, não estruturais.

Ordem de carga respeita dependências:
```
tipo_maquina → marca → modelo → maquina
estado → municipio → vendedor / comprador
maquina + vendedor → anuncio → proposta → transacao
```

---

### Notebook 01 — SQL Server para MinIO

Padrão por tabela:

```python
df_pd = pd.read_sql("SELECT * FROM {tabela}", conn)     # pyodbc
df_spark = spark.createDataFrame(df_pd)                  # pandas → Spark
df_spark.write.csv(f"s3a://landing-zone/{tabela}/", header=True, mode="overwrite")
```

Resultado no MinIO: um arquivo `part-*.csv` por tabela dentro de `landing-zone/`.

---

### Notebook 02 — CSV para Delta Lake

```python
df = spark.read.csv(f"s3a://landing-zone/{tabela}/", header=True, inferSchema=True)
df.write.format("delta").mode("overwrite").save(f"s3a://bronze/{tabela}/")
```

`DeltaLog.clearCache()` é chamado antes do loop para evitar metadados obsoletos de execuções anteriores.

---

### Notebook 03 — DML no Delta Lake

As operações usam a API `DeltaTable.forPath()`:

```python
dt = DeltaTable.forPath(spark, "s3a://bronze/anuncio/")

# UPDATE
dt.update(condition=col("id") == 2, set={"status": lit("em_negociacao"), "preco": lit(265000.0)})

# INSERT — schema deve ser explícito para corresponder ao tipo da tabela Delta
nova = spark.createDataFrame([(7, 4, 3, 400000.0, date(2026,3,1), "em_analise")], schema=schema_proposta)
nova.write.format("delta").mode("append").save("s3a://bronze/proposta/")

# DELETE
dt_proposta.delete(condition=col("id") == 1)
```

> O INSERT usa `StructType` explícito porque `spark.createDataFrame([Row(...)])` infere
> inteiros Python como `LongType`, incompatível com o `IntegerType` das tabelas criadas via CSV.

**Time Travel:**

```python
spark.read.format("delta").option("versionAsOf", 0).load("s3a://bronze/anuncio/")
```
