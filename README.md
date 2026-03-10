# Telecom-X-Latam-Parte-2
Predicción de Evasión de Clientes (Churn): Telecom X - Parte 2
Este repositorio contiene la segunda fase del proyecto estratégico para Telecom X. Tras haber consolidado los datos mediante un pipeline ETL, en esta etapa se desarrolla un modelo de aprendizaje automático (Machine Learning) diseñado para predecir la probabilidad de abandono de los clientes, permitiendo la implementación de estrategias de retención proactivas.

Objetivo del Proyecto
Desarrollar un modelo predictivo de clasificación binaria que identifique patrones de comportamiento asociados a la evasión de clientes. El análisis se centra en responder:

¿Qué perfiles de clientes presentan mayor riesgo de fuga?

¿Cuáles son las variables que más influyen en la decisión de cancelar el servicio?

¿Cómo puede la empresa anticiparse para reducir la tasa de abandono?

Metodología Científica
El flujo de trabajo implementado en el cuaderno sigue las mejores prácticas de la Ciencia de Datos:

1. Preparación y Preprocesamiento
Ingesta de Datos: Carga del dataset datos_tratados.csv generado en la fase previa.

Feature Selection: Eliminación de variables irrelevantes para el modelo (como customerID).

Codificación: Aplicación de técnicas de One-Hot Encoding y Label Encoding para transformar variables categóricas en formatos numéricos procesables.

Análisis de Balanceo: Evaluación de la proporción de la clase objetivo (Churn) para evitar sesgos en el entrenamiento.

2. Análisis Dirigido y Correlación
Se realizó un estudio de correlación estadística para identificar la fuerza de la relación entre los servicios contratados (Fibra óptica, Telefonía, etc.), los costos financieros y la variable de evasión.

3. Modelado Predictivo
Algoritmo: Utilización de Random Forest Classifier por su alta precisión y capacidad para explicar la importancia de las características.

División de Datos: Segmentación del dataset en conjuntos de entrenamiento (Train) y prueba (Test) para validar la capacidad de generalización del modelo.

4. Evaluación de Métricas
El desempeño del modelo se evaluó mediante:

Matriz de Confusión: Para cuantificar aciertos y errores (Falsos Positivos vs. Falsos Negativos).

Informe de Clasificación: Análisis de precisión, sensibilidad (Recall) y puntuación F1.

Tecnologías Utilizadas
Python 3.x

Pandas & NumPy: Manipulación y análisis de datos.

Scikit-Learn: Construcción, entrenamiento y evaluación del modelo de Machine Learning.

Matplotlib & Seaborn: Visualización de correlaciones e importancia de variables.

Estructura de Archivos
TelecomX_Prediccion.ipynb: Cuaderno de Jupyter con el ciclo de vida del modelo.

datos_tratados.csv: Dataset utilizado para el entrenamiento.

README.md: Documentación del proceso científico.
