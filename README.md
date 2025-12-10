# **ETL e arquitetura de medalhão com Databricks**

### Resumo

Este projeto implementou um pipeline de ETL (Extract, Transform, Load) para coletar, processar e armazenar dados em diferentes níveis (raw -> bronze -> silver -> gold). Cada camada desempenhou um papel no ciclo de vida dos dados, partindo dos dados em seu estado bruto (sem nenhuma limpeza) até um estado refinado para uso em relatórios de business intelligence.

- O Amazon S3 foi usado para armazenar os dados da camada raw.

- O Databricks foi usado para realizar o processo de ETL nas camadas bronze, silver e gold.

- PySpark foi usado para processamento dos dados dentro do Databricks.

### Índice

- [1. Ferramentas utilizadas](https://github.com/luisamuzzi/projeto_etl_medalhao_databricks?tab=readme-ov-file#1-ferramentas-utilizadas)
- [2. Estrutura do pipeline](https://github.com/luisamuzzi/projeto_etl_medalhao_databricks?tab=readme-ov-file#2-estrutura-do-pipeline)
- [3. Estrutura das tabelas](https://github.com/luisamuzzi/projeto_etl_medalhao_databricks?tab=readme-ov-file#3-estrutura-das-tabelas)
- [4. Estratégia de solução](https://github.com/luisamuzzi/projeto_etl_medalhao_databricks?tab=readme-ov-file#4-estrat%C3%A9gia-de-solu%C3%A7%C3%A3o)
- [5. O produto final do projeto](https://github.com/luisamuzzi/projeto_etl_medalhao_databricks?tab=readme-ov-file#5-o-produto-final-do-projeto)
- [6. Conclusão](https://github.com/luisamuzzi/projeto_etl_medalhao_databricks?tab=readme-ov-file#6-conclus%C3%A3o)
- [7. Referências](https://github.com/luisamuzzi/projeto_etl_medalhao_databricks?tab=readme-ov-file#7-refer%C3%AAncias)

### 1. Ferramentas utilizadas

**Os dados:**

O dataset utilizado contém informações sobre transações de vendas de e-commerce e está disponibilizado em: https://archive.ics.uci.edu/dataset/352/online+retail

**Armazenamento dos dados na camada raw:**

Os dados brutos foram armazenados na `Amazon S3`.

**Processamento dos dados nas camadas bronze, silver e gold:**

Os dados foram processados para as camadas da arquitetura de medalhão no `Databricks` por meio de notebooks nos quais se utilizou `PySpark`.

### 2. Estrutura do pipeline

**Ingestão da camada raw para a bronze:**

Após conectar o Databricks com a Amazon S3, os dados raw foram disponibilizados para processamento no Databricks.

Para tanto, foi utilizado o código PySpark descrito no [notebook](notebooks/v2/ingestao-raw-bronze-retail.ipynb).

Antes de salvar os dados na camada bronze, foi realizado apenas o ajuste da coluna CustomerID para string.

**Ingestão da camada bronze para a silver:**

Os dados armazenados em tabela na camada bronze foram processados de acordo com regras de negócio estabelecidas e salvos na camada silver. 

Para tanto, foi utilizado o código PySpark descrito no [notebook](notebooks/v2/ingestao-bronze-silver-retail.ipynb).

As transformações realizadas foram:

- Remoção de nulos;

- Remoção de duplicatas;

- Criação da coluna TotalSales (Quantity x UnityPrice);

- Ajuste da coluna InvoiceDate para exibir apenas a data (sem a informação de hora) e no formato correto de data.

**Ingestão da camada silver para a gold:**

Os dados armazenados em tabela na camada silver foram usados para calcular métricas de negócio e salvos em tabelas na camada gold. 

Para tanto, foi utilizado o código PySpark descrito no [notebook](notebooks/v2/ingestao_silver_gold_retail.ipynb).

Os cálculos realizados foram:

- Tabela `sales_by_customer`: total de vendas por cliente, total de pedidos por cliente e média de vendas por cliente;

- Tabela `sales_per_product`: total de vendas por produto e quantidade total vendida por produto.

- Tabela `sales_per_country`: total de vendas por país e total de produtos vendidos por país.

**Execução:**

Foi criado um job para orquestrar a execução dos notebooks de forma automatizada.

### 3. Estrutura das tabelas

A tabela de dados da camada bronze `online_retail_bronze` tem os seguintes tipos de dados e estrutura:

![Tipos de dados bronze](images/bronze_data_types.png)

![Amostra de dados bronze](images/bronze_data_sample.png)

A tabela de dados da camada silver `online_retail_silver` tem os seguintes tipos de dados e estrutura:

![Tipos de dados silver](images/silver_data_types.png)

![Amostra de dados silver](images/silver_data_sample.png)

A tabela de dados da camada gold `sales_by_customer` tem os seguintes tipos de dados e estrutura:

![Tipos de dados gold sales by customer](images/gold_sales_by_customer_data_types.png)

![Amostra de dados gold sales by customer](images/gold_sales_by_customer_data_sample.png)

A tabela de dados da camada gold `sales_per_product` tem os seguintes tipos de dados e estrutura:

![Tipos de dados gold sales per product](images/gold_sales_per_product_data_types.png)

![Amostra de dados gold sales per product](images/gold_sales_per_product_data_sample.png)

A tabela de dados da camada gold `sales_per_country` tem os seguintes tipos de dados e estrutura:

![Tipos de dados gold sales per country](images/gold_sales_per_country_data_types.png)

![Amostra de dados gold sales per country](images/gold_sales_per_country_data_sample.png)

### 4. Estratégia de solução

1. Upload dos dados em CSV no Amazon S3.

2. Criação das camadas no workspace:

![Workspace](images/workspace.png)

3. Desenvolvimento dos notebooks para ingestão de dados em cada camada:

[Ingestão raw -> bronze](notebooks/v2/ingestao-raw-bronze-retail.ipynb)

[Ingestão bronze -> silver](notebooks/v2/ingestao-bronze-silver-retail.ipynb)

[Ingestão silver -> gold](notebooks/v2/ingestao_silver_gold_retail.ipynb)

4. Criação do job para orquestração do pipeline ETL.

![Job ETL](images/pipeline_job.png)

### 5. O produto final do projeto

O produto final do projeto foi:

- Scripts para processamento dos dados usando PySpark.

- As tabelas armazenadas em cada camada com as devidas transformações.

- Job automatizando a execução do pipeline ETL.

### 6. Conclusão

Esse projeto implementou um pipeline de ETL (Extract, Transform, Load) para coletar, processar e armazenar dados em diferentes níveis (raw -> bronze -> silver -> gold) utilizando o `Amazon S3` como plataforma de armazenamento da camada raw, o `Databricks` para processamento e armazenamento dos dados nas demais camadas e `PySpark` para os tratamentos realizados nos dados.

### 7. Referências

Esse projeto foi desenvolvido como parte do curso EBA (https://renatabiaggi.com/eba/).