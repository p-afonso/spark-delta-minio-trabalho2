# Delta Lake com MinIO e SQL Server

## Sobre o Trabalho

Este projeto é o **Trabalho 2** da disciplina de Engenharia de Dados (Pós-Graduação), orientado pelo
**Prof. Jorge Lima da Silva**. O objetivo é construir um pipeline completo de dados seguindo a
**Arquitetura Medallion**, desde a extração de um banco relacional até operações ACID em Delta Lake.

| Aluno | |
|-------|-|
| Gabriel Pagnan | |
| Pedro Afonso | |
| Luan | |

Repositório de referência utilizado como base: [jlsilva01/spark-delta-minio-sqlserver](https://github.com/jlsilva01/spark-delta-minio-sqlserver)

---

## Cenário

Os dados simulam um **Marketplace de Máquinas Pesadas** — plataforma onde vendedores anunciam
equipamentos (tratores, retroescavadeiras, guindastes) e compradores fazem propostas de aquisição.

O banco relacional de origem possui 11 tabelas organizadas em três domínios:

```
Catálogo       → tipo_maquina, marca, modelo
Localização    → estado, municipio
Atores         → vendedor, comprador
Negócio        → maquina, anuncio, proposta, transacao
```

---

## Tecnologias

| Tecnologia | Versão | Papel |
|------------|--------|-------|
| Apache Spark | 3.5.3 | Motor de processamento distribuído |
| Delta Lake | 3.2.0 | Formato ACID sobre Parquet |
| MinIO | latest | Object storage S3-compatível (landing zone e bronze) |
| SQL Server | 2022 | Banco relacional de origem |
| Python | 3.11 | Linguagem principal dos notebooks |
| Docker Compose | v2+ | Orquestração dos containers |
| UV | latest | Gerenciador de dependências Python |

> Para instalação e execução, consulte o [README](https://github.com/p-afonso/spark-delta-minio-trabalho2#readme) do repositório.
