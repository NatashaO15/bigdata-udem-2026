# Informe del Taller 2

**Equipo:** Natasha Orozco, Miguel Ángel Vélez, Xiomy Baquero y Juan Carlos Monterrosa

## 1. Pregunta de negocio e hipótesis (Respuesta)

**Pregunta de negocio:** ¿La lluvia cambia la concentración del mercado entre Uber y Lyft por zona en Nueva York durante 2024?

**Hipótesis:** Con lluvia fuerte, la participación de Uber aumenta al menos un punto porcentual y aumentan las zonas donde supera el 70 % de los viajes.

**Respuesta:** Se analizaron 239.321.529 viajes. La participación de Uber disminuyó del 75,04 % al 74,14 % con lluvia fuerte (−0,91 puntos porcentuales), y las zonas donde supera el 70 % pasaron de 244 a 237. Los resultados contradicen la hipótesis, aunque Uber mantiene su predominio independientemente del nivel de lluvia. Se identifica una asociación, no una relación causal.

Consultas y resultados en respuesta.sql.

## 2. Conciliación entre capas

Se validaron los 12 meses de 2024, obteniendo una diferencia de cero entre las capas.

| Capa | Total |
|---|---:|
| Bronze | 239.470.448 |
| Descartes | 148.919 |
| Silver | 239.321.529 |
| Viajes en Gold | 239.321.529 |
| Viajes en Snowflake | 239.321.529 |

Los resultados confirman que no hubo pérdida de viajes válidos ni duplicación durante el procesamiento. Snowflake contiene 188.810 filas agrupadas por fecha, zona y empresa, sin combinaciones repetidas.

El detalle mensual y las consultas de validación se encuentran en [conciliacion.sql](conciliacion.sql).

## 3. Costos de ejecución

| Recurso | Costo estimado |
|---|---:|
| Glue Small (2 workers) | USD 1,72 |
| Glue Medium (4 workers) | USD 0,22 |
| Athena | USD 0,03 |
| S3 | USD 0,02 |
| Airflow (SageMaker y EC2) | USD 0,89 |
| Otros servicios | USD 0,05 |
| **Total AWS estimado** | **USD 2,93** |
| **Cargo adicional efectivo al momento de la consulta** | **USD 0,00** |
| Snowflake (X-Small) | 3,2534 créditos acumulados |

El costo de Glue (USD 1,94) se obtuvo del historial de 48 corridas, con 124,8 minutos de ejecución y un consumo de 4,409 DPU-h. Los créditos de Snowflake corresponden al consumo acumulado desde el 18 de noviembre hasta la consulta del 28 de noviembre.

El procesamiento de los 12 meses tardó 2 horas, 5 minutos y 34 segundos. Con `glue_small`, el promedio mensual fue de 10 minutos y 35 segundos, mientras que febrero con `glue_medium` tardó 9 minutos y 12 segundos.

**Configuración recomendada:** `glue_small`, por su menor costo. Duplicar los workers no redujo el tiempo a la mitad; la reducción observada fue del 13 %, comparando meses diferentes.

**Nota:** Los costos de AWS son provisionales debido al retraso en la actualización de Cost Explorer y a la diferencia horaria UTC. El consumo registrado fue cubierto por los créditos gratuitos, sin generar cargos adicionales hasta el momento de la consulta. Se excluyeron los costos fijos del 26 y 27 de noviembre por no corresponder a la ejecución del taller.

[Evidencias de costos](evidencia/08_costos/).

## 4. Calidad de los datos

### 4.1. Función de deduplicación

La función `deduplicar` identifica registros repetidos mediante `_hash_fila` y conserva el registro de la ingesta más reciente. Se aplica después de la limpieza en las tres tablas Silver para evitar que los cruces multipliquen los viajes.

### 4.2. Validación antes y después

Se realizaron pruebas en enero de 2024 con `limite = 1000` para comprobar el funcionamiento de la deduplicación.

| Indicador | Antes | Después |
|---|---:|---:|
| Filas en Silver | 2.000 | 1.000 |
| Hashes distintos | 1.000 | 1.000 |
| Viajes en Gold de la casa | 8.000 | 1.000 |
| Viajes en Snowflake | 8.000 | 1.000 |

**Consulta en Athena: validación de hashes**

```sql
SELECT COUNT(*) AS filas,
       COUNT(DISTINCT _hash_fila) AS hashes_distintos
FROM bigdata_lake.dev_silver_fhvhv
WHERE mes = '2024-01';
```

**Consulta en Athena: comparación Silver y Gold**

```sql
SELECT (SELECT COUNT(*)
        FROM bigdata_lake.dev_silver_fhvhv
        WHERE mes = '2024-01') AS filas_silver,
       (SELECT SUM(viajes)
        FROM bigdata_lake.dev_gold_tarifa_por_milla_barrio
        WHERE mes = '2024-01') AS viajes_gold;
```

**Consulta en Snowflake: validación de la tabla del equipo**

```sql
SELECT SUM(VIAJES) AS VIAJES_SNOWFLAKE,
       COUNT(*) AS FILAS
FROM BIGDATA.DEV.SINERGIA4_CONCENTRACION_LLUVIA;
```

Antes de deduplicar, los registros repetidos multiplicaban los viajes. Después de aplicar la función, las 1.000 filas de Silver coinciden con los 1.000 hashes distintos y los 1.000 viajes de Gold y Snowflake.

**Evidencias:**

- [Antes de deduplicar](evidencia/03_antes_deduplicar/).
- [Después de deduplicar](evidencia/04_despues_deduplicar/).


### 4.3. Reprocesamiento

Al reprocesar enero con `limite = 1000`, Bronze alcanzó cuatro lotes, mientras que Silver, Gold y Snowflake mantuvieron los 1.000 viajes. Esto demuestra la idempotencia del pipeline. [Evidencias de reprocesamiento](evidencia/05_reprocesamiento/).

### 4.4. Validación de viajes en Gold

Antes y después de deduplicar, la tabla mantuvo 304 filas agrupadas, pero la suma de viajes disminuyó de 8.000 a 1.000. Esto demuestra que contar las filas de Gold no permite detectar duplicados. Por ello, se compara `SUM(viajes)` con el número de filas de Silver.

[Evidencia antes](evidencia/03_antes_deduplicar/10_antes_snowflake.jpeg) y [evidencia después](evidencia/04_despues_deduplicar/18_snowflake_despues.jpeg).


### 4.5. Reglas de calidad y descartes

| Motivo de descarte | Enero |
|---|---:|
| Fecha nula | 0 |
| Ubicación nula | 0 |
| Distancia inválida | 4.946 |
| Tarifa inválida | 7.331 |
| Duración inválida | 1.630 |
| Fuera del mes | 0 |
| **Total** | **13.907** |

En todo 2024 se descartaron 148.919 registros: 55.214 por distancia, 74.818 por tarifa y 18.887 por duración; las reglas de fecha nula, ubicación nula y fuera del mes no detectaron nada, lo que indica que en esas columnas el dato venía bien. Octubre (23.076) y diciembre (40.483) tienen más descartes que el resto por la regla de tarifa (base_passenger_fare en 0 o negativa): 17.218 y 33.875 viajes. deduplicar no quitó filas en el año completo, porque bronze tiene un lote por mes y la fuente no trae repetidos. 
**Reglas propias de Gold:** Se asigna el nivel `sin_dato` cuando falta información climática y `Desconocido` cuando no se encuentra la zona en el lookup. Durante 2024 se registraron 0 días sin datos climáticos y 0 viajes con borough `Desconocido`.
[Desglose anual de descartes](evidencia/07_conciliacion/conciliacion_athena_12_meses.csv).

## 5. Evidencias

Las evidencias corresponden a las ejecuciones realizadas en las cuentas de AWS y Snowflake de la anfitriona del equipo. Incluyen las pruebas de calidad, el reprocesamiento, la conciliación, los costos y los resultados de negocio.

[Ver evidencias](evidencia/README.md)
