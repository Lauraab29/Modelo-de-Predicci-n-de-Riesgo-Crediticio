# Modelo de Predicción de Riesgo Crediticio
Este notebook en Python implementa un flujo completo de análisis de datos para analizar y predecir el riesgo crediticio de clientes. Se utilizan modelos de clasificación, regresión y clustering, incluyendo Regresión Logística con SMOTE para balanceo de clases y KMeans para segmentación. El proyecto fue desarrollado como trabajo final de una formación en Ciencia de Datos, e incluye limpieza de datos, ingeniería de características y evaluación de modelos.

# Objetivos del proyecto
- Predecir el riesgo crediticio (Risk) mediante clasificación.
- Estimar el monto de crédito (Credit amount) con regresión lineal.
- Segmentar clientes según Age, Duration y Credit amount usando KMeans.
- Aplicar análisis exploratorio, transformación y limpieza de datos.
- Evaluar modelos con métricas como matriz de confusión, classification_report, r², y coeficiente de silueta.

# Dataset utilizado
Archivo: credit_data.xlsx, con 1000 registros y las siguientes variables:
- Edad, sexo, tipo de trabajo.
- Estado de cuentas (ahorros y corriente).
- Monto y duración del crédito.
- Propósito del crédito.
- Riesgo crediticio (good o bad).

# Tecnologías
- Python (Jupyter Notebook)
- Pandas, NumPy
- Scikit-learn, Imbalanced-learn
- Seaborn, Matplotlib
- Yellowbrick (para visualización de KMeans)

# Análisis exploratorio
- Visualizaciones: distribuciones, diagramas de caja, conteos por clase y heatmaps.
- Análisis de correlaciones y relaciones con la variable objetivo.
- Identificación y tratamiento de valores nulos.

# Limpieza de datos
- Imputación de valores nulos en Saving accounts.
- Eliminación de Checking account por alto porcentaje de datos faltantes.
- Codificación de variables categóricas y escalado de variables numéricas.

# Modelos implementados
- Clasificación: Regresión Logística para predecir Risk, con y sin SMOTE. El balanceo de clases mejoró el recall de la clase "bad" de 0.17 a 0.57.
- Regresión: Regresión lineal para predecir Credit amount, obteniendo un r² ≈ 36%, con Duration como principal variable explicativa.
- Segmentación: Modelo de KMeans usando Age, Credit amount y Duration. Se identificaron 3 clusters bien definidos, con un coeficiente de silueta de 0.40.

# Conclusiones
Este proyecto demuestra cómo aplicar herramientas de ciencia de datos en un contexto financiero real. Desde la limpieza hasta la evaluación, se construyeron modelos interpretables y funcionales. A pesar del desbalance de clases y ciertas limitaciones en los datos, se logró una predicción razonable del riesgo, una estimación útil del monto de crédito y una segmentación coherente de los clientes.
