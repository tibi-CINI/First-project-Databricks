# Projeto de Vendas Fictícias - Databricks

## 📌 Objetivo
Este projeto demonstra um pipeline de dados completo no Databricks usando o modelo **Medallion Architecture** (Bronze → Prata → Ouro).  
O dataset utilizado é fictício (Sales 2021) e serve para treinar ingestão, transformação e consumo em BI.

---

## 🏗️ Arquitetura

- **Bronze (Raw)**  
  Dados brutos ingeridos diretamente de CSV/JSON hospedados em GitHub.

- **Prata (Curated)**  
  Dados limpos e padronizados (tipos corrigidos, duplicados removidos, datas normalizadas).

- **Ouro (Gold)**  
  Dados sumarizados e agregados, prontos para consumo em ferramentas de BI (ex.: Power BI).

---

## 🔹 Dataset
Fonte: [Sales 2021 - GitHub](https://raw.githubusercontent.com/luisconcha/sample_data_repo/main/sales/sales_2021.csv)

---

## 🚀 Passos do Pipeline

### 1. Ingestão (Bronze)
```python
df_bronze = spark.read.csv(
    "https://raw.githubusercontent.com/luisconcha/sample_data_repo/main/sales/sales_2021.csv",
    header=True, inferSchema=True
)
df_bronze.write.format("delta").mode("overwrite").saveAsTable("bronze_sales")
