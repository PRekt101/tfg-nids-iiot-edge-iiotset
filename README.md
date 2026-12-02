# Diseño y Despliegue de un Sistema de Detección de Intrusiones en Red Basado en Modelos de Aprendizaje Automático

**Trabajo Fin de Grado — Grado en Ingeniería Informática (Tecnología Específica de Tecnologías de la Información)**  
**Escuela Superior de Ingeniería Informática de Albacete (ESIIAB) — Universidad de Castilla-La Mancha (UCLM)**

* **Autor:** Pablo Oliva Fernández
* **Tutor:** José Roldán Gómez
**Co-Tutor:** Luis Miguel García Sáez
* **Convocatoria:** Noviembre, 2026

---

## Descripción del proyecto

Este repositorio contiene el código experimental reproducible del Trabajo Fin de Grado centrado en el diseño, auditoría y evaluación empírica de un Sistema de Detección de Intrusiones basado en Red (NIDS) sobre tráfico industrial realista del conjunto de datos **Edge-IIoTset** (*ML-EdgeIIoT-dataset.csv*).

El flujo experimental sigue la metodología **CRISP-DM** e incorpora controles estrictos contra la fuga de información (*data leakage*), evaluando cuatro familias de algoritmos:
* **Modelos basados en hiperplanos:** Máquinas de Vectores de Soporte (SVM) con aproximación de núcleo radial RBF (*Nyström* + *LinearSVC*).
* **Modelos basados en agregación paralela (*bagging*):** *Random Forest*.
* **Modelos basados en refuerzo secuencial (*boosting*):** XGBoost (histogramas) y CatBoost.
* **Modelos basados en distancias y detección no supervisada:** K Vecinos Más Cercanos (KNN) e *Isolation Forest*.

---

## Estructura del repositorio

```text
├── data/                # Directorio para ubicar ML-EdgeIIoT-dataset.csv
├── figures/             # Gráficas generadas a 300 PPP y matriz de confusión 15x15
├── notebooks/
│   └── 01_exploracion.ipynb  # Cuaderno principal con todos los experimentos (random_state=42)
├── .gitignore
├── README.md
└── requirements.txt     # Dependencias exactas del entorno Python 3.11.9