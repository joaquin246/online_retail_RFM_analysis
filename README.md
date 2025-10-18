# Segmentación de Clientes con RFM y K-Means

Análisis de clustering sobre el dataset "Online Retail" (UCI) para identificar segmentos de clientes accionables. Este proyecto forma parte de mi portafolio de Data Science.

---

### 1. Objetivo
Segmentar a los clientes basándonos en su comportamiento de compra (Recencia, Frecuencia, Valor Monetario) para proponer estrategias de marketing personalizadas.

---

### 2. Metodología
El notebook `online_retail_RFM.ipynb` sigue los siguientes pasos:
* **Carga y Limpieza de Datos:** Carga desde URL, manejo de nulos y valores inválidos.
* **Análisis Exploratorio (EDA):** Visualización de distribuciones para justificar la limpieza.
* **Ingeniería de Características:** Cálculo de métricas RFM.
* **Preprocesamiento:** Transformación Logarítmica (`log1p`) y Escalado (`StandardScaler`) para preparar los datos para K-Means.
* **Selección de K:** Elección de K=2 basándose en el Método del Codo y la Puntuación de Silueta (priorizando esta última).
* **Modelado:** Entrenamiento de K-Means usando un `Pipeline` de Scikit-learn.
* **Interpretación:** Análisis de los 2 clusters resultantes (Clientes Valiosos vs. Clientes en Riesgo) y visualización con PCA.

---

### 3. Cómo ejecutar este proyecto

1.  Clona el repositorio.
2.  Instala las dependencias: `pip install -r requirements.txt`
3.  Abre el notebook `online_retail_RFM.ipynb`. El dataset se carga automáticamente desde su fuente original (UCI).