# Control inteligente de ingresos personales v4

Proyecto final del curso de Inteligencia Artificial de **Talento Tech**.

**Autores:**

* Hugo Barrero
* Jorge Moncada

---

## 1. Descripción general

Este proyecto desarrolla un flujo completo de ciencia de datos e Inteligencia Artificial para analizar y predecir ingresos personales a partir de un dataset sintético tabular con estructura temporal.

El sistema trabaja con ingresos de diferentes personas, fuentes, frecuencias, medios de recepción y características laborales. El objetivo principal es entrenar modelos supervisados capaces de predecir la variable `valor_ingreso`, expresada en pesos colombianos.

La versión 4 del proyecto fue reconstruida desde cero para alinearse mejor con los requerimientos del curso y con las indicaciones del profesor, especialmente el uso de **MAE** como métrica principal de evaluación.

---

## 2. Objetivo del proyecto

Construir un sistema académico de Machine Learning que permita:

* generar un dataset sintético de ingresos personales;
* diagnosticar la calidad de los datos;
* limpiar duplicados, nulos e inconsistencias;
* realizar análisis descriptivo y exploratorio;
* visualizar patrones relevantes;
* entrenar y comparar modelos supervisados de regresión;
* evaluar los modelos usando MAE como métrica principal;
* complementar la evaluación con porcentaje de error y matriz de confusión auxiliar por rangos de ingreso;
* permitir la predicción de un nuevo dato ingresado por el usuario.

---

## 3. Ciclo de vida aplicado

El proyecto sigue un flujo completo de ciencia de datos:

1. **Generación del dataset sintético**
2. **Diagnóstico inicial**
3. **Limpieza de datos**
4. **Validación de calidad**
5. **Análisis exploratorio**
6. **Visualización**
7. **Modelado supervisado**
8. **Evaluación**
9. **Predicción de nuevo dato**
10. **Documentación final**

---

## 4. Dataset

El dataset utilizado es sintético y representa ingresos personales durante el periodo **2023–2025**.

### Datos principales

| Elemento                        |           Valor |
| ------------------------------- | --------------: |
| Registros base generados        |          30.000 |
| Registros crudos con duplicados |          30.600 |
| Registros finales limpios       |          30.065 |
| Personas sintéticas             |           1.854 |
| Periodo temporal                |       2023–2025 |
| Variable objetivo               | `valor_ingreso` |
| Tipo de problema                |       Regresión |

### Columnas principales

El dataset contiene variables personales, laborales, temporales y financieras:

* `fecha_ingreso`
* `identificador_persona`
* `edad_persona`
* `nivel_educativo`
* `experiencia_laboral_anios`
* `tipo_contrato`
* `sector_economico`
* `ingreso_recurrente`
* `frecuencia_ingreso`
* `categoria_ingreso`
* `detalle_ingreso`
* `medio_recepcion`
* `ocupacion_persona`
* `ciudad`
* `anio`
* `mes`
* `trimestre`
* `valor_ingreso`

La variable objetivo es:

```text
valor_ingreso
```

---

## 5. Limpieza y calidad de datos

El dataset crudo fue generado con errores controlados para aplicar técnicas de limpieza de datos:

* registros duplicados;
* valores faltantes;
* inconsistencias de texto;
* formatos de fecha diferentes;
* inconsistencias lógicas entre recurrencia y frecuencia;
* valores atípicos en ingresos.

### Procesos realizados

* Eliminación de duplicados exactos.
* Imputación de valores faltantes.
* Normalización de textos.
* Corrección de fechas.
* Corrección de inconsistencias lógicas.
* Validación de rangos numéricos.
* Conservación de outliers plausibles.

### Resultado final de limpieza

| Validación               | Resultado |
| ------------------------ | --------: |
| Valores nulos            |         0 |
| Duplicados exactos       |         0 |
| Inconsistencias lógicas  |         0 |
| `valor_ingreso` positivo |        Sí |
| `valor_ingreso` numérico |        Sí |
| Fechas normalizadas      |        Sí |

Los outliers altos no fueron eliminados automáticamente porque pueden representar ingresos extraordinarios, salarios altos, rentas o inversiones.

---

## 6. Análisis exploratorio

El análisis exploratorio permitió identificar patrones importantes:

* La variable `valor_ingreso` presenta sesgo a la derecha.
* Existen ingresos altos considerados plausibles.
* La categoría **Salario formal** presenta el mayor ingreso promedio.
* El nivel educativo **Posgrado** se asocia con mayor ingreso promedio.
* Las variables numéricas por sí solas presentan baja correlación con `valor_ingreso`.
* Las variables categóricas son fundamentales para el modelado.

Se generaron visualizaciones sobre:

* distribución de ingresos;
* distribución hasta percentil 99;
* boxplot general;
* boxplot por categoría;
* cantidad de registros por categoría;
* ingreso promedio por categoría;
* ingreso promedio por ocupación;
* ingreso promedio por nivel educativo;
* evolución mensual del ingreso promedio;
* matriz de correlación numérica.

---

## 7. Modelado supervisado

El proyecto se abordó como un problema de **regresión**, ya que se busca predecir un valor numérico en pesos colombianos.

### Variable objetivo

```text
valor_ingreso
```

### Variables usadas

Variables numéricas:

* `edad_persona`
* `experiencia_laboral_anios`
* `anio`
* `mes`
* `trimestre`

Variables categóricas:

* `nivel_educativo`
* `tipo_contrato`
* `sector_economico`
* `ingreso_recurrente`
* `frecuencia_ingreso`
* `categoria_ingreso`
* `detalle_ingreso`
* `medio_recepcion`
* `ocupacion_persona`
* `ciudad`

### Variables excluidas

* `identificador_persona`
* `fecha_ingreso`
* `valor_ingreso`

`identificador_persona` no se usó como predictor directo para evitar que el modelo memorizara personas específicas en lugar de aprender patrones generales.

---

## 8. División de datos

Se utilizó una división temporal:

* **Entrenamiento:** años 2023 y 2024.
* **Prueba:** año 2025.

Esta división es más realista que una división aleatoria, porque simula una predicción sobre ingresos futuros.

---

## 9. Modelos evaluados

Se compararon los siguientes modelos:

1. **DummyRegressor**
   Modelo base usado como referencia.

2. **KNN Regressor**
   Modelo basado en vecinos más cercanos.

3. **Gradient Boosting Regressor**
   Modelo de ensamble basado en árboles secuenciales.

4. **Random Forest Regressor**
   Modelo de ensamble basado en múltiples árboles de decisión.

---

## 10. Métricas de evaluación

La métrica principal fue:

```text
MAE — Mean Absolute Error
```

El MAE fue priorizado porque representa el error promedio absoluto en pesos colombianos, lo cual facilita la interpretación del desempeño del modelo.

También se usaron métricas complementarias:

* RMSE
* R²
* porcentaje de error promedio
* porcentaje de predicciones con error menor o igual al 20%

---

## 11. Resultados de modelos

| Modelo                      |          MAE |         RMSE |      R² | Error <= 20% |
| --------------------------- | -----------: | -----------: | ------: | -----------: |
| DummyRegressor              | 2.289.744,21 | 3.228.725,38 | -0,0617 |       15,40% |
| KNN Regressor               | 1.760.308,77 | 2.447.422,04 |  0,3900 |       23,68% |
| Random Forest Regressor     | 1.674.097,99 | 2.324.425,49 |  0,4497 |       23,56% |
| Gradient Boosting Regressor | 1.647.017,73 | 2.276.043,92 |  0,4724 |       23,91% |

---

## 12. Mejor modelo

El mejor modelo fue:

```text
Gradient Boosting Regressor
```

Fue seleccionado porque obtuvo:

* menor MAE;
* menor RMSE;
* mayor R²;
* mejor porcentaje de predicciones con error menor o igual al 20%.

### Métricas principales del mejor modelo

| Métrica      |            Valor |
| ------------ | ---------------: |
| MAE          | 1.647.017,73 COP |
| RMSE         | 2.276.043,92 COP |
| R²           |           0,4724 |
| Error <= 20% |           23,91% |

---

## 13. Matriz de confusión auxiliar

Aunque el problema principal es de regresión, se construyó una matriz de confusión auxiliar convirtiendo el ingreso en rangos:

* Bajo
* Medio
* Alto

Esta matriz no reemplaza las métricas de regresión. Se usa únicamente como complemento para observar si el modelo clasifica aproximadamente los ingresos en rangos interpretables.

La evaluación principal sigue siendo:

* MAE
* RMSE
* R²
* porcentaje de error

---

## 14. Predicción de un nuevo dato

El sistema permite ingresar un nuevo caso y obtener una predicción de ingreso.

Ejemplo de entrada:

* Edad: 30 años
* Nivel educativo: Universitario
* Experiencia laboral: 6 años
* Tipo de contrato: Indefinido
* Sector económico: Tecnología
* Categoría de ingreso: Salario formal
* Frecuencia: Mensual
* Ciudad: Medellín

Resultado estimado:

| Resultado             |            Valor |
| --------------------- | ---------------: |
| Predicción de ingreso | 6.508.882,52 COP |
| Rango estimado        |             Alto |

---

## 15. Estructura del repositorio

```text
PROYECTO-FINAL-IA-TALENTO-TECH/
│
├── datos/
│   ├── crudos/
│   │   ├── ingresos_personales_crudo_v2.xlsx
│   │   ├── ingresos_personales_crudo_v3.xlsx
│   │   ├── ingresos_personales_crudo_v4.xlsx
│   │   └── ingresos_personales_crudo.xlsx
│   │
│   └── procesados/
│       ├── ingresos_personales_limpio_final_v2.xlsx
│       ├── ingresos_personales_limpio_final_v3.xlsx
│       ├── ingresos_personales_limpio_final_v4.xlsx
│       └── ingresos_personales_limpio_final.xlsx
│
├── documentos/
│   ├── Brindados/
│   ├── Explicaciones/
│   ├── Informe_Compacto_Control_Inteligente_Ingresos_v4.pdf
│   ├── Control-inteligente-de-ingresos-personales.pdf
│   └── Proyecto IA basico.pdf
│
├── graficas/
│   ├── ciclo_vida_datos/
│   │   ├── 01_distribucion_valor_ingreso.png
│   │   ├── 02_distribucion_valor_ingreso_p99.png
│   │   ├── 03_boxplot_valor_ingreso.png
│   │   ├── 04_boxplot_valor_ingreso_por_categoria.png
│   │   ├── 05_cantidad_por_categoria_ingreso.png
│   │   ├── 06_ingreso_promedio_por_categoria.png
│   │   ├── 07_ingreso_promedio_por_ocupacion.png
│   │   ├── 08_ingreso_promedio_por_nivel_educativo.png
│   │   ├── 09_evolucion_ingreso_promedio_mensual.png
│   │   └── 10_mapa_calor_correlacion_numerica.png
│   │
│   └── modelo_machine_learning/
│       └── Modelo/
│           ├── evaluacion_modelos_v4.txt
│           ├── opciones_modelo_v4.json
│           ├── prediccion_nuevo_dato_v4.xlsx
│           └── resumen_modelado_para_informe_v4.xlsx
│
├── notebooks/
│   ├── Datos/
│   └── Modelo/
│
├── reportes/
│   ├── bitacora_correccion_final_v4.txt
│   ├── reporte_analisis_v4.xlsx
│   ├── resumen_analisis_ciclo_vida_v4.txt
│   ├── resumen_visualizaciones_v4.txt
│   └── validacion_final_limpieza_v4.xlsx
│
└── README.md
```

---

## 16. Archivos principales de la versión 4

### Dataset

* `datos/crudos/ingresos_personales_crudo_v4.xlsx`
* `datos/procesados/ingresos_personales_limpio_final_v4.xlsx`

### Reportes

* `reportes/validacion_final_limpieza_v4.xlsx`
* `reportes/reporte_analisis_v4.xlsx`
* `reportes/resumen_analisis_ciclo_vida_v4.txt`
* `reportes/resumen_visualizaciones_v4.txt`

### Gráficas

* `graficas/ciclo_vida_datos/`

### Modelado

* `graficas/modelo_machine_learning/Modelo/evaluacion_modelos_v4.txt`
* `graficas/modelo_machine_learning/Modelo/opciones_modelo_v4.json`
* `graficas/modelo_machine_learning/Modelo/prediccion_nuevo_dato_v4.xlsx`
* `graficas/modelo_machine_learning/Modelo/resumen_modelado_para_informe_v4.xlsx`

### Documentos

* `documentos/Informe_Compacto_Control_Inteligente_Ingresos_v4.pdf`

---

## 17. Conclusiones

* Se desarrolló un flujo completo de ciencia de datos e Inteligencia Artificial.
* El dataset fue generado, limpiado, validado y documentado.
* El problema se abordó correctamente como regresión.
* La métrica principal fue MAE, alineada con las indicaciones del profesor.
* Gradient Boosting Regressor fue el mejor modelo.
* El modelo mejora claramente frente al baseline DummyRegressor.
* La matriz de confusión se usó solamente como análisis auxiliar por rangos de ingreso.
* El sistema permite realizar predicciones para nuevos datos.

---

## 18. Limitaciones

* El dataset es sintético.
* Los ingresos personales tienen alta variabilidad.
* Existen outliers altos plausibles.
* Los ingresos ocasionales son más difíciles de predecir.
* El modelo fue entrenado con datos de 2023 a 2025.
* Las predicciones futuras deben interpretarse con cautela.

---

## 19. Recomendación final

Para la entrega académica se recomienda presentar el modelo **Gradient Boosting Regressor** como modelo final, evaluado principalmente con **MAE** y complementado con **RMSE**, **R²**, porcentaje de error y matriz de confusión auxiliar por rangos de ingreso.

Este enfoque permite explicar el desempeño del modelo en términos técnicos y también en términos comprensibles para la toma de decisiones.
