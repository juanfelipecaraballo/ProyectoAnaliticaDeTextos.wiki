## Proceso de re-entrenamiento

Para realizar un proceso de reentremaniento de un modelo existen diferentes técnicas. A continuación daremos una breve explicación acerca de las técnicas Blending ensemble, Full retraining y Fine tuning: 

### Blending ensemble

Blending ensemble es una técnica de aprendizaje automático que combina las predicciones de múltiples modelos para obtener un modelo final más robusto y preciso. En lugar de utilizar un solo modelo, se entrena un conjunto de modelos diversos y luego se combinan sus predicciones mediante un modelo de "meta-aprendizaje" que aprende a ponderar las predicciones de cada modelo base.

**¿Cómo funciona?**

* **1. Entrenamiento de modelos base:** Se entrenan varios modelos de aprendizaje automático diferentes (por ejemplo, regresión lineal, árboles de decisión, redes neuronales) en el mismo conjunto de datos de entrenamiento.
* **2. Generación de predicciones:** Cada modelo base genera predicciones sobre un conjunto de datos de validación.

* **3. Entrenamiento del meta-modelo:** Se utiliza un modelo de "meta-aprendizaje" para aprender a combinar las predicciones de los modelos base. Este meta-modelo toma las predicciones de los modelos base como entrada y genera la predicción final.

* **4. Predicción final:** El modelo final se utiliza para hacer predicciones sobre nuevos datos.


**Ventajas:**

* **Mayor precisión:** Al combinar las fortalezas de múltiples modelos, el "Blending ensemble" puede lograr una mayor precisión que cualquier modelo individual.
* **Robustez:** El modelo final es menos sensible a los valores atípicos y al ruido en los datos.
* **Flexibilidad:** Se pueden combinar modelos de diferentes tipos y arquitecturas.

### Full retraining

Full Retraining se refiere al proceso de volver a entrenar un modelo de aprendizaje automático desde cero, utilizando un conjunto de datos actualizado o modificado. Esto implica descartar el modelo previamente entrenado y comenzar el proceso de entrenamiento nuevamente, desde la inicialización de los parámetros hasta la convergencia del modelo.


El reentrenamiento completo suele ser necesario en las siguientes situaciones:

* **Cambios significativos en los datos:** Si los datos de entrada cambian drásticamente en su distribución o características, el modelo existente puede volverse obsoleto. El reentrenamiento completo asegura que el modelo se adapte a los nuevos patrones de los datos.
* **Incorporación de nuevos datos:** Cuando se dispone de una cantidad significativa de datos nuevos, el reentrenamiento completo puede mejorar el rendimiento del modelo al aprovechar la información adicional.
* **Cambios en el objetivo del modelo:** Si el objetivo de predicción del modelo cambia, es necesario reentrenarlo para que se ajuste a la nueva tarea.
* **Degradación del rendimiento del modelo:** Con el tiempo, el rendimiento de un modelo puede disminuir debido a la deriva de los datos o a otros factores. El reentrenamiento completo puede restaurar el rendimiento óptimo del modelo.
* **Actualizaciones del algoritmo o la arquitectura:** Cuando se realizan actualizaciones significativas en el algoritmo o la arquitectura del modelo, es necesario reentrenarlo para aprovechar las mejoras.


## Descripción del usuario/rol de la organización que va a utilizar la aplicación, la conexión entre esa aplicación y el proceso de negocio que va a apoyar (si aplica), y la importancia que tiene para ese rol la existencia de esta aplicación. 

## Resuelva las siguientes preguntas con respecto a la aplicación a desplegar:

*  ###  ¿Qué recursos informáticos requiere para entrenar, ejecutar, persistir el modelo analítico y desplegar la aplicación? 
* ### ¿Cómo se integrará la aplicación construida a la organización, estará conectada con algún proceso del negocio o cómo se pondrá a disposición del usuario final? 
* ###  ¿Qué riesgos tiene para el usuario final usar la aplicación construida?