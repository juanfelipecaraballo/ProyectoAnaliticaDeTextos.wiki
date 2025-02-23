## Código
[Código sin bono](https://github.com/juanfelipecaraballo/ProyectoAnaliticaDeTextos/blob/main/notebook.ipynb)

[Código con bono](https://github.com/juanfelipecaraballo/ProyectoAnaliticaDeTextos/tree/main/modelos_con_analisis_sentimiento)

## Sección 1: Documentación del proceso de aprendizaje automático. 

![Xnip2025-02-22_19-29-02](https://github.com/user-attachments/assets/5dbb75ff-4f04-4d61-9ac1-558659a843df)

## Sección 2: Entendimiento y preparación de los datos (a nivel de código y análisis).

### Entendimiento de los datos a partir de las diferentes métricas de calidad

* Completitud: Existen 16 registros nulos para Título.

> Solución: Realizar una imputación usando como reemplazo la primera frase de la descripción.
* Unicidad: Se encontraron 445 registros duplicados.

> Solución: Eliminar los registros repetidos.
* Consistencia: No se presentan problemas de consistencia.
* Validez: No se presentan problemas de validez.

### Entendimiento de los datos a partir de visualizaciones
<img src="https://github.com/user-attachments/assets/f04b20ff-69c2-430a-8a3b-86b2ddf334f8" width="500">

Aunque el balance de los datos no es un balance perfecto, tampoco es un desbalance extremo.

<img src="https://github.com/user-attachments/assets/9abb3c54-87c9-4c4b-8afb-96ee1e5b3abe" width="500">


<img src="https://github.com/user-attachments/assets/02ff5e3e-a12c-421e-862c-ead39691f4f9" width="500">

Se trato de buscar una relación entre la longitud de los títulos y las descripciones y la veracidad de una noticia, pero al final no se encontro. 

### Preparación de los datos

La columna ID se elimino ya que no aportaba ningun tipo de información.
### Transformaciones realizadas

La aplicación de stemming y n-grams en este proyecto fue fundamental para mejorar la representación y comprensión del texto en la clasificación de noticias falsas. El stemming permitió reducir las palabras a su raíz, ayudando a agrupar términos con significados similares y reduciendo la dimensionalidad del modelo sin perder información relevante. Por otro lado, el uso de n-grams (particularmente bigrams y trigrams) enriqueció la representación del texto al capturar relaciones y contextos entre palabras consecutivas, lo que resultó clave para identificar patrones específicos en el lenguaje de las noticias falsas. Estas técnicas mejoraron la capacidad de los modelos para reconocer estructuras lingüísticas características, aumentando su precisión en la clasificación.

## Sección 3: Modelado y evaluación.

Para abordar el problema de clasificación de noticias falsas, se eligieron tres algoritmos de aprendizaje supervisado: **K-Nearest Neighbors (KNN), Naïve Bayes y Árboles de Decisión**. La elección de estos modelos se fundamenta en su capacidad para manejar datos textuales y su efectividad en tareas de clasificación.

## 1. K-Nearest Neighbors (KNN)
KNN es un algoritmo basado en instancias que clasifica los datos comparando la similitud con sus vecinos más cercanos. Se eligió porque:
- Es un método simple y efectivo para problemas de clasificación.
- Puede capturar relaciones en los datos basadas en similitudes entre documentos de texto representados en un espacio vectorial.

Sin embargo, su principal limitación es que puede volverse computacionalmente costoso con grandes volúmenes de datos y su rendimiento depende del número de vecinos seleccionados.

## 2. Naïve Bayes
Naïve Bayes es un modelo probabilístico basado en el Teorema de Bayes, asumiendo independencia condicional entre las características. Se seleccionó porque:
- Maneja bien datos de alta dimensionalidad, como los textos representados mediante TF-IDF.
- Requiere pocos datos para entrenar y generaliza bien incluso con conjuntos de datos relativamente pequeños.

## 3. Decision Tree
Los árboles de decisión construyen un modelo de clasificación dividiendo los datos en función de las características más relevantes. Se incluyó en la evaluación porque:
- Permite interpretar fácilmente las decisiones del modelo, proporcionando reglas claras para la clasificación.
- No requiere preprocesamiento extenso, como la normalización de datos.
- Es capaz de capturar relaciones no lineales entre las características del texto.

No obstante, puede ser propenso al sobreajuste si no se establecen restricciones en su profundidad.

## Métricas de rendimiento
El análisis de métricas de rendimiento permitirá seleccionar el modelo más adecuado para esta tarea en función de su precisión, recall y capacidad de generalización. 


| Modelo         | Accuracy  | Precision | Recall   | F1-Score |
|---------------|----------|-----------|----------|----------|
| KNN           | 0.856247 | 0.856216  | 0.856247 | 0.856231 |
| Naïve Bayes   | 0.865990 | 0.890286  | 0.865990 | 0.860275 |
| Decision Tree | 0.856632 | 0.882984  | 0.856632 | 0.850005 |

## Asignación de modelos

| Modelo           | Descripción                         |
|-----------------|-----------------------------------|
| KNN             | Juan Felipe Caraballo |
| Naïve Bayes     | Sergio Franco |
| Decision Tree   | Juan Felipe Caraballo |

## Sección 4: Resultados.

a. Descripción de los resultados obtenidos, que permita a la organización comprenderlos, haciendo énfasis en el análisis de las métricas de calidad arrojadas por los modelos
utilizados y cómo aportan en la consecución de los objetivos del negocio. 

A continuación se encuentran los resultados de las métricas de calidad de los tres modelos implementados: 


| Modelo         | Accuracy  | Precision | Recall   | F1-Score |
|---------------|----------|-----------|----------|----------|
| KNN           | 0.856247 | 0.856216  | 0.856247 | 0.856231 |
| Naïve Bayes   | 0.865990 | 0.890286  | 0.865990 | 0.860275 |
| Decision Tree | 0.856632 | 0.882984  | 0.856632 | 0.850005 |

Nuestra recomendación es usar el algoritmo de Naive Bayes dado que contribuye directamente a los objetivos del negocio porque al tener un recall más alto permitira detectar una mayor cantidad de noticias falsas.


b. Incluir el análisis de las palabras seleccionadas para identificar las noticias falsas y una justificación de por qué esa información es útil para la organización. 
![image](https://github.com/user-attachments/assets/3fb07255-4afd-4928-a5ee-9fa897cf7193)

Las palabras más frecuentes en noticias falsas son palabras relacionadas con el contexto político español. Para la organización es útil esta información para identificar más facilmente una noticia falsa y los patrones de uso de palabras que siguen las noticias falsas en el contexto político.

c. Entregar los datos de prueba compartidos, en el mismo formato, con una columna adicional que contiene la etiqueta asignada por el modelo que seleccionaron.

[Datos con prediccion:](https://github.com/juanfelipecaraballo/ProyectoAnaliticaDeTextos/blob/main/test_con_predicciones.csv)

d. Video.


https://github.com/user-attachments/assets/a5e6c9b6-bd65-4c42-b41b-9ee4f5232b17





## Sección 5: Trabajo en equipo.

## Repartición de puntos 
Juan Felipe Caraballo 50

Sergio Franco 50

## Cargos
| Cargo               | Descripción |
|---------------------|-------------|
| **Líder de proyecto**  |  Sergio Franco|
| **Líder de datos**     | Juan Felipe Caraballo  |
| **Líder de analítica** |  Sergio Franco|
