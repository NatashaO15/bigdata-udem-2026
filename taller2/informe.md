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

| Recurso | Consumo | Costo |
|---|---|---|
| Glue Small (2 workers) | 3,911 DPU-h | USD 1,72 |
| Glue Medium (4 workers) | 0,498 DPU-h | USD 0,22 |
| **Total AWS Glue** | **4,409 DPU-h** | **USD 1,94** |
| Snowflake (X-Small) | 3,2534 créditos | Cuenta de prueba |

Los 3,2534 créditos de Snowflake corresponden al consumo acumulado del warehouse BIGDATA_WH desde el 18 de noviembre de 2026 hasta la consulta realizada el 28 de noviembre. Este consumo puede incluir otras actividades del curso.

La ejecución de los 12 meses tardó 2 horas, 5 minutos y 34 segundos. Con `glue_small`, el promedio mensual fue de 10:35 minutos, mientras que febrero con `glue_medium` tardó 9:12 minutos.

**Configuración recomendada:** `glue_small`, debido a su menor costo y tiempo de ejecución adecuado. Duplicar los workers solo representó una reducción observada del 13 % en el tiempo, aunque la comparación corresponde a meses diferentes.

[Evidencias de costos](evidencia/08_costos/).

## 4. Calidad de los datos

### 4.1. Función de deduplicación

La función `deduplicar` identifica registros repetidos mediante `_hash_fila` y conserva el registro de la ingesta más reciente. Se aplica después de la limpieza en las tres tablas Silver para evitar que los cruces multipliquen los viajes.

### 4.2. Validación antes y después

| Indicador | Antes | Después |
|---|---:|---:|
| Filas en Silver | 2.000 | 1.000 |
| Hashes distintos | 1.000 | 1.000 |
| Viajes en Gold | 8.000 | 1.000 |
| Viajes en Snowflake | 8.000 | 1.000 |

La deduplicación corrigió la multiplicación de viajes durante el procesamiento.

**Consulta en Athena:**

```sql
SELECT COUNT(*) AS filas,
       COUNT(DISTINCT _hash_fila) AS hashes_distintos
FROM bigdata_lake.dev_silver_fhvhv
WHERE mes = '2024-01';
```

**Consulta en Snowflake:**

```sql
SELECT SUM(VIAJES) AS VIAJES_SNOWFLAKE,
       COUNT(*) AS FILAS
FROM BIGDATA.DEV.SINERGIA4_CONCENTRACION_LLUVIA;
```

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

En todo 2024 se descartaron 148.919 registros: 55.214 por distancia, 74.818 por tarifa y 18.887 por duración; las reglas de fecha nula, ubicación nula y fuera del mes no detectaron nada, lo que indica que en esas columnas el dato venía bien. Octubre (23.076) y diciembre (40.483) tienen más descartes que el resto por la regla de tarifa (base_passenger_fare en 0 o negativa): 17.218 y 33.875 viajes. deduplicar no quitó filas en el año completo, porque bronze tiene un lote por mes y la fuente no trae repetidos. El detalle de la validación se encuentra en [conciliacion.sql](conciliacion.sql).

## 5. Evidencias

Las evidencias corresponden a las ejecuciones realizadas en las cuentas de AWS y Snowflake de la anfitriona del equipo. Incluyen las pruebas de calidad, el reprocesamiento, la conciliación, los costos y los resultados de negocio.

[Ver evidencias](evidencia/README.md)
