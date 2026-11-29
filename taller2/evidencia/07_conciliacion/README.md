# Evidencias de conciliación entre capas

## 1. Descartes de enero de 2024

![Descartes](33_descartes_enero.jpeg)

## 2. Validación de clima y zonas

![Clima y zonas](34_validacion_clima_zonas.jpeg)

## 3. Conciliación Silver y Gold de enero

![Silver y Gold](35_conciliacion_silver_gold_ener.jpeg)

## 4. Conciliación anual en Athena

![Conciliación Athena](36_conciliacion_athena_anual.jpeg)

## 5. Resultados anuales en Snowflake

![Conciliación Snowflake](37_conciliacion_snowflake_anual.jpeg)

## 6. Tabla de control

![Watermark](38_tabla_control_watermark.jpeg)


## 7. Validación del grano de la tabla del equipo

La consulta no devuelve resultados, lo que confirma
que no existen combinaciones repetidas de fecha,
zona de recogida y empresa en la tabla de Snowflake.

![Validación del grano](46_validacion_grano_snowflake.jpeg)

## 8. Conciliación detallada de los 12 meses

El archivo contiene los resultados mensuales y anuales de la conciliación en Athena, incluyendo el desglose de descartes por regla de calidad.

[Consultar resultados de conciliación anual](conciliacion_athena_12_meses.csv).
