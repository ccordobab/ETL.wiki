# Análisis y Diseño

El desarrollo del pipeline de datos para análisis de IRA se abordó desde una perspectiva de arquitectura de Big Data moderna, dividiendo el trabajo en múltiples componentes integrados:

## Objetivo 1: Pipeline ETL de Big Data
* Se configuró un clúster EMR con Apache Spark para procesamiento distribuido.
* Se implementaron scripts PySpark para ETL con argumentos parametrizables.
* Se estableció una arquitectura de data lake en S3 con capas Raw, Trusted y Refined.
* Se desarrolló ingesta automática desde Open-Meteo API y archivos CSV de SIVIGILA.
* Se creó enriquecimiento de datos mediante joins con información de UPGD desde RDS PostgreSQL.

## Objetivo 2: Análisis Predictivo con Machine Learning
* Se implementaron análisis descriptivos usando SparkSQL para agregaciones por comuna y tipo de UPGD.
* Se desarrolló un modelo de regresión lineal con SparkML para predecir casos de IRA.
* Se configuraron pipelines de ML con VectorAssembler, StringIndexer y OneHotEncoder.
* Se almacenaron predicciones y modelos entrenados en S3 para reutilización.

## Objetivo 3: Infraestructura Serverless
* Se creó una función Lambda para consultas dinámicas a Athena.
* Se configuró API Gateway con endpoints REST para acceso público.
* Se establecieron tablas externas en Athena para consultas SQL ad-hoc.
* Se implementó orquestación completa desde Google Colab con sondeo de estado EMR.

## Consideraciones de Diseño
* **Escalabilidad**: Uso de EMR permite procesamiento distribuido de grandes volúmenes de datos.
* **Separación de capas**: Arquitectura medallion (Raw/Trusted/Refined) asegura calidad y trazabilidad de datos.
* **Serverless**: Lambda y Athena minimizan costos operativos y permiten consultas bajo demanda.
* **Flexibilidad**: Scripts parametrizables facilitan reutilización y mantenimiento.

## Arquitectura de Datos - Pipeline ETL

```
+-------------------+    +-------------------+
|   Open-Meteo API  |    |   CSV SIVIGILA    |
+-------------------+    +-------------------+
         |                        |
         v                        v
+------------------------------------------------+
|                S3 Raw Layer                   |
|  weather_api_bucaramanga/  |  ira_data_bucaramanga/ |
+------------------------------------------------+
         |                        |
         v                        v
+------------------------------------------------+
|              EMR Spark Cluster                |
|    ETL Script: Join, Transform, Enrich        |
+------------------------------------------------+
         |                        |
         v                        v
+------------------------------------------------+
|               S3 Trusted Layer                |
|         joined_weather_ira_data/              |
+------------------------------------------------+
                      |
                      v
+------------------------------------------------+
|              EMR Spark Cluster                |
|   Analysis Script: SparkSQL + SparkML         |
+------------------------------------------------+
                      |
                      v
+------------------------------------------------+
|               S3 Refined Layer                |
| correlations/ | predictions/ | aggregations/  |
+------------------------------------------------+
```

## Arquitectura Serverless - API de Consultas

```
+-----------+
|  Cliente  |
+-----------+
     |
     v
+-------------------+
|   API Gateway     |
|   /irastats       |
+-------------------+
     |
     v
+-------------------+
|  Lambda Function  |
|  Query Handler    |
+-------------------+
     |
     v
+-------------------+
|  Amazon Athena    |
|  SQL Queries      |
+-------------------+
     |
     v
+-------------------+
|    S3 Refined     |
|   Data Tables     |
+-------------------+
```

## Flujo de Datos Completo

```
[INGESTA] → [RAW S3] → [EMR ETL] → [TRUSTED S3] → [EMR ANALYSIS] → [REFINED S3] → [ATHENA] → [LAMBDA API]
    ↓           ↓          ↓           ↓             ↓              ↓          ↓         ↓
  APIs/CSV   Raw Data   Spark     Clean Data    SparkSQL/ML    Analytics   Schema   REST API
            Storage    Processing   Storage      Processing     Results    Catalog   Queries
```