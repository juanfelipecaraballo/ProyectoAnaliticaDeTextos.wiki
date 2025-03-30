## [Código etapa 2](https://github.com/juanfelipecaraballo/ProyectoAnaliticaDeTextos/tree/main/etapa-2)

## [Video etapa 2](https://uniandes-my.sharepoint.com/:v:/g/personal/s_francop_uniandes_edu_co/EVg1EKdyklFEj2w6ik0enr8BOA6E2l8XOGTssgKYqsHG0Q?e=C8XxFm )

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

**Desventajas:**

* **Complejidad:** El "Blending ensemble" puede ser más complejo de implementar y ajustar que los modelos individuales.
* **Sobreajuste:** Si no se tiene cuidado, el meta-modelo puede sobreajustarse a los datos de validación.
* **Interpretabilidad:** El modelo final puede ser más difícil de interpretar que los modelos individuales.

---------------------------------------------

### Full retraining

Full Retraining se refiere al proceso de volver a entrenar un modelo de aprendizaje automático desde cero, utilizando un conjunto de datos actualizado o modificado. Esto implica descartar el modelo previamente entrenado y comenzar el proceso de entrenamiento nuevamente, desde la inicialización de los parámetros hasta la convergencia del modelo.


El reentrenamiento completo suele ser necesario en las siguientes situaciones:

* **Cambios significativos en los datos:** Si los datos de entrada cambian drásticamente en su distribución o características, el modelo existente puede volverse obsoleto. El reentrenamiento completo asegura que el modelo se adapte a los nuevos patrones de los datos.
* **Incorporación de nuevos datos:** Cuando se dispone de una cantidad significativa de datos nuevos, el reentrenamiento completo puede mejorar el rendimiento del modelo al aprovechar la información adicional.
* **Cambios en el objetivo del modelo:** Si el objetivo de predicción del modelo cambia, es necesario reentrenarlo para que se ajuste a la nueva tarea.
* **Degradación del rendimiento del modelo:** Con el tiempo, el rendimiento de un modelo puede disminuir debido a la deriva de los datos o a otros factores. El reentrenamiento completo puede restaurar el rendimiento óptimo del modelo.
* **Actualizaciones del algoritmo o la arquitectura:** Cuando se realizan actualizaciones significativas en el algoritmo o la arquitectura del modelo, es necesario reentrenarlo para aprovechar las mejoras.

**Ventajas:**

* **Adaptación completa a los nuevos datos:** El modelo se ajusta de manera óptima a la distribución y características de los datos más recientes.
* **Mayor precisión potencial:** Al aprovechar todos los datos disponibles, el modelo puede alcanzar una mayor precisión.
* **Eliminación de sesgos obsoletos:** El reentrenamiento completo puede ayudar a eliminar sesgos que se hayan introducido en el modelo original debido a datos obsoletos.


**Desventajas:**

* **Costo computacional elevado:** El reentrenamiento completo puede requerir una gran cantidad de tiempo y recursos computacionales, especialmente para modelos grandes y conjuntos de datos extensos.
* **Tiempo de inactividad del modelo:** Durante el proceso de reentrenamiento, el modelo existente puede no estar disponible para realizar predicciones.
* **Riesgo de sobreajuste:** Si no se toman las precauciones adecuadas, el reentrenamiento completo puede llevar a un sobreajuste a los datos de entrenamiento más recientes.



-------------------------------------------

### Fine tunning:

Fine Tuning es una técnica de aprendizaje automático que consiste en tomar un modelo pre-entrenado y adaptarlo a una tarea específica modificando ligeramente sus parámetros. En lugar de entrenar un modelo desde cero, se aprovecha el conocimiento ya adquirido por un modelo pre-existente y se ajusta para que funcione bien en un nuevo conjunto de datos o una tarea relacionada.

**¿Cómo funciona?**

* **Modelo pre-entrenado:** Se selecciona un modelo que ha sido previamente entrenado en un conjunto de datos grande y diverso (por ejemplo, ImageNet para tareas de visión por computadora, o un modelo de lenguaje grande para tareas de procesamiento de lenguaje natural).
* **Modificación de la arquitectura:** A menudo, se modifica la capa de salida del modelo pre-entrenado para que coincida con el número de clases o la estructura de la tarea específica.
* **Congelación de capas:** Algunas de las capas inferiores del modelo pre-entrenado se "congelan" para evitar que sus pesos se modifiquen durante el entrenamiento. Esto se debe a que estas capas suelen capturar características generales que son útiles para una variedad de tareas.
* **Entrenamiento en el nuevo conjunto de datos:** El modelo modificado se entrena en el nuevo conjunto de datos, ajustando los pesos de las capas no congeladas para que se adapte a la tarea específica.

**Ventajas:**

* **Menor necesidad de datos:** El "Fine Tuning" requiere menos datos de entrenamiento que el entrenamiento desde cero, ya que el modelo ya ha aprendido características generales de los datos pre-entrenados.
* **Menor tiempo de entrenamiento:** El entrenamiento del modelo es más rápido, ya que solo se ajustan los pesos de algunas capas.
* **Mayor rendimiento:** El "Fine Tuning" a menudo conduce a un mejor rendimiento, especialmente cuando el nuevo conjunto de datos es pequeño o similar al conjunto de datos pre-entrenado.
* **Aprovechamiento de conocimiento previo:** Se toma ventaja de modelos que han sido entrenados con grandes cantidades de información, ahorrando tiempo y mejorando la precisión.

**Desventajas:**

* **Riesgo de sobreajuste:** Si el nuevo conjunto de datos es demasiado pequeño o muy diferente del conjunto de datos pre-entrenado, el modelo puede sobreajustarse.
* **Dependencia del modelo pre-entrenado:** El rendimiento del "Fine Tuning" depende de la calidad y relevancia del modelo pre-entrenado.
* **Complejidad en la selección de capas a congelar:** Es necesario experimentar para determinar qué capas deben congelarse y cuáles deben ajustarse.

________________________

Para el caso de nuestro clasificador de noticias falsas consideramos que la opción que mejor se ajusta es Full retraining principalmente por dos razones:

* Las noticias falsas cambian constantemente. Los creadores de desinformación adaptan sus estrategias, utilizan nuevas palabras clave, cambian los estilos de escritura y explotan nuevos temas de actualidad. Esto significa que un modelo entrenado con datos antiguos rápidamente se vuelve obsoleto.

* Los temas de las noticias falsas varían según los eventos actuales, las tendencias sociales y los cambios políticos. Un modelo que no se actualiza regularmente puede no detectar nuevas formas de desinformación.
_________________________________

## Descripción del usuario/rol de la organización que va a utilizar la aplicación, la conexión entre esa aplicación y el proceso de negocio que va a apoyar (si aplica), y la importancia que tiene para ese rol la existencia de esta aplicación. 

El Ministerio de Tecnologías de la Información y las Comunicaciones de Colombia se propuso ayudar a los colombianos a saber si una noticia que ven en redes sociales es real o falsa.

La solución a el problema del MinTic es nuestra aplicación, donde a través de una pagina web los ciudadanos pueden revisar si una noticia es verdadera. 

________________________________

## Resuelva las siguientes preguntas con respecto a la aplicación a desplegar:

*  ###  ¿Qué recursos informáticos requiere para entrenar, ejecutar, persistir el modelo analítico y desplegar la aplicación? 

R/

* Acceso a internet
* Servicio de hosting para los repositorios de backend y frontend.
* Diseñar una estrategia de recopilación de noticias, por ejemplo, usar web scrapping.
* Hardware propio o en la nube con la capacidad de almacenamiento para guardar tanto los datos recopilados para entrenar como los resultados.

* ### ¿Cómo se integrará la aplicación construida a la organización, estará conectada con algún proceso del negocio o cómo se pondrá a disposición del usuario final? 

R/ 

Nuestro cliente ideal es el Ministerio de Tecnologías de la Información y las Comunicaciones de Colombia y nuestro usuario son los ciudadanos colombianos que pasan tiempo leyendo noticias en redes sociales. En consecuencia, el modelo sera una herramienta de acceso público en internet mediante una plataforma web. 

* ###  ¿Qué riesgos tiene para el usuario final usar la aplicación construida?
R/ 

Aunque el modelo da una clasificación entre falsa o verdadera para una noticia, es importante recordar que los modelos se entrenan con información del mundo real, y es pertinente tener presente que el mundo real contiene ciertos sesgos y demás fenomenos a los cuales son sensibles los medios de comunicación y por ende los datos de entrenamiento del modelo. Es necesario no perder el criterio personal.



## Trabajo en equipo.

## Repartición de puntos 
Juan Felipe Caraballo 50

Sergio Franco 50

## Cargos
| Cargo               | Descripción |
|---------------------|-------------|
| **Líder de proyecto**  |  Sergio Franco|
| **Ingeniero de datos**     | Juan Felipe Caraballo  |
| **Ingeniero de software responsable del diseño de la aplicación y resultados** |  Sergio Franco |
| **Ingeniero de software responsable de desarrollar la aplicación final** | Juan Felipe Caraballo | 
