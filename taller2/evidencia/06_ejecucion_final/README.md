# Evidencias de la ejecución final

## 1. Reinicio del entorno

Las seis tareas de reinicio finalizaron exitosamente.

![Reset final](27_reset_ejecucion_final.jpeg)

## 2. Ejecución completa de enero de 2024

Las cuatro tareas del pipeline finalizaron exitosamente.

Duración total: 10 minutos y 44 segundos.

![Airflow enero](28_airflow_enero.jpeg)

### Parámetros de ejecución

- Cómputo: glue_small.
- Mes: 2024-01.
- Límite: todos.
- Reprocesar: false.

![Parámetros enero](29_parametros_enero.jpeg)

## 3. Ejecución completa de febrero de 2024

Las cuatro tareas finalizaron exitosamente.

Duración total: 9 minutos y 12 segundos.

![Airflow febrero](30_airflow_febrero.jpeg)

### Parámetros de ejecución

- Cómputo: glue_medium.
- Mes: 2024-02.
- Límite: todos.
- Reprocesar: false.

![Parámetros febrero](31_parametros_febrero.jpeg)

## 4. Ejecuciones del pipeline

Historial de ejecuciones exitosas del pipeline_taxi.

![Ejecuciones](32_airflow_ejecuciones_anuales.jpeg)

## 5. Ejecuciones exitosas en AWS Glue

Se registraron 48 ejecuciones exitosas en AWS Glue, con una tasa de éxito del 100 %, sin ejecuciones fallidas ni canceladas.

![Ejecuciones exitosas de Glue](53_glue_job_exitoso.jpeg)

## 6. Apagado de servicios

Al finalizar el taller, se ejecutaron los comandos `make airflow-off` y `make airflow-local-down`.

Mediante `make estado`, se verificó que el warehouse de Snowflake se encontraba suspendido y que los últimos jobs de Glue finalizaron exitosamente.

También se confirmó que la instancia EC2 y el Code Editor de SageMaker se encontraban detenidos (`Stopped`). El servicio Docker local no estaba accesible.

![Apagado de servicios](54_apagado_servicios.jpeg)

![Verificación del apagado](55_verificacion_apagado.jpeg)

![SageMaker detenido](56_sagemaker_detenido.jpeg)
