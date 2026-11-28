
# Evidencias después de deduplicar

## 1. Ejecución del pipeline

Las cuatro tareas finalizaron exitosamente.

![Airflow](12_airflow_despues.jpeg)

## 2. Parámetros de ejecución

- Cómputo: glue_small.
- Mes: 2024-01.
- Límite: 1000.
- Reprocesar: true.
- Duración: 6 minutos y 59 segundos.

![Parámetros](13_parametros_despues.jpeg)

## 3. Validación de hashes

1000 filas y 1000 hashes distintos en Silver.

![Hashes](14_hashes_despues.jpeg)

## 4. Verificación de duplicados

La consulta de hashes repetidos no devuelve resultados.

![Sin duplicados](15_sin_duplicados.jpeg)

## 5. Lotes de Bronze

Tres lotes de 1000 registros cada uno.

![Bronze](16_bronze_tres_lotes.jpeg)

## 6. Comparación de Silver y Gold

1000 filas en Silver y 1000 viajes en Gold de la casa.

![Silver y Gold](17_silver_gold_despues.jpeg)

## 7. Validación en Snowflake

1000 viajes distribuidos en 304 filas agrupadas.

![Snowflake](18_snowflake_despues.jpeg)
