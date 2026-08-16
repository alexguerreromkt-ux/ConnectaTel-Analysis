## 🧠 Objetivo del análisis

- Identificar problemas de calidad de datos
- Construir un pipeline de limpieza reproducible
- Analizar comportamientos, distribuciones y outliers
- Generar insights para el equipo de Estrategia e Integración de Connecta Tel
  
## 📃 Los datasets utilizados:

- plans.csv: los planes actuales (precio, minutos incluidos, GB incluidos, costo por extra).
- users_latam.csv: información de clientes: edad, ciudad, fecha de registro, plan contratado.
- usage.csv: el detalle de uso real: llamadas (duración) y mensajes (longitud).
  
## 📌 las etapas del análisis realizadas:

- Carga de datos y vista rápida
- Exploración de la estructura de los datasets
- Identificación de problemas de calidad de datos
- Detección de valores inválidos y sentinels
- Revisión y estandarización de fechas
- Limpieza básica de datos
- Corregir sentinels y fechas imposibles
- Summary statistics de uso por usuario
- Resumen estadístico por usuario durante el 2024
- isualización de distribuciones (uso y clientes) y outliers
- Identificación de Outliers
- Segmentación de Clientes
- Insight Ejecutivo para Stakeholders
  

## 📂 Contenido del repositorio

- `S7 Version-Estudiante-Project-ConnectaTel (1).ipynb`
  → Notebook principal con limpieza, EDA, distribuciones, outliers y conclusiones.

## ▶ Cómo abrir el notebook en Google Colab

Haz clic en el siguiente botón:

[![Open In Colab]([https://colab.research.google.com/assets/colab-badge.svg](https://colab.research.google.com/github/alexguerreromkt-ux/ConnectaTel-Analysis/blob/main/S7%20Version-Estudiante-Project-ConnectaTel%20(1).ipynb))](URL_DEL_NOTEBOOK_EN_GITHUB)

O:

1. Abre el archivo `.ipynb` en GitHub
2. Haz clic en **Open in Colab**

## 📘 Cómo reproducir el análisis

1. Abre `S7 Version-Estudiante-Project-ConnectaTel (1).ipynb`
2. Ejecuta las celdas en orden
3. El notebook carga automáticamente el dataset desde `/data/` o desde un enlace público (según corresponda)

