# ConnectaTel — Análisis de Uso y Segmentación de Clientes

Repositorio del proyecto final de análisis de datos para **ConnectaTel** (operaciones en México y Colombia), enfocado en calidad de datos, detección de outliers (IQR), segmentación de clientes y reporte ejecutivo.

## Objetivo
Identificar patrones reales de uso móvil (llamadas, mensajes y minutos), evaluar valores atípicos sin perder señales válidas y construir segmentos accionables para decisiones comerciales y de retención.

## Datasets utilizados
- Base consolidada `user_profile` (4,000 usuarios) construida a partir de los archivos del proyecto (perfiles, planes y registros de uso).

## Etapas del análisis
1. Diagnóstico inicial y revisión de valores faltantes / estructurales (`city`, `churn_date`).
2. Análisis exploratorio de datos (EDA) y distribuciones.
3. Detección de outliers mediante IQR y decisión de conservarlos por corresponder a consumo real.
4. Segmentación con `np.select`: `grupo_uso` (`Bajo uso`, `Uso medio`, `Alto uso`) y `grupo_edad` (`Joven`, `Adulto`, `Adulto Mayor`).
5. Visualización con `countplot` y resumen ejecutivo para stakeholders.

## Hallazgos clave
- **Segmentos dominantes:** **Adulto** y **Uso medio** concentran el mayor volumen de la base.
- **Implicación comercial:** Conviene priorizar la retención del núcleo **Adulto / Uso medio**, crear opciones escalonadas para **Alto uso** y activar campañas de valor para **Bajo uso**.

## Cómo ejecutar el notebook
1. Abre `S7 Version-Estudiante-Final-Project-ConnectaTel.ipynb` en **Google Colab** o Jupyter Notebook.
2. Ejecuta las celdas en orden (**Run all** / de arriba hacia abajo) para mantener `user_profile` y las columnas segmentadas en memoria.
3. Requiere Python 3 con `pandas`, `numpy`, `matplotlib` y `seaborn`.
