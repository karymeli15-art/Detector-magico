
# El Detector Mágico

Proyecto Final Individual - Inteligencia Artificial

##  Descripción

El Detector Mágico es un sistema de clasificación de objetos que utiliza
la cámara web para identificar objetos en tiempo real y mostrar la clase
detectada junto con su porcentaje de confianza.

El proyecto utiliza Transfer Learning mediante la arquitectura
MobileNetV2 preentrenada con ImageNet.

##  Objetivo

Desarrollar un sistema capaz de reconocer cinco categorías de objetos
cotidianos mediante imágenes y realizar predicciones en tiempo real
utilizando una cámara web.

##  Categorías

El modelo reconoce cinco categorías:

1. Apple
2. Bottle
3. Mobile Phone
4. Mug
5. Shoe

##  Dataset

El dataset fue construido utilizando imágenes del conjunto ICARO2010,
complementadas con fotografías propias.

Se utilizaron las siguientes cantidades:

- Train: 726 imágenes
- Validation: 145 imágenes
- Test: 155 imágenes
- Total: 1026 imágenes

Las fotografías propias fueron incorporadas principalmente para
mejorar la capacidad del modelo frente a imágenes tomadas en
condiciones reales.

##  Arquitectura

Se utilizó MobileNetV2 como modelo base preentrenado con ImageNet.

Se aplicó Transfer Learning mediante Feature Extraction, manteniendo
congeladas las capas convolucionales de MobileNetV2.

La arquitectura incluye:

- Data Augmentation
- Random Flip
- Random Rotation
- Random Zoom
- MobileNetV2
- Global Average Pooling
- Dropout
- Capa Dense de 5 clases

##  Resultados

### Accuracy de validación

85.52%

### Accuracy de prueba

85.16%

El modelo supera el mínimo de 80% de accuracy de validación establecido
para el proyecto.

##  Evaluación

Se generaron:

- Gráfica de accuracy
- Gráfica de loss
- Matriz de confusión
- Reporte de clasificación

##  Predicción en tiempo real

El sistema utiliza la cámara web para capturar imágenes y realizar
predicciones aproximadamente una vez por segundo.

El resultado muestra:

- Objeto detectado
- Porcentaje de confianza

Flujo del sistema:

Cámara → Captura de imagen → Preprocesamiento → MobileNetV2 →
Predicción → Clase + Confianza

##  Modelo

El modelo final se encuentra en:

`detector_magico_final.keras`

Tamaño aproximado: 9.26 MB.

##  Ejecución

El proyecto fue desarrollado utilizando Google Colab y TensorFlow/Keras.

Para ejecutar el proyecto:

1. Abrir el notebook `ExamenP2_Detector_Magico.ipynb`.
2. Ejecutar las celdas en orden.
3. Cargar el dataset.
4. Cargar o entrenar el modelo.
5. Ejecutar la sección de predicción mediante cámara.
6. Permitir el acceso a la cámara cuando el navegador lo solicite.

##  Tecnologías

- Python
- TensorFlow
- Keras
- MobileNetV2
- OpenCV / cámara web
- NumPy
- Matplotlib
- Google Colab

##  Proyecto

Proyecto Final Individual  
Inteligencia Artificial
