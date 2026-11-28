# Evidencias del Taller 2

**Equipo:** Sinergia4

Evidencias de ejecución, validación y resultados del equipo.

## 01. Git y CI/CD

<details>
<summary>Ver evidencias de aprobación y pruebas</summary>

### Aprobación del contrato

![PR contrato](01_pr_contrato_aprobado.jpeg)

### Checks del contrato

![Checks CI](02_pr_contrato_checks.jpeg.)

### Pruebas del pipeline

418 pruebas aprobadas, una omitida y 89 pruebas de Airflow aprobadas.

![Pruebas](11_make_test_verde.jpeg)

### Checks del código del equipo

![Checks código](25_pr_codigo_checks.jpeg)

### Aprobación y fusión del código

![PR código](26_pr_codigo_aprobado.jpeg)

</details>

## 02. Preparación del entorno

<details>
<summary>Ver evidencias de preparación</summary>

### Reinicio del entorno

![Reset dev](03_reset_dv.jpeg)

### Ejecución inicial del pipeline

![Airflow](04_airflow_prueba.jpeg)

### Parámetros de ejecución

![Parámetros](05_parametros_prueba.jpeg)

</details>

## 03. Antes de deduplicar

<details>
<summary>Ver evidencias antes de la corrección</summary>

### Reprocesamiento inicial

![Reprocesamiento](06_airflow_reproceso.jpeg)

### Validación de duplicados

![Duplicados](07_duplicados_antes.jpeg)

### Lotes de Bronze

![Bronze](08_antes_A3_lotes_bronze.jpeg)

### Comparación Silver y Gold

![Silver y Gold](09_antes_A4_silver_vs_gold.jpeg)

### Validación en Snowflake

![Snowflake](10_antes_snowflake.jpeg)

</details>

## 04. Después de deduplicar

<details>
<summary>Ver evidencias después de la corrección</summary>

### Ejecución del pipeline

![Airflow](12_airflow_despues.jpeg)

### Parámetros de ejecución

![Parámetros](13_parametros_despues.jpeg)

### Validación de hashes

![Hashes](14_hashes_despues.jpeg)

### Verificación de duplicados

![Sin duplicados](15_sin_duplicados.jpeg)

### Lotes de Bronze

![Bronze](16_bronze_tres_lotes.jpeg)

### Comparación Silver y Gold

![Silver y Gold](17_silver_gold_despues.jpeg)

### Validación en Snowflake

![Snowflake](18_snowflake_despues.jpeg)

</details>

## 05. Reprocesamiento

<details>
<summary>Ver evidencias del reprocesamiento</summary>

### Ejecución del pipeline

![Airflow](19_airflow_reproceso_final.jpeg)

### Parámetros de ejecución

![Parámetros](20_parametros_reproceso_final.jpeg)

### Validación de hashes

![Hashes](21_hashes_reproceso.jpeg)

### Lotes de Bronze

![Bronze](22_bronze_cuatro_lotes.jpeg)

### Comparación Silver y Gold

![Silver y Gold](23_silver_gold_reproceso.jpeg)

### Validación en Snowflake

![Snowflake](24_snowflake_reproceso.jpeg)

</details>

## Resumen de las pruebas de deduplicación

Pruebas de enero de 2024 con límite de 1000 registros.

| Indicador | Antes | Después | Reproceso |
|---|---:|---:|---:|
| Lotes de Bronze | 2 | 3 | 4 |
| Filas de Silver | 2000 | 1000 | 1000 |
| Hashes distintos | 1000 | 1000 | 1000 |
| Viajes en Gold de la casa | 8000 | 1000 | 1000 |
| Viajes en Snowflake | 8000 | 1000 | 1000 |

## 06. Ejecución final del pipeline

Pendiente.

## 07. Conciliación entre capas

Pendiente.

## 08. Costos de ejecución

Pendiente.

## 09. Resultados de negocio

Pendiente.



