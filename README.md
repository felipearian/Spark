# Spark: Python e Spark para Big Data

Meus notebooks e anotações do curso *Python and Spark for Big Data* (Jose Portilla): PySpark do básico de DataFrames até machine learning com MLlib, NLP, sistemas de recomendação e Spark Streaming.

![Capa](docs/images/capa.png)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

*O código da capa é um resumo ilustrativo do notebook de regressão linear.*

## Conteúdo

| Pasta | O que tem |
|---|---|
| [Python-Crash-Course](Python-and-Spark-for-Big-Data-master/Python-Crash-Course) | Revisão rápida de Python, com exercícios e soluções |
| [Spark_DataFrames](Python-and-Spark-for-Big-Data-master/Spark_DataFrames) | Básico de DataFrames, operações, GroupBy e agregações, datas e timestamps, dados faltantes |
| [Spark_DataFrame_Project_Exercise](Python-and-Spark-for-Big-Data-master/Spark_DataFrame_Project_Exercise) | Projeto com a série de ações do Walmart (`walmart_stock.csv`), com solução |
| [Spark_for_Machine_Learning](Python-and-Spark-for-Big-Data-master/Spark_for_Machine_Learning) | Regressão linear, regressão logística (inclui o Titanic), métodos de árvore, clustering, NLP e sistemas de recomendação. Cada tema tem code along, exemplo e um "projeto de consultoria" com solução |
| [Spark Streaming](Python-and-Spark-for-Big-Data-master/Spark%20Streaming) | Introdução ao Spark Streaming com leitura de tweets (`TweetRead.py`) |
| [Data Set Generator](Python-and-Spark-for-Big-Data-master/Data%20Set%20Generator%20(remove%20me%20the%20future!)) | Notebook que gera dados falsos para os exercícios |

Na raiz ficam os slides do curso em PDF: visão geral, Spark, DataFrames, machine learning e regressão linear.

## Como rodar

```bash
pip install pyspark jupyter
jupyter notebook
```

O PySpark precisa de Java instalado (11 ou 17). O material do curso é do autor. Aqui estão as minhas anotações e soluções.
