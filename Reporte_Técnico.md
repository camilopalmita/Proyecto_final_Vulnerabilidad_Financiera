# Reporte Técnico: Índice de Vulnerabilidad Financiera

**Metodología CRISP-DM y Modelado Predictivo**

## 1. Comprensión del Negocio

El objetivo central fue desarrollar una herramienta de triaje financiero capaz de identificar hogares en situación de insolvencia latente, utilizando microdatos de la ENIGH y el entorno económico del DENUE. La falta de etiquetas de "default" crediticio preventivas en la fuente original exigió una estrategia de etiquetado no supervisado para convertir un problema descriptivo en uno predictivo, optimizando los recursos de auditoría de riesgo.

## 2. Comprensión de los Datos

Se consolidó una base de datos maestra que integra:

* **ENIGH:** Variables de flujo (ingresos y gastos) a nivel hogar.
* **DENUE:** Indicadores de geointeligencia financiera (proximidad a centros de crédito formal vs. informal).

## 3. Preparación de los Datos

Se aplicó ingeniería de características (*feature engineering*) para crear variables sintéticas de estrés financiero. Los ratios clave, como el **Margen de Liquidez** y el **Ratio Gasto-Ingreso**, resultaron ser predictores más robustos que los valores nominales crudos. Se realizó una limpieza de *outliers* y se aplicó un escalado estándar (`StandardScaler`) para preparar el espacio vectorial.

## 4. Modelado

### 4.1 Etiquetado mediante K-Means

Ante la ausencia de etiquetas de morosidad, se ejecutó un clúster jerárquico (*k=4*). El Clúster 3 fue validado estadísticamente como "Vulnerabilidad Crítica" (debido a su desproporción entre ingreso corriente y deuda), sirviendo como la variable objetivo (*target = 1*) para el modelo supervisado.

### 4.2 Clasificación Iterativa (XGBoost)

Se seleccionó un ensamble de árboles de decisión (`XGBoost`) por su capacidad para manejar relaciones no lineales y su alta interpretabilidad mediante métricas de ganancia (*Gain*). El entrenamiento se realizó de forma iterativa para observar el comportamiento del algoritmo frente al desbalance natural de los datos.

## 5. Evaluación

La validación técnica del modelo requirió abandonar las métricas tradicionales de éxito y adoptar un enfoque orientado a la captura de riesgo en escenarios de desbalance extremo (donde la clase minoritaria representaba menos del 1% de la muestra).

### 5.1 Desempeño de Modelos Base (*Baselines*)

Durante las primeras pruebas con XGBoost utilizando hiperparámetros estándar, el modelo presentó el fenómeno de la "Paradoja de la Precisión":

* **Accuracy (Exactitud):** Alcanzó niveles superiores al **99%**.
* **Recall (Sensibilidad - Clase 1):** Resultó cercano a **0.01**.
Al predecir que "ningún hogar es vulnerable", el modelo base logró un *Accuracy* casi perfecto estadísticamente, pero con nula utilidad de negocio, siendo incapaz de detectar los verdaderos positivos.

### 5.2 Implementación Estratégica de SMOTE

Para solucionar la ceguera del modelo ante la clase minoritaria, se introdujo la técnica de sobremuestreo sintético (`SMOTE`).

* **Decisión Metodológica:** `SMOTE` se aplicó **estrictamente después** de la división de datos (*train-test split*) y **únicamente sobre el conjunto de entrenamiento**. Esto fue crucial para evitar el *data leakage* (filtración de datos) y garantizar que la evaluación final se realizara sobre datos reales y no sintéticos.

### 5.3 Métricas del Modelo Optimizado

Tras el reentrenamiento con el conjunto balanceado por `SMOTE` y la optimización de umbrales en XGBoost, las métricas de evaluación reflejaron un comportamiento útil para el triaje:

* **Recall (Clase 1):** Incrementó a **0.29 - 0.38** (dependiendo del umbral de calibración). El modelo finalmente adquirió la capacidad de detectar una porción significativa de la vulnerabilidad real.
* **Precision (Clase 1):** Se estabilizó en **0.04**. Aunque existe una alta tasa de falsos positivos, en el contexto de riesgo crediticio es preferible auditar hogares sanos que omitir hogares en default inminente.
* **F1-Score:** **0.06**, reflejando el balance técnico de la penalización entre precisión y sensibilidad en este entorno específico.

### 5.4 Análisis de Deciles y Captura de Riesgo

Para traducir las métricas estadísticas a valor de negocio, el desempeño del modelo XGBoost final se evaluó mediante un análisis de deciles (ordenando las probabilidades de mayor a menor):

* **Poder de Captura:** El **50%** de los casos de vulnerabilidad detectados se concentran exclusivamente en el **Top 20%** de los deciles de riesgo (Deciles 8 y 9).
* **Lift:** El decil 9 presentó un levantamiento predictivo significativamente superior a la selección aleatoria, validando el uso del *score* de probabilidad generado por el ensamble.

### 5.5 Importancia de Variables (Interpretación)

El análisis de *Feature Importance* (estandarizado en una escala de 0 a 100) garantizó la explicabilidad (*Explainable AI*) de las predicciones:

| Variable | Importancia Relativa |
| --- | --- |
| **Ingreso Mensual** | 100 |
| **Margen de Liquidez** | 25 |
| **Bancos Cercanos** | 23 |
| **Casas de Empeño** | 22 |
| **Gasto Mensual** | 21 |

## 6. Conclusiones y Despliegue

El proyecto culmina con un modelo validado metodológicamente que supera el reto del desbalance extremo sin comprometer la integridad de la validación cruzada. Se concluye que la vulnerabilidad no es un factor demográfico estático, sino un desajuste dinámico de liquidez influenciado por el entorno crediticio informal.

Se recomienda su integración operativa como un "filtro inteligente" de originación. Los solicitantes clasificados en los Deciles 8 y 9 deberán desviarse a un proceso de auditoría manual selectiva, logrando una **optimización operativa del 80%** en comparación con esquemas de revisión masiva, permitiendo a la institución intervenir proactivamente en la salud financiera de su cartera.
