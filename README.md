# Proyecto: Índice de Vulnerabilidad Financiera (IVF)

Integrantes del equipo Diego Segón Mora y Camilo Palma Sánchez


## Descargar CSVs de https://drive.google.com/drive/folders/1I0H84zZrumrTCmNX675JxL8aZq9R0Nj-?usp=drive_link ##

## Liga a la presentación https://docs.google.com/presentation/d/1xb1NGJreZOjYFLEiVc7tx-F11TCtwyC6UqVNQrYSL3Q/edit?usp=sharing ##


## Descripción
Este repositorio contiene el pipeline completo de ciencia de datos para identificar hogares en situación de insolvencia financiera crítica. El proyecto parte de un análisis de segmentación no supervisado para etiquetar casos de riesgo y culmina en un modelo de clasificación supervisado optimizado para la detección de vulnerabilidad.

## Metodología
El proceso se estructuró en 5 fases siguiendo la metodología CRISP-DM:

1. **Comprensión de Datos:** Consolidación de variables financieras y geográficas.
2. **Preparación:** Limpieza y normalización de datos (StandardScaler).
3. **Modelado No Supervisado (K-Means):** Debido a la ausencia de etiquetas de morosidad, se utilizó K-Means para segmentar a los hogares. Se aisló el clúster con alta desproporción entre gastos e ingresos, etiquetándolo orgánicamente como `Target = 1` (Insolvencia Crítica).
4. **Modelado Supervisado (XGBoost):**
   - Implementación de XGBoost optimizado mediante `gain` para mejorar la pureza de los nodos.
   - Manejo de desbalanceo extremo (ratio 1:100) mediante **SMOTE** (Synthetic Minority Over-sampling Technique).
5. **Evaluación:** Análisis de deciles para la priorización de auditoría (triaje financiero).

## Requisitos de Datos
Para ejecutar el pipeline, es necesario descargar los datasets fuente en formato CSV:
- **ENIGH:** Tablas de concentración de ingresos y gastos.
- **DENUE:** Tablas de comercios y servicios (bancos, casas de empeño, etc.).

*Nota: Asegúrese de colocar los archivos en la carpeta `/data/raw/` antes de ejecutar los notebooks.*

## Resultados Clave
- **Efectividad del Filtrado:** El modelo logra capturar el 50% de la cartera vulnerable analizando únicamente el 20% de los datos (Deciles 8 y 9).
- **Explicabilidad:** Identificación de los "Drivers de Riesgo" clave (Ingreso Mensual, Margen de Liquidez y Entorno de Crédito Informal).

## Tecnologías Utilizadas
- **Lenguaje:** Python 3.13
- **Librerías principales:** - `pandas`, `numpy` (Manipulación de datos)
    - `scikit-learn` (K-Means, Escalado)
    - `xgboost` (Clasificación)
    - `imblearn` (SMOTE)
    - `matplotlib` (Visualización)
