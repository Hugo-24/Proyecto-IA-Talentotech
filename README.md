# Proyecto IA Talento Tech

Proyecto final del curso de Inteligencia Artificial - Nivel Explorador de Talento Tech.

## Tema del proyecto

**Control inteligente y predicción de ingresos personales**

Este proyecto aplica el ciclo de vida de los datos a un caso de análisis y predicción de ingresos personales. El objetivo es construir un dataset, limpiarlo, almacenarlo, analizarlo, visualizarlo y finalmente aplicar modelos de Machine Learning supervisado para predecir el valor de un ingreso.

La variable objetivo del proyecto es:

`valor_ingreso`

Esta variable se encuentra en la última columna del dataset final, ya que corresponde al valor que los modelos buscan predecir.

---

## Objetivo general

Desarrollar un proceso completo de análisis de datos e implementación de modelos de Machine Learning supervisado para predecir ingresos personales, aplicando las fases de recolección, limpieza, almacenamiento, análisis, visualización, modelado y evaluación.

---

## Descripción del proyecto

El proyecto trabaja con un dataset sintético de ingresos personales. Este dataset fue creado con errores intencionales para practicar técnicas de limpieza de datos y simular un flujo real de trabajo.

Durante el desarrollo se realizaron las siguientes etapas:

* recolección de datos,
* diagnóstico inicial,
* limpieza de datos,
* almacenamiento,
* análisis descriptivo,
* análisis diagnóstico,
* visualización,
* selección de técnicas de Machine Learning,
* implementación y comparación de modelos de regresión.

El modelo final seleccionado fue **Gradient Boosting Regressor**, debido a que obtuvo el mejor desempeño general en la comparación de modelos.

---

## Estructura del dataset final

El dataset limpio final contiene 9 columnas:

| Columna                 | Descripción                                                |
| ----------------------- | ---------------------------------------------------------- |
| `fecha_ingreso`         | Fecha del ingreso en formato mensual.                      |
| `identificador_persona` | Identificador numérico de la persona.                      |
| `ingreso_recurrente`    | Indica si el ingreso es recurrente o no.                   |
| `frecuencia_ingreso`    | Frecuencia con la que se recibe el ingreso.                |
| `categoria_ingreso`     | Categoría o fuente general del ingreso.                    |
| `detalle_ingreso`       | Descripción específica del ingreso.                        |
| `medio_recepcion`       | Medio por el cual se recibe el ingreso.                    |
| `ocupacion_persona`     | Ocupación o perfil de la persona.                          |
| `valor_ingreso`         | Valor del ingreso en pesos colombianos. Variable objetivo. |

El dataset final conserva `fecha_ingreso` como primera columna y `valor_ingreso` como última columna.

---

## Fases desarrolladas

## 1. Recolección de datos

Se generó un dataset sintético llamado:

`ingresos_personales_crudo.xlsx`

Este archivo contiene 15.000 registros e incluye errores intencionales para practicar limpieza de datos.

Problemas incluidos en el dataset crudo:

* registros duplicados,
* valores faltantes,
* formatos diferentes de fecha,
* inconsistencias de texto,
* valores atípicos en ingresos.

---

## 2. Diagnóstico inicial

Se revisó la calidad inicial del dataset.

Resultados principales:

| Elemento             |                                                                  Resultado |
| -------------------- | -------------------------------------------------------------------------: |
| Registros iniciales  |                                                                     15.000 |
| Registros duplicados |                                                                        400 |
| Valores faltantes    |                                                                      1.479 |
| Columnas con nulos   | `detalle_ingreso`, `medio_recepcion`, `ocupacion_persona`, `valor_ingreso` |
| Problemas de texto   |                Mayúsculas, minúsculas, espacios y variaciones de escritura |
| Problemas de fecha   |                                                         Formatos mezclados |
| Valores atípicos     |                                               Presentes en `valor_ingreso` |

---

## 3. Limpieza de datos

Durante la limpieza se realizaron los siguientes procesos:

* eliminación de duplicados usando `drop_duplicates()`,
* normalización de texto en columnas categóricas,
* normalización de fechas,
* imputación de valores faltantes en variables categóricas usando la moda,
* reemplazo de detalles faltantes por `Sin detalle`,
* eliminación de registros sin `valor_ingreso`, por tratarse de la variable objetivo.

Resultado final:

| Elemento             | Resultado |
| -------------------- | --------: |
| Registros finales    |    14.483 |
| Columnas finales     |         9 |
| Valores nulos        |         0 |
| Registros duplicados |         0 |

Archivo final:

`ingresos_personales_limpio_final.xlsx`

---

## 4. Almacenamiento

Se organizaron los archivos principales del proyecto en dos etapas:

* dataset crudo,
* dataset limpio final.

También se generó el archivo:

`almacenamiento_datasets.xlsx`

Este archivo documenta la diferencia entre la base cruda y la base limpia final.

---

## 5. Análisis descriptivo

Se realizó un análisis descriptivo de la variable objetivo `valor_ingreso` y de las variables categóricas.

Resultados principales:

| Métrica             | Valor aproximado |
| ------------------- | ---------------: |
| Media               |       $2.166.251 |
| Mediana             |       $1.371.843 |
| Moda                |          $47.367 |
| Mínimo              |          $10.146 |
| Máximo              |      $43.809.340 |
| Desviación estándar |       $2.315.734 |

Hallazgos principales:

* La media es mayor que la mediana, lo que indica presencia de ingresos altos que elevan el promedio.
* Existen valores atípicos importantes.
* La categoría más frecuente es `Salario formal`.
* La ocupación más frecuente es `Mixto`.
* La frecuencia más común es `Ocasional`.

Archivo generado:

`analisis_descriptivo_ingresos.xlsx`

---

## 6. Análisis diagnóstico

Se revisaron relaciones entre las variables y `valor_ingreso`.

Se aplicaron:

* matrices de correlación,
* correlación de Pearson,
* correlación de Spearman,
* tablas cruzadas,
* agrupaciones por categoría, ocupación y frecuencia.

Hallazgos principales:

* `categoria_ingreso` mostró una relación importante con `valor_ingreso`.
* Las variables temporales mostraron una relación débil con el ingreso.
* `Salario formal` y `Rentas` presentaron ingresos promedio altos.
* `Empleado formal` fue la ocupación con mayor ingreso promedio.
* Las frecuencias `Quincenal` y `Mensual` se asociaron con mayores ingresos promedio.

Archivo generado:

`analisis_diagnostico_ingresos.xlsx`

---

## 7. Visualización

Se generaron visualizaciones para interpretar mejor el comportamiento de los ingresos.

Visualizaciones realizadas:

* distribución de ingresos,
* boxplot de ingresos,
* registros por categoría,
* ingreso total por categoría,
* ingreso promedio por categoría,
* ingreso promedio por ocupación,
* ingreso total por frecuencia,
* ingreso total por mes,
* ingreso total por año,
* mapa de calor entre categoría y ocupación.

Hallazgos visuales:

* La distribución de ingresos tiene asimetría hacia la derecha.
* Existen valores atípicos superiores a $40.000.000.
* La mayoría de registros se concentra por debajo de $5.000.000.
* `Salario formal` concentra el mayor ingreso total y promedio.
* `Empleado formal` presenta el mayor ingreso promedio.
* El año 2024 registra el mayor ingreso total.

---

## 8. Análisis causal

No se aplicó análisis causal como fase principal porque el dataset es sintético y observacional.

No existe:

* una intervención real,
* un grupo control,
* un grupo tratado definido desde el diseño,
* ni una comparación formal antes/después.

Por esta razón, las relaciones encontradas se interpretan como asociaciones y no como causalidad.

El análisis causal queda planteado como una posible extensión futura si se cuenta con datos recolectados bajo un diseño experimental o cuasi-experimental.

---

## 9. Preparación para Machine Learning

Antes de entrenar modelos se realizaron los siguientes pasos:

* carga del dataset limpio final,
* creación temporal de variables derivadas de `fecha_ingreso`,
* separación entre variables predictoras y variable objetivo,
* codificación de variables categóricas,
* escalamiento cuando el modelo lo requería,
* división entre datos de entrenamiento y prueba,
* validación aleatoria y validación temporal.

Las variables temporales derivadas de `fecha_ingreso` se usaron únicamente dentro del proceso de modelado. No se agregaron de forma permanente al dataset limpio final.

Variables temporales usadas en el modelado:

* `mes_ingreso`,
* `anio_ingreso`,
* `periodo_ordinal`,
* `mes_sin`,
* `mes_cos`.

---

## 10. Primer modelo: Regresión KNN

Inicialmente se implementó un modelo supervisado usando `KNeighborsRegressor`.

Se probaron varios valores de K:

* K = 3
* K = 5
* K = 7
* K = 9
* K = 11

El primer mejor resultado se obtuvo con K = 11.

Posteriormente se realizó una comparación más completa entre varios escenarios:

* modelo completo,
* modelo sin `identificador_persona`,
* modelo sin `identificador_persona` ni `detalle_ingreso`,
* modelo con validación temporal.

El mejor resultado de KNN se obtuvo con:

| Métrica         |         Resultado |
| --------------- | ----------------: |
| Mejor escenario | Sin ID ni Detalle |
| Mejor K         |                21 |
| MAE             |          $948.804 |
| RMSE            |        $1.397.083 |
| R²              |            0,5627 |

Este resultado mostró que eliminar variables poco útiles para la distancia, como el identificador de persona y el detalle textual, mejoró el rendimiento del modelo KNN.

---

## 11. Comparación de modelos de regresión

Después de KNN, se compararon varios modelos de regresión:

* Baseline con promedio,
* KNN,
* Decision Tree,
* Random Forest,
* Extra Trees,
* Gradient Boosting,
* HistGradientBoosting,
* XGBoost.

El objetivo fue determinar si un modelo más avanzado podía mejorar la predicción de `valor_ingreso`.

---

## 12. Modelo final seleccionado: Gradient Boosting Regressor

El mejor modelo general fue:

**Gradient Boosting Regressor**

Resultados en validación aleatoria:

| Métrica |                Resultado |
| ------- | -----------------------: |
| MAE     |                 $924.683 |
| MSE     | 1.820.394.000.000 aprox. |
| RMSE    |               $1.349.220 |
| R²      |                   0,5921 |

Resultados en validación temporal:

| Métrica |  Resultado |
| ------- | ---------: |
| MAE     |   $962.732 |
| RMSE    | $1.522.477 |
| R²      |     0,5423 |

Interpretación:

* El modelo explica aproximadamente el 59,21% de la variabilidad de `valor_ingreso` en validación aleatoria.
* En validación temporal el rendimiento baja, lo cual es esperable porque predecir un año futuro es más difícil.
* El modelo supera al baseline, KNN, Random Forest y otros modelos probados.
* El modelo funciona mejor para ingresos bajos y medios.
* El modelo presenta mayor dificultad con ingresos atípicamente altos.

Archivo generado:

`comparacion_modelos_avanzados_ingresos.xlsx`

---

## 13. Métricas utilizadas

Para evaluar los modelos se usaron métricas estándar de regresión:

| Métrica | Descripción                                                                                        |
| ------- | -------------------------------------------------------------------------------------------------- |
| MAE     | Error absoluto medio. Mide el promedio de los errores sin importar el signo.                       |
| MSE     | Error cuadrático medio. Penaliza más los errores grandes.                                          |
| RMSE    | Raíz del error cuadrático medio. Está en la misma unidad de la variable objetivo.                  |
| R²      | Coeficiente de determinación. Indica qué proporción de la variabilidad es explicada por el modelo. |

---

## 14. Importancia de variables

Los modelos basados en árboles permitieron revisar la importancia de las variables.

Las variables más influyentes estuvieron relacionadas con:

* `categoria_ingreso_Salario formal`,
* `categoria_ingreso_Rentas`,
* `categoria_ingreso_Rentabilidad de inversiones`,
* `categoria_ingreso_Otros ingresos`,
* variables temporales derivadas como `periodo_ordinal`.

El resultado muestra que la categoría del ingreso es el factor más relevante para estimar `valor_ingreso`.

---

## 15. Conclusiones del modelo

El modelo final seleccionado fue Gradient Boosting Regressor porque obtuvo el mejor desempeño general entre los modelos evaluados.

Aunque se probó XGBoost como alternativa más avanzada, no logró superar significativamente a Gradient Boosting en este dataset. Esto demuestra que un modelo más complejo no siempre garantiza mejores resultados.

El rendimiento final es razonable para un proyecto introductorio, especialmente porque el dataset presenta alta variabilidad y valores atípicos altos en la variable objetivo.

El modelo no debe interpretarse como una solución perfecta, sino como una primera aproximación predictiva útil para analizar y estimar ingresos personales a partir de datos históricos.

---

## Estructura del repositorio

Proyecto-IA-Talentotech/
├── codigo/
├── datos/
│   ├── crudos/
│   │   └── ingresos_personales_crudo.xlsx
│   └── procesados/
│       └── ingresos_personales_limpio_final.xlsx
├── documentos/
│   ├── Brindados/
│   ├── Proyecto IA basico.pdf
│   ├── Proyecto_2_KNN_Ingresos_Personales.docx
│   ├── Regresion-KNN-para-la-prediccion-de-ingresos-personales.pdf
│   ├── Random-Forest-para-la-prediccion-de-ingresos-personales.pdf
│   └── XGBoost-para-la-prediccion-de-ingresos-personales.pdf
├── graficas/
│   ├── ciclo_vida_datos/
│   └── modelo_machine_learning/
│       ├── Version 1/
│       ├── Version 2/
│       ├── Version 3 - Comparacion modelos/
│       └── Version 4 - Modelos avanzados/
├── notebooks/
│   └── ciclo_vida_datos_y_modelo.ipynb
├── reportes/
│   ├── almacenamiento_datasets.xlsx
│   ├── analisis_descriptivo_ingresos.xlsx
│   ├── analisis_diagnostico_ingresos.xlsx
│   ├── resultados_modelo_knn_ingresos.xlsx
│   ├── comparacion_modelos_knn_ingresos.xlsx
│   ├── comparacion_modelos_regresion_ingresos.xlsx
│   └── comparacion_modelos_avanzados_ingresos.xlsx
└── README.md

---

## Contenido de carpetas

### `codigo/`

Carpeta reservada para scripts de Python si el proyecto se modulariza más adelante.

### `datos/crudos/`

Contiene el dataset original generado para la fase de recolección.

### `datos/procesados/`

Contiene el dataset limpio final utilizado para análisis, visualización y modelado.

### `documentos/`

Contiene documentos del proyecto, guías, informes base y presentaciones sobre técnicas de Machine Learning.

### `graficas/ciclo_vida_datos/`

Contiene las visualizaciones generadas durante el análisis descriptivo, diagnóstico y visualización del ciclo de vida de datos.

### `graficas/modelo_machine_learning/`

Contiene las visualizaciones generadas durante el proceso de modelado y comparación de modelos.

### `notebooks/`

Contiene el notebook principal del proyecto:

`ciclo_vida_datos_y_modelo.ipynb`

### `reportes/`

Contiene archivos Excel generados durante el proceso:

* resumen de almacenamiento,
* análisis descriptivo,
* análisis diagnóstico,
* resultados de KNN,
* comparación de modelos,
* comparación de modelos avanzados.

---

## Herramientas utilizadas

* Python
* Google Colab
* pandas
* numpy
* matplotlib
* seaborn
* openpyxl
* scikit-learn
* xgboost
* Excel
* GitHub
* Gamma

---

## Librerías principales

* `pandas`
* `numpy`
* `matplotlib`
* `seaborn`
* `openpyxl`
* `scikit-learn`
* `xgboost`

---

## Integrantes

* Hugo Esteban Barrero García
* Jorge Moncada
