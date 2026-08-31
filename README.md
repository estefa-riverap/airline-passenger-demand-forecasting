# Predicción de Demanda de Pasajeros en Aerolíneas (CRISP-DM)

Proyecto integrador de ciencia de datos aplicando la metodología **CRISP-DM** de punta a punta para predecir el número de pasajeros a bordo en vuelos internacionales regulares.

## Objetivo

Estimar la demanda de pasajeros a partir de variables operativas del vuelo (aerolínea, origen, destino, sillas ofrecidas, horas bloque, número de vuelos), como insumo para decisiones de planeación de capacidad.

## Metodología (CRISP-DM)

1. **Preparación de datos**: limpieza de tipos de dato y texto, tratamiento de nulos, segmentación de vuelos internacionales regulares de pasajeros.
2. **Análisis exploratorio**: perfilamiento de datos (ydata-profiling), transformación logarítmica de la variable objetivo para corregir asimetría, codificación de variables categóricas (Label Encoding / One-Hot), análisis de correlación (Spearman) y reducción de dimensiones (PCA).
3. **Modelamiento**: comparación de modelos clásicos de regresión (Árbol, Red Neuronal, SVR, Regresión Lineal, KNN) y modelos de ensamble (Voting, Bagging, Gradient Boosting).
4. **Evaluación**: comparación sistemática por RMSE, MAE y R², con ajuste de hiperparámetros (GridSearchCV + validación cruzada) sobre los tres mejores modelos.
5. **Despliegue**: modelo final (Gradient Boosting) y transformadores exportados con `joblib` para uso en producción.

## Resultados

El modelo de **Gradient Boosting** obtuvo el mejor desempeño tras el ajuste de hiperparámetros, seguido de cerca por Bagging y KNN como mejor modelo clásico.

## Tecnologías

- Python (pandas, numpy, seaborn, matplotlib)
- scikit-learn (regresión, ensamble, GridSearchCV, PCA)
- ydata-profiling
- joblib

## Cómo ejecutar

```bash
pip install pandas numpy seaborn matplotlib scikit-learn ydata-profiling joblib jupyter
jupyter notebook
```
