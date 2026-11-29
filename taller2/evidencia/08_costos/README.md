# Evidencias de costos y dimensionamiento

| Recurso | Fuente | Consumo | Costo |
|---|---|---|---|
| Glue Small (2 workers) | Historial de Glue | 45 corridas, 3,911 DPU-h | USD 1,72 |
| Glue Medium (4 workers) | Historial de Glue | 3 corridas, 0,498 DPU-h | USD 0,22 |
| Athena | Historial de consultas | 84 consultas, 6,58 GB | USD 0,03 |
| S3 | Cost Explorer | Almacenamiento y lecturas | USD 0,02 |
| Airflow de dev (Code Editor, SageMaker) | Cost Explorer | Día de trabajo | USD 0,72 |
| Airflow de prod (VM EC2) | Cost Explorer | Encendida por el Deploy y apagada | USD 0,17 |
| Otros (Secrets Manager, VPC) | Cost Explorer | Cargos fijos | USD 0,05 |
| *Total AWS* | | | *≈ USD 2,93* |
| Snowflake (X-Small) | WAREHOUSE_METERING_HISTORY | Consumo acumulado del 18 al 28 de noviembre | 3,2534 créditos |

## 1. Duración de las ejecuciones mensuales

![Duración anual](39_duracion_pipeline_anual.jpeg)

## 2. Comparación de configuraciones de cómputo

![Comparación](40_comparacion_computo.jpeg)

## 3. Créditos consumidos en Snowflake

El warehouse BIGDATA_WH registró un consumo total
de 2,7470 créditos el 28 de noviembre de 2026
hasta el momento de la consulta.

![Créditos Snowflake](41_creditos_snowflake.jpeg)

## 4. Tiempos efectivos y costos de AWS Glue

Se registraron 48 corridas de Glue, con un tiempo
acumulado de 124,8 minutos y un consumo de 4,409 DPU-h.

El costo reportado fue de USD 1,94.

![Costos AWS Glue](47_costos_aws_glue.jpeg)

## 5. Resumen de costos del taller

El costo estimado de AWS fue de USD 2,93, incluyendo Glue, Athena, almacenamiento e infraestructura.

![Resumen de costos](49_resumen_costos_totales.jpeg)

## 6. Costos por servicio de AWS

![Costos por servicio](50_costos_aws_por_servicio.jpeg)

![AWS Cost Explorer](51_aws_cost_explorer.jpeg)

## 7. Costos de Athena

Se realizaron 84 consultas, de las cuales 79 fueron exitosas, con 6,58 GB de datos analizados y un costo estimado de USD 0,0347.

![Costos Athena](52_costos_athena.jpeg)
