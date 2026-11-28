
# Evidencias del reprocesamiento

## 1. Ejecución del pipeline

Las cuatro tareas finalizaron exitosamente.

![Airflow](19_airflow_reproceso_final.jpeg)

## 2. Parámetros de ejecución

- Cómputo: glue_small.
- Mes: 2024-01.
- Límite: 1000.
- Reprocesar: true.
- Duración: 7 minutos y 13 segundos.

![Parámetros](20_parametros_reproceso_final.jpeg)

## 3. Validación de hashes

Silver mantiene 1000 filas y 1000 hashes distintos.

![Hashes](21_hashes_reproceso.jpeg)

## 4. Lotes de Bronze

Bronze acumula cuatro lotes de 1000 registros.

![Bronze](22_bronze_cuatro_lotes.jpeg)

## 5. Comparación de Silver y Gold

Se mantienen 1000 filas en Silver y 1000 viajes en Gold de la casa.

![Silver y Gold](23_silver_gold_reproceso.jpeg)

## 6. Validación en Snowflake

Se mantienen 1000 viajes y 304 filas agrupadas.

![Snowflake](24_snowflake_reproceso.jpeg)
