Con las columnas de las probabilidades de sentimentalidad y la seleccion de los mejores hyperparametros entre un rango definido, obtuvimos los siguientes resultados para cada modelo:

Modelo | Accuracy | Precision | Recall | F1-Score
-- | -- | -- | -- | --
KNN | 0.999982 |  0.999970 | 1.000000 | 0.999985
Naïve Bayes | 0.839318  | 0.786929 | 0.992098 | 0.877683
Decision Tree | 0.962024 |  0.966605 | 0.968092 | 0.967348

Son notablemente mejores que los resultados de los modelos sin las columnas de probabilidades, sin embargo, faltaria probar con oros datos para verificar que no se trate de un sibre ajuste.
