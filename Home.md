# Home

Este proyecto documenta el desarrollo de un pipeline completo de datos para el análisis de infecciones respiratorias agudas (IRA) en Bucaramanga, integrando datos meteorológicos y de salud pública. El objetivo principal es crear una solución escalable en la nube que permita el procesamiento, análisis y consulta de grandes volúmenes de datos utilizando tecnologías de Big Data y servicios de Amazon Web Services (AWS).

## Integrantes

- Camilo Córdoba
- Juan Esteban Garcia
- Nicolas Peña
- Verónica Zapata

---

## Objetivos

1. **Pipeline ETL de Big Data**
Implementar un pipeline robusto para la extracción, transformación y carga de datos meteorológicos y epidemiológicos utilizando Apache Spark en EMR.

2. **Análisis Predictivo con Machine Learning**
Desarrollar modelos predictivos usando SparkML para identificar correlaciones entre variables climáticas y casos de IRA.

3. **Infraestructura Serverless**
Crear APIs REST utilizando AWS Lambda y API Gateway para consultas en tiempo real de los datos procesados.

4. **Data Lake y Data Warehouse**
Establecer un data lake en S3 con arquitectura por capas (Raw, Trusted, Refined) y consultas SQL con Amazon Athena.

---

## Tecnologías Utilizadas

- **Amazon EMR** – Clúster de Apache Spark para procesamiento distribuido
- **Amazon S3** – Almacenamiento de datos en arquitectura de data lake
- **Amazon Athena** – Motor de consultas SQL serverless
- **AWS Lambda** – Funciones serverless para APIs
- **Amazon API Gateway** – Gestión de APIs REST
- **Amazon RDS (PostgreSQL)** – Base de datos relacional para metadatos
- **Apache Spark** – Framework de procesamiento distribuido
- **PySpark** – API de Python para Spark
- **SparkML** – Biblioteca de machine learning de Spark
- **SparkSQL** – Motor SQL de Spark
- **Open-Meteo API** – Fuente de datos meteorológicos
- **SIVIGILA** – Sistema de vigilancia epidemiológica de Colombia
- **Google Colab** – Entorno de desarrollo y orquestación

---

### Arquitectura del Proyecto

El proyecto implementa una arquitectura moderna de datos que incluye:

- **Ingesta:** Datos meteorológicos vía API y datos de IRA desde archivos CSV
- **Procesamiento:** EMR con Spark para ETL y análisis avanzado
- **Almacenamiento:** S3 como data lake con particionamiento por año/mes
- **Consultas:** Athena para análisis ad-hoc y Lambda para APIs REST
- **Visualización:** APIs que permiten consultas dinámicas por comuna y período