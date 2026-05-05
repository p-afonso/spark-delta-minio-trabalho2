# Pipeline de Dados

## Fluxo Completo

### Notebook 00 - Setup SQL Server

Cria o banco `MarketplaceDB` e carrega as 9 tabelas do marketplace a partir dos CSVs em `data/`.

Tabelas criadas:
`tipo_maquina`, `marca`, `modelo`, `estado`, `municipio`, `vendedor`, `comprador`, `maquina`, `anuncio`, `proposta`, `transacao`

### Notebook 01 - SQL Server para MinIO (Landing Zone)

- Conecta ao SQL Server via `pyodbc`
- Le cada tabela como DataFrame Spark
- Grava em CSV no bucket `landing-zone` do MinIO

### Notebook 02 - CSV para Delta Lake (Bronze)

- Le os CSVs do bucket `landing-zone`
- Converte para formato Delta Lake
- Grava no bucket `bronze` com schema explicito

### Notebook 03 - DML no Delta Lake

Demonstra as operacoes ACID sobre as tabelas Delta na camada bronze:

| Operacao | Tabela | Descricao |
|----------|--------|----------|
| UPDATE | anuncio | Atualiza status de anuncio para `em_negociacao` |
| INSERT | proposta | Adiciona nova proposta de compra |
| DELETE | proposta | Remove proposta recusada |
| DESCRIBE HISTORY | anuncio | Exibe historico de versoes |
