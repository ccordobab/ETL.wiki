# Manual de Implementación

Este manual describe el proceso completo de implementación del pipeline de datos para análisis de IRA en Bucaramanga. Se divide en múltiples etapas que abarcan desde la configuración inicial hasta el despliegue de APIs serverless, utilizando servicios de AWS como EMR, S3, Lambda, Athena y RDS.

## 1. Configuración del Entorno de Desarrollo

### 1.1 Preparación de Google Colab
Se configuró Google Colab como entorno de orquestación principal, instalando las librerías necesarias para interactuar con AWS:
```bash
!pip install --quiet awscli boto3 pandas requests psycopg2-binary
```

### 1.2 Configuración de credenciales AWS
Se establecieron las credenciales de AWS utilizando variables de entorno en Colab, incluyendo access key, secret key, session token y región por defecto (us-east-1).

### 1.3 Montaje de Google Drive
Se conectó Google Drive para acceder a los archivos CSV de datos IRA de SIVIGILA, permitiendo la ingesta automática desde el entorno de Colab.

## 2. Configuración de Infraestructura S3

### 2.1 Creación de buckets S3
Se estableció una arquitectura de data lake con los siguientes buckets:
- **Raw**: `eafit-st0263-bucaramanga-project-raw` para datos sin procesar
- **Trusted**: `eafit-st0263-bucaramanga-project-trusted` para datos limpios
- **Refined**: `eafit-st0263-bucaramanga-project-refined` para datos analíticos
- **Scripts**: `eafit-st0263-bucaramanga-project-emr-scripts` para código PySpark
- **Logs**: `eafit-st0263-bucaramanga-project-emr-logs` para logs de EMR

### 2.2 Ingesta de datos
Se implementaron procesos automáticos para:
- **Datos meteorológicos**: Descarga desde Open-Meteo API con parámetros de Bucaramanga
- **Datos IRA**: Filtrado y carga de archivos CSV desde Google Drive
- **Datos UPGD**: Simulación y carga a RDS PostgreSQL para enriquecimiento

## 3. Configuración de Base de Datos RDS

### 3.1 Instancia PostgreSQL
Se creó una instancia RDS PostgreSQL (`proyecto3-postgres-db`) para almacenar metadatos de unidades primarias generadoras de datos (UPGD).

### 3.2 Carga de datos de referencia
Se populó la tabla `upgd_info` con datos simulados que incluyen:
- Nombre de UPGD
- Comuna asignada
- Tipo de institución (Hospital, Centro de Salud, etc.)
- Capacidad de atención diaria

## 4. Desarrollo de Scripts PySpark

### 4.1 Script ETL (`etl_job_bga.py`)
Se desarrolló un script parametrizable que realiza:
- Lectura de datos JSON meteorológicos desde S3
- Procesamiento de datos CSV de IRA con joins a UPGD
- Transformaciones y limpieza de datos
- Particionamiento por año/mes en capa Trusted

### 4.2 Script de Análisis (`analysis_job_bga.py`)
Se implementó análisis avanzado que incluye:
- **SparkSQL**: Agregaciones por tipo de UPGD y período temporal
- **SparkML**: Modelo de regresión lineal para predicción de casos IRA
- **Correlaciones**: Análisis estadístico entre variables climáticas y casos
- Almacenamiento de resultados en capa Refined

### 4.3 Script de Bootstrap
Se creó `install_libs.sh` para instalar dependencias Python en nodos EMR:
```bash
sudo python3 -m pip install --upgrade pip
sudo python3 -m pip install numpy pandas boto3
```

## 5. Orquestación y Lanzamiento EMR

### 5.1 Configuración del clúster
Se configuró un clúster EMR con:
- **Release**: emr-7.3.0
- **Aplicaciones**: Spark
- **Instancias**: 1 Master m5.xlarge, 1 Core m5.xlarge, 1 Task m5.xlarge
- **Terminación automática**: Después de completar todos los pasos

### 5.2 Sondeo y monitoreo
Se implementó un sistema de sondeo desde Colab que:
- Monitorea el estado del clúster EMR cada 60 segundos
- Espera la finalización exitosa de los pasos de Spark
- Ejecuta DDL de Athena automáticamente al completar EMR

## 6. Configuración de Amazon Athena

### 6.1 Creación de base de datos
Se estableció la base de datos `eafit_st0263_bucaramanga_db` en Athena para consultas SQL.

### 6.2 Definición de tablas externas
Se crearon tablas externas que apuntan a los datos en S3 Refined:
- `monthly_weather_ira_summary`: Resúmenes mensuales
- `sparkml_ira_predictions`: Predicciones del modelo ML
- `ira_analysis_by_comuna`: Análisis por comuna
- `sparksql_upgd_type_monthly_summary`: Agregaciones por tipo UPGD

## 7. Implementación de APIs Serverless

### 7.1 Función Lambda
Se desarrolló `lambda_athena_query_handler.py` que:
- Recibe parámetros `year` y `comuna` vía query string
- Ejecuta consultas Athena dinámicamente
- Retorna resultados en formato JSON con CORS habilitado

### 7.2 API Gateway
Se configuró un endpoint REST:
- **URL**: `https://of45m6n2m7.execute-api.us-east-1.amazonaws.com/dev/irastats`
- **Método**: GET
- **Parámetros**: `?year=2018&comuna=Comuna%201`
- **Integración**: AWS_PROXY con Lambda

### 7.3 Permisos y seguridad
Se configuraron permisos IAM para:
- Lambda acceso a Athena y S3
- API Gateway invocación de Lambda
- EMR acceso a S3 y creación de logs

## 8. Verificación y Pruebas

### 8.1 Validación de pipeline ETL
Se verificó que los datos fluyan correctamente:
- Raw → Trusted: Join exitoso de datos meteorológicos e IRA
- Trusted → Refined: Análisis y predicciones generadas correctamente

### 8.2 Pruebas de API
Se validó el funcionamiento del endpoint REST:
```bash
curl "https://of45m6n2m7.execute-api.us-east-1.amazonaws.com/dev/irastats?year=2018&comuna=Comuna%201"
```

### 8.3 Consultas Athena
Se ejecutaron consultas SQL directas para validar:
- Conteo de registros en tablas
- Integridad de datos después del procesamiento
- Funcionamiento de predicciones ML

## 9. Monitoreo y Logging

### 9.1 Logs de EMR
Los logs del clúster se almacenan en:
`s3://eafit-st0263-bucaramanga-project-emr-logs/elasticmapreduce/`

### 9.2 Logs de Lambda
Se configuró CloudWatch Logs para monitorear:
- Ejecución de consultas Athena
- Errores de validación de parámetros
- Tiempo de respuesta de APIs

### 9.3 Métricas de rendimiento
Se estableció monitoreo de:
- Tiempo de ejecución de jobs EMR
- Latencia de consultas Athena
- Uso de recursos en Lambda