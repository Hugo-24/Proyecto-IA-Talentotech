# Proyecto IA Talento Tech

Proyecto final del curso de Inteligencia Artificial - Nivel Explorador de Talento Tech.

## Nombre del proyecto

**Control inteligente de ingresos personales**

## Integrantes

* Hugo Esteban Barrero García
* Jorge Moncada

---

## Descripción general

Este proyecto aplica el ciclo de vida de los datos y técnicas de Machine Learning supervisado para analizar y predecir ingresos personales.

La idea principal es construir un sistema que permita estimar el valor de un ingreso personal a partir de variables como:

* recurrencia del ingreso,
* frecuencia,
* categoría,
* ocupación,
* fecha,
* e historial de la persona.

El proyecto diferencia entre ingresos recurrentes y ocasionales. Los ingresos recurrentes pueden usarse para proyección futura, mientras que los ingresos ocasionales se interpretan como eventos individuales y no deben asumirse como ingresos fijos.

---

## Objetivo general

Desarrollar un sistema académico de predicción de ingresos personales aplicando limpieza de datos, análisis exploratorio, visualización, modelos de Machine Learning supervisado y una lógica híbrida basada en recurrencia.

---

## Dataset utilizado

Se generó un dataset sintético de ingresos personales con errores controlados para practicar limpieza de datos y modelado.

El dataset crudo contiene registros con:

* duplicados,
* valores nulos,
* inconsistencias de texto,
* variaciones en formatos de fecha,
* inconsistencias entre recurrencia y frecuencia.

Después de la limpieza se obtuvo un dataset final listo para análisis y modelado.

---

## Columnas del dataset

| Columna                 | Descripción                                                |
| ----------------------- | ---------------------------------------------------------- |
| `fecha_ingreso`         | Fecha del ingreso en formato mensual.                      |
| `identificador_persona` | Identificador sintético de la persona.                     |
| `ingreso_recurrente`    | Indica si el ingreso es recurrente o no.                   |
| `frecuencia_ingreso`    | Frecuencia del ingreso: mensual, anual u ocasional.        |
| `categoria_ingreso`     | Categoría o fuente principal del ingreso.                  |
| `detalle_ingreso`       | Descripción específica del ingreso.                        |
| `medio_recepcion`       | Medio por el cual se recibe el ingreso.                    |
| `ocupacion_persona`     | Ocupación o perfil de la persona.                          |
| `valor_ingreso`         | Valor del ingreso en pesos colombianos. Variable objetivo. |

La variable objetivo del proyecto es:

`valor_ingreso`

---

## Ciclo de vida aplicado

El proyecto se desarrolló siguiendo estas etapas:

1. Recolección/generación de datos.
2. Diagnóstico inicial.
3. Limpieza de datos.
4. Almacenamiento.
5. Análisis descriptivo.
6. Visualización.
7. Modelado con Machine Learning supervisado.
8. Evaluación de métricas.
9. Construcción de un sistema híbrido.
10. Documentación final.

---

## Limpieza de datos

Durante la limpieza se realizaron los siguientes procesos:

* eliminación de duplicados,
* normalización de nombres de columnas,
* normalización de textos,
* corrección de fechas,
* tratamiento de valores nulos,
* corrección de coherencia entre recurrencia y frecuencia,
* validación de valores positivos en `valor_ingreso`,
* organización final de columnas.

Archivos principales:

* `ingresos_personales_crudo_v3.xlsx`
* `ingresos_personales_limpio_final_v3.xlsx`
* `reporte_limpieza_ingresos_v3.xlsx`

---

## Modelos evaluados

Para la versión final se evaluaron dos modelos principales de Machine Learning:

1. **KNN**
2. **Gradient Boosting**

Estos modelos fueron escogidos porque fueron técnicas trabajadas y expuestas durante el curso.

Además, se agregó una regla histórica para ingresos recurrentes y se construyó un sistema híbrido.

---

## ¿Qué es el sistema híbrido?

El sistema híbrido combina:

1. **Modelo de Machine Learning**
2. **Regla histórica por persona**
3. **Lógica de advertencia para ingresos ocasionales**

La lógica es:

* Si la persona tiene historial de un ingreso recurrente, se usa ese historial como referencia fuerte.
* Si no hay historial suficiente, se usa el modelo de Machine Learning.
* Si el ingreso es ocasional, se estima como evento individual, pero no se proyecta como ingreso fijo.

---

## Resultados principales

| Método            | RMSE aproximado |     R² | % de predicciones con error ≤ 20% |
| ----------------- | --------------: | -----: | --------------------------------: |
| KNN               |      $1.033.015 | 0,8174 |                            74,86% |
| Gradient Boosting |      $1.644.329 | 0,5373 |                            78,19% |
| Regla histórica   |      $1.246.456 | 0,7341 |                            86,60% |
| Sistema híbrido   |      $1.246.055 | 0,7343 |                            86,60% |

---

## Interpretación de resultados

El modelo KNN obtuvo el mejor desempeño como modelo puro de Machine Learning, con el mayor R² y menor RMSE entre los modelos entrenados.

Sin embargo, el sistema híbrido obtuvo el mejor comportamiento operativo porque logró el mayor porcentaje de predicciones dentro de un error menor o igual al 20%.

Esto muestra que, para ingresos recurrentes, el historial de la persona es una referencia muy importante. Por eso el sistema combina Machine Learning con una regla histórica basada en la recurrencia.

---

## Métricas utilizadas

| Métrica       | Descripción                                                           |
| ------------- | --------------------------------------------------------------------- |
| MAE           | Error absoluto medio. Mide el error promedio sin considerar el signo. |
| MSE           | Error cuadrático medio. Penaliza más los errores grandes.             |
| RMSE          | Raíz del error cuadrático medio. Está en la misma unidad del ingreso. |
| R²            | Mide qué proporción de la variabilidad explica el modelo.             |
| MAPE          | Error porcentual absoluto medio.                                      |
| SMAPE         | Error porcentual simétrico.                                           |
| WAPE          | Error absoluto ponderado porcentual.                                  |
| % error ≤ 20% | Porcentaje de predicciones con error menor o igual al 20%.            |

---

## Estructura del repositorio

```text
Proyecto-IA-Talentotech/
├── codigo/
├── datos/
│   ├── crudos/
│   │   └── ingresos_personales_crudo_v3.xlsx
│   └── procesados/
│       └── ingresos_personales_limpio_final_v3.xlsx
├── documentos/
│   ├── Brindados/
│   ├── Explicaciones/
│   └── Proyecto IA basico.pdf
├── graficas/
│   ├── ciclo_vida_datos/
│   └── modelo_machine_learning/
│       └── hibrido_v3/
├── modelo/
│   ├── modelo_knn_v3.pkl
│   ├── modelo_gradient_boosting_v3.pkl
│   └── opciones_modelo_hibrido_v3.json
├── notebooks/
│   └── ciclo_vida_datos_y_modelo.ipynb
├── reportes/
│   ├── reporte_limpieza_ingresos_v3.xlsx
│   ├── resultados_modelo_hibrido_v3.xlsx
│   └── evaluacion_adicional_modelo_hibrido_v3.txt
└── README.md
```

---

## Contenido de carpetas

### `datos/crudos/`

Contiene el dataset original generado con errores controlados.

### `datos/procesados/`

Contiene el dataset limpio final usado para análisis y modelado.

### `documentos/`

Contiene guías, documentos base, explicaciones de técnicas y documentos del proyecto.

### `graficas/ciclo_vida_datos/`

Contiene las gráficas del análisis exploratorio y visualización de datos.

### `graficas/modelo_machine_learning/hibrido_v3/`

Contiene las gráficas del modelo híbrido final.

### `modelo/`

Contiene los modelos entrenados y las opciones válidas para futuras predicciones.

### `notebooks/`

Contiene el notebook principal del proyecto.

### `reportes/`

Contiene reportes de limpieza, resultados de modelos y evaluación adicional.

---

## Archivos principales

| Archivo                                      | Descripción                                       |
| -------------------------------------------- | ------------------------------------------------- |
| `ingresos_personales_crudo_v3.xlsx`          | Dataset crudo generado con errores controlados.   |
| `ingresos_personales_limpio_final_v3.xlsx`   | Dataset limpio final.                             |
| `reporte_limpieza_ingresos_v3.xlsx`          | Reporte de limpieza de datos.                     |
| `resultados_modelo_hibrido_v3.xlsx`          | Resultados del modelo híbrido.                    |
| `evaluacion_adicional_modelo_hibrido_v3.txt` | Evaluación adicional e interpretación del modelo. |
| `modelo_knn_v3.pkl`                          | Modelo KNN entrenado.                             |
| `modelo_gradient_boosting_v3.pkl`            | Modelo Gradient Boosting entrenado.               |
| `opciones_modelo_hibrido_v3.json`            | Opciones válidas para variables categóricas.      |

---

## Herramientas utilizadas

* Python
* Google Colab
* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn
* openpyxl
* joblib
* GitHub
* Excel
* Gamma

---

## Conclusión

El proyecto permitió aplicar de forma práctica el ciclo de vida de los datos y el entrenamiento de modelos supervisados de Machine Learning.

El mejor modelo puro fue KNN, pero el mejor enfoque funcional fue el sistema híbrido, ya que combina el historial recurrente de la persona con modelos de Machine Learning.

El sistema no debe interpretarse como una predicción financiera perfecta, sino como una herramienta académica funcional para estimar ingresos personales y demostrar el uso de técnicas de inteligencia artificial aplicadas a datos tabulares.
