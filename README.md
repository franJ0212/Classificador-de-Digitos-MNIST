# Classificador de Dígitos MNIST

Implementación de un sistema de clasificación de dígitos escritos a mano utilizando múltiples enfoques de aprendizaje supervisado. El proyecto combina análisis exploratorio de datos, entrenamiento de modelos estadísticos y una aplicación interactiva.

## Contenido del Repositorio

### Análisis y Entrenamiento

**[Tarea3_FranciscoJavierHernandezVelasco_Ejercicio1.ipynb](Tarea3_FranciscoJavierHernandezVelasco_Ejercicio1.ipynb)**

Notebook que contiene el pipeline completo de análisis y modelado:

- **Exploración de datos**: Visualización de muestras del conjunto de datos MNIST (28×28 píxeles).
- **Modelo baseline**: Regresión multivariada OLS con codificación one-hot. Adopta un enfoque lineal que asume una relación lineal entre características de píxeles y clases.
- **Modelado avanzado**: Implementación de LDA (Linear Discriminant Analysis) y QDA (Quadratic Discriminant Analysis) para capturar relaciones más complejas entre clases.
- **Reducción de dimensionalidad**: Aplicación de PCA como estrategia para mejorar la elicitación de características y reducir ruido. Evaluación del impacto en rendimiento.
- **Evaluación**: Reportes de clasificación, matrices de confusión y análisis comparativo de modelos.

### Aplicación Interactiva

**[app_ejercicio1/APPE1.py](app_ejercicio1/APPE1.py)**

Interfaz gráfica que permite:
- Dibujar dígitos en un canvas
- Obtener predicciones simultáneas de los tres clasificadores (OLS, LDA, QDA)
- Visualizar resultados en tiempo real

Utiliza Tkinter para la interfaz y PIL para procesamiento de imágenes. Los dígitos dibujados se redimensionan a 28×28 píxeles y se normalizan antes de ser procesados por los modelos.

**[app_ejercicio1/data/](app_ejercicio1/data/)**

Modelos entrenados serializados:
- `lda_model.joblib`: Modelo LDA
- `qda_model.joblib`: Modelo QDA
- `modelo_ols_pca.joblib`: Modelo OLS entrenado con datos reducidos por PCA
- `pca_model.joblib`: Componentes PCA para transformación de datos

## Metodología

### Pipeline de Procesamiento

1. **Carga de datos**: CSV con 784 características (28×28 píxeles normalizados)
2. **Reducción dimensional**: PCA para capturar varianza de datos
3. **Entrenamiento**: Tres modelos con distintos supuestos estadísticos
4. **Evaluación**: Métricas de precisión, recall, F1-score y matriz de confusión

### Comparación de Modelos

- **Baseline OLS**: Modelo lineal de regresión multivariada. Establece un punto de referencia.
- **LDA**: Asume distribuciones normales con matrices de covarianza iguales por clase. Más interpretable pero con supuestos restrictivos.
- **QDA**: Relaja el supuesto de igualdad de covarianzas, permitiendo mayor flexibilidad.

La inclusión de PCA permite evaluar cómo la reducción de dimensionalidad impacta la capacidad predictiva de los modelos.

## Requisitos

```
pandas
numpy
scikit-learn
matplotlib
pillow
joblib
tkinter (incluido en Python)
```

## Ejecución

### Notebook
```bash
jupyter notebook Tarea3_FranciscoJavierHernandezVelasco_Ejercicio1.ipynb
```

### Aplicación Interactiva
```bash
python app_ejercicio1/APPE1.py
```

## Estructura de Datos

**Entrada**: Imágenes MNIST 28×28 píxeles normalizadas (784 características)
**Salida**: Predicción de dígito (0-9)

## Notas

Los modelos se entrenaron sobre un subconjunto del conjunto de datos original para facilitar convergencia y experimentación. La aplicación interactiva normaliza dibujos para que sean compatibles con el tamaño y escala de los datos de entrenamiento.
