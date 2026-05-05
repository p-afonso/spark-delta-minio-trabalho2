# Delta Lake

## O que e o Delta Lake?

O **Delta Lake** e uma camada de armazenamento open-source que adiciona confiabilidade ao Data Lake.
Construido sobre arquivos **Parquet**, adiciona suporte a transacoes ACID, versionamento e time travel.

## Por que Delta Lake no pipeline?

Apos a extracao dos dados do SQL Server para o MinIO (formato CSV), o Delta Lake e utilizado na
**camada bronze** para garantir:

- **ACID** em operacoes de INSERT, UPDATE e DELETE
- **Versionamento** automatico via `_delta_log`
- **Time Travel** para auditoria e recuperacao de dados

## Estrutura no MinIO (Bronze)

```
bronze/
+-- anuncio/
|   +-- _delta_log/
|   |   +-- 00000000000000000000.json
|   |   +-- 00000000000000000001.json
|   +-- part-00000-*.snappy.parquet
+-- maquina/
+-- transacao/
...
```

## Operacoes Demonstradas

| Operacao | Descricao |
|----------|----------|
| `CREATE TABLE` | Criacao da tabela Delta a partir do CSV |
| `INSERT` | Novos anuncios e propostas |
| `UPDATE` | Atualizacao de status e preco |
| `DELETE` | Remocao de registros invalidos |
| `DESCRIBE HISTORY` | Historico completo de transacoes |
