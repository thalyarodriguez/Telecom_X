# 📊 Telecom X – Análisis de Evasión de Clientes (Churn)

## 📌 Descripción del proyecto

Este proyecto tiene como objetivo analizar la **evasión de clientes (Churn)** en Telecom X mediante técnicas de **Análisis Exploratorio de Datos (EDA)** utilizando Python.  
A partir de datos obtenidos desde una API en formato JSON, se busca identificar patrones y factores asociados a la cancelación del servicio, con el fin de generar insights que apoyen la toma de decisiones estratégicas y sirvan como base para futuros modelos predictivos.

---

## 🎯 Objetivos

- Analizar la distribución de la evasión de clientes.
- Identificar variables categóricas y numéricas asociadas al churn.
- Explorar relaciones entre costos, tiempo de permanencia y cancelación.
- Generar conclusiones e insights accionables.
- Proponer recomendaciones estratégicas para reducir la evasión.

---

## 🛠️ Tecnologías utilizadas

- **Python 3**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Google Colab / Jupyter Notebook**

---

## 📂 Estructura del proyecto

```

📁 TelecomX-Churn-Analysis
│
├── 📓 TelecomX_LATAM.ipynb     # Notebook con todo el análisis
├── 📄 README.md               # Documentación del proyecto

```

---

## 🔄 Metodología

El proyecto sigue un flujo típico de análisis de datos:

### 1️⃣ Extracción de datos
- Carga de datos desde una API en formato JSON.
- Conversión a DataFrame de Pandas.

### 2️⃣ Limpieza y tratamiento de datos
- Normalización de estructuras anidadas.
- Revisión de tipos de datos.
- Identificación y tratamiento de valores inconsistentes.
- Creación de variables derivadas como **Cuentas_Diarias**.

### 3️⃣ Análisis Exploratorio de Datos (EDA)
- Distribución de la variable Churn.
- Análisis de evasión por variables categóricas (contrato, método de pago, etc.).
- Análisis de evasión por variables numéricas (tenure, cargos, total gastado).
- Visualizaciones mediante gráficos de barras, boxplots y gráficos circulares.

### 4️⃣ Análisis adicional (Extra)
- Análisis de correlación entre variables numéricas.
- Relación entre cantidad de servicios contratados y evasión.

---

## 📊 Principales insights

- Aproximadamente una cuarta parte de los clientes presenta evasión.
- Los clientes con **menor tiempo de contrato** tienen mayor probabilidad de cancelar.
- Los contratos **mes a mes** concentran la mayor tasa de churn.
- Cargos mensuales y diarios más elevados están asociados a una mayor evasión.
- Los clientes con mayor número de servicios contratados tienden a permanecer más tiempo.

---

## ✅ Recomendaciones

- Implementar estrategias de retención temprana para nuevos clientes.
- Incentivar contratos de mayor duración.
- Revisar planes con altos cargos mensuales.
- Promover métodos de pago automáticos.
- Utilizar los resultados como base para modelos predictivos de churn.

---
