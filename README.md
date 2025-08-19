# challenge2-data-science
# 📊 Análisis de Abandono de Clientes (Churn) - Telecom X

## 📋 Descripción del Proyecto

Este proyecto se enfoca en analizar y comprender los factores que influyen en la **tasa de abandono de clientes (churn)** de Telecom X. El objetivo es identificar patrones de comportamiento, variables clave y obtener *insights* accionables que ayuden a la compañía a desarrollar estrategias de retención de clientes más efectivas.

## 🎯 Objetivos del Análisis

* **Identificar patrones y tendencias** en el comportamiento de los clientes que abandonan.
* **Detectar variables** (demográficas, de servicio, de contrato y de gasto) fuertemente asociadas al abandono.
* **Extraer *insights*** que sirvan de base para la toma de decisiones estratégicas en el área de retención.

## 💾 Datos

El análisis se realizó utilizando el archivo `TelecomX_Data.json`, un conjunto de datos que contiene información detallada de los clientes, incluyendo:
* **Datos demográficos:** género, si es adulto mayor, si tiene pareja o dependientes.
* **Servicios contratados:** servicio telefónico, múltiples líneas, servicio de internet (DSL, fibra óptica), seguridad en línea, etc.
* **Información de cuenta:** antigüedad, tipo de contrato, facturación electrónica, método de pago.
* **Cargos:** cargo mensual y cargo total.

El archivo `TelecomX_diccionario.md` proporciona una descripción completa de cada variable.

## 🧹 Metodología

La metodología de análisis incluyó los siguientes pasos:

1.  **Extracción:** Se cargó el archivo JSON anidado en un DataFrame de pandas para facilitar la manipulación.
2.  **Limpieza y Transformación:** Se realizaron las siguientes acciones para asegurar la calidad de los datos:
    * Manejo de valores nulos en la columna `cargo_total`.
    * Estandarización de nombres de columnas a español.
    * Conversión de variables categóricas (`Yes`/`No`) a valores numéricos (`1`/`0`).
    * Creación de una nueva variable, `cargo_diario`, derivada del cargo mensual.
3.  **Análisis Exploratorio y Visualización:** Se realizaron análisis de correlación y visualizaciones (gráficos de barras, histogramas, boxplots) para identificar las variables más influyentes.

## 📈 Hallazgos Clave

El análisis reveló que las siguientes variables están fuertemente asociadas con el abandono de clientes:

* **Tipo de Contrato:** Los clientes con **contratos mensuales** tienen la tasa de abandono más alta.
* **Antigüedad:** Los clientes con **poca antigüedad** son significativamente más propensos a abandonar el servicio.
* **Servicio de Internet:** Los clientes con **fibra óptica** presentan una tasa de abandono considerablemente alta.
* **Cargos:** Un **cargo mensual más alto** está correlacionado positivamente con una mayor probabilidad de abandono.

## 🛠️ Herramientas Utilizadas

* **Python:** Lenguaje de programación principal para el análisis.
* **Pandas:** Para la manipulación y limpieza de datos.
* **Matplotlib/Seaborn:** Para la visualización de datos y la creación de gráficos.
* **Jupyter Notebook:** Para el desarrollo del código y la documentación del análisis.
