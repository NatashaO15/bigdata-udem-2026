
# Evidencias antes de deduplicar

## 1. Reprocesamiento inicial

![Reprocesamiento](06_airflow_reproceso.jpeg)

## 2. Validación de duplicados

Se obtuvieron 2000 filas y 1000 hashes distintos.

![Duplicados](07_duplicados_antes.jpeg)

## 3. Lotes de Bronze

Dos lotes de 1000 registros cada uno.

![Bronze](08_antes_A3_lotes_bronze.jpeg)

## 4. Comparación de Silver y Gold

2000 filas en Silver y 8000 viajes en Gold.

![Silver y Gold](09_antes_A4_silver_vs_gold.jpeg)

## 5. Validación en Snowflake

8000 viajes distribuidos en 304 filas agrupadas.

![Snowflake](10_antes_snowflake.jpeg)
