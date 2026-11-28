# Evidencias del Taller 2

Capturas y evidencias de ejecución, validación y resultados del equipo Sinergia4.

## 1. Aprobación del Pull Request del contrato

Evidencia de la revisión, aprobación y fusión del contrato a la rama main.

![PR aprobado](01_pr_contrato_aprobado.jpeg)

## 2. Validación de los cinco checks del CI

Evidencia de la ejecución exitosa de los cinco checks del Pull Request del contrato.

![Checks CI](02_pr_contrato_checks.jpeg.)

## 3. Reinicio del entorno

Ejecución exitosa de las seis tareas de reinicio del entorno.

![Reinicio del entorno](03_reset_dv.jpeg)

## 4. Ejecución inicial del pipeline

Las cuatro tareas del pipeline_taxi finalizaron exitosamente.

![Ejecución inicial](04_airflow_prueba.jpeg)

## 5. Parámetros de la ejecución inicial

- Cómputo: glue_small.
- Mes: 2024-01.
- Límite: 1000.
- Reprocesar: false.
- Duración: 6 minutos y 11 segundos.

![Parámetros iniciales](05_parametros_prueba.jpeg)

## 6. Reprocesamiento del pipeline

Ejecución exitosa del mismo mes con reprocesar = true y un límite de 1000 registros. Duración: 7 minutos y 11 segundos.

![Reprocesamiento](06_airflow_reproceso.jpeg)

## 7. Duplicados antes de la corrección

La consulta en Athena muestra 2000 filas y 1000 hashes distintos.

![Duplicados antes](07_duplicados_antes.jpeg)

## 8. Lotes de Bronze

Se observan dos lotes de ingesta de 1000 registros cada uno.

![Lotes Bronze](08_antes_A3_lotes_bronze.jpeg)

## 9. Comparación de Silver y Gold antes de deduplicar

En Athena se obtuvieron 2000 filas en Silver y 8000 viajes en Gold.

![Silver y Gold antes](09_silver_gold_antes.jpeg)

## 10. Validación en Snowflake antes de deduplicar

Se obtuvieron 304 filas agrupadas y una suma de 8000 viajes.

![Snowflake antes](10_snowflake_antes.jpeg)

## 11. Pruebas del pipeline

Se obtuvieron 418 pruebas exitosas, una omitida y 89 pruebas de Airflow exitosas.

![Pruebas pytest](11_pruebas_pytest.jpeg)
