# Tabelas Gerenciadas vs Não Gerenciadas

## Definição

O Spark/Delta Lake distingue dois tipos de tabelas quanto ao controle do ciclo de vida dos dados:

| | Tabela Gerenciada | Tabela Não Gerenciada (External) |
|--|-------------------|----------------------------------|
| **Metadados** | Spark Metastore (Hive) | Spark Metastore |
| **Dados físicos** | Gerenciados pelo Spark | Gerenciados pelo usuário |
| **Local dos dados** | Definido pelo Spark (`spark.sql.warehouse.dir`) | Definido pelo usuário (qualquer path) |
| **`DROP TABLE`** | Remove metadados **e** arquivos físicos | Remove apenas metadados; arquivos permanecem |
| **Portabilidade** | Acoplada ao metastore | Independente — o path persiste |

---

## Como são criadas

**Tabela gerenciada** — o Spark escolhe o caminho:

```python
# Registra no metastore e grava em spark-warehouse/
df.write.format("delta").saveAsTable("bronze.anuncio")
```

**Tabela não gerenciada** — o usuário define o caminho:

```python
# Grava no path informado; o metastore só aponta para ele
df.write.format("delta").save("s3a://bronze/anuncio/")

# Opcionalmente registra no metastore como tabela external:
spark.sql("""
    CREATE TABLE IF NOT EXISTS bronze.anuncio
    USING DELTA
    LOCATION 's3a://bronze/anuncio/'
""")
```

---

## Neste trabalho: tabelas não gerenciadas

Todas as tabelas Delta deste projeto são **não gerenciadas**. A gravação é feita diretamente
no MinIO via path S3A:

```python
df.write.format("delta").mode("overwrite").save(f"s3a://bronze/{tabela}/")
```

E a leitura é feita pelo mesmo path, sem passar pelo metastore:

```python
spark.read.format("delta").load("s3a://bronze/anuncio/")
DeltaTable.forPath(spark, "s3a://bronze/anuncio/")
```

**Por que essa escolha?**  
Em ambiente com MinIO (object storage externo), usar tabelas não gerenciadas é a abordagem
natural: o metastore do Spark é local e efêmero (reinicia com cada `SparkSession`), enquanto
os dados no MinIO persistem. Se fosse usado `saveAsTable`, os metadados seriam perdidos a
cada sessão e o Spark não conseguiria localizar as tabelas pelo nome.

---

## Comparação com o Trabalho 1

No **Trabalho 1** (Apache Iceberg), as tabelas foram registradas no catálogo Iceberg com
`CREATE TABLE ... USING iceberg`, caracterizando tabelas **gerenciadas pelo catálogo Iceberg**.
O catálogo persiste os metadados independentemente da sessão Spark.

No **Trabalho 2** (Delta Lake), sem um catálogo externo configurado (ex: Hive Metastore, Unity
Catalog), as tabelas são acessadas exclusivamente pelo path — portanto **não gerenciadas**.

| Aspecto | Trabalho 1 (Iceberg) | Trabalho 2 (Delta Lake) |
|---------|----------------------|-------------------------|
| Tipo | Gerenciada pelo catálogo | Não gerenciada (path-based) |
| Catálogo | Iceberg REST / Hive | Nenhum (SparkSession local) |
| Persistência dos metadados | Sim (catálogo externo) | Não (efêmero por sessão) |
| Acesso | `spark.table("bronze.anuncio")` | `.load("s3a://bronze/anuncio/")` |
| `DROP TABLE` apaga dados? | Depende da configuração | Não (arquivos permanecem no MinIO) |

---

## Demonstração prática

O trecho abaixo está no **Notebook 03** e demonstra a diferença de comportamento:

```python
# Tabela não gerenciada — acesso direto pelo path (padrão deste trabalho)
df_path = spark.read.format("delta").load("s3a://bronze/anuncio/")
df_path.show()

# Registra temporariamente como tabela gerenciada na sessão atual
spark.sql("""
    CREATE OR REPLACE TEMP VIEW anuncio_view
    USING DELTA
    OPTIONS (path 's3a://bronze/anuncio/')
""")
spark.sql("SELECT * FROM anuncio_view").show()

# Se fizéssemos DROP TABLE da view, os dados em s3a://bronze/anuncio/ permanecem intactos
# Em uma tabela gerenciada, o DROP apagaria os arquivos
```
