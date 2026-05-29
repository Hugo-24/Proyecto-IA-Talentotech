# Proyecto IA Talento Tech

Proyecto final del curso de Inteligencia Artificial - Nivel Explorador de Talento Tech.

## Tema del proyecto

**Control inteligente de ingresos personales**

El proyecto se centra en el ciclo de vida de los datos aplicado al análisis de ingresos personales. La idea principal es construir un dataset, limpiarlo, almacenarlo, analizarlo y visualizarlo para dejarlo preparado para una futura fase de machine learning supervisado.

La variable objetivo del proyecto es:

`valor_ingreso`

Esta variable se encuentra en la última columna del dataset final, ya que será la variable a predecir en la etapa de modelado.

---

## Objetivo general

Desarrollar un proceso de análisis de datos sobre ingresos personales, aplicando las fases principales del ciclo de vida de los datos: recolección, limpieza, almacenamiento, análisis descriptivo, análisis diagnóstico y visualización.

---

## Descripción del proyecto

El proyecto utiliza un dataset sintético de ingresos personales. Este dataset fue creado con errores intencionales para poder practicar procesos de limpieza de datos, tales como:

- eliminación de registros duplicados,
- tratamiento de valores faltantes,
- normalización de textos,
- normalización de fechas,
- validación de la estructura final del dataset.

Después de limpiar los datos, se realizaron análisis descriptivos, diagnósticos y visualizaciones para identificar patrones relacionados con los ingresos personales.

---

## Estructura del dataset final

El dataset limpio final contiene 9 columnas:

| Columna | Descripción |
|---|---|
| `fecha_ingreso` | Fecha del ingreso en formato mensual. |
| `identificador_persona` | Identificador numérico de la persona. |
| `ingreso_recurrente` | Indica si el ingreso es recurrente o no. |
| `frecuencia_ingreso` | Frecuencia con la que se recibe el ingreso. |
| `categoria_ingreso` | Categoría o fuente general del ingreso. |
| `detalle_ingreso` | Descripción específica del ingreso. |
| `medio_recepcion` | Medio por el cual se recibe el ingreso. |
| `ocupacion_persona` | Ocupación o perfil de la persona. |
| `valor_ingreso` | Valor del ingreso en pesos colombianos. Variable objetivo. |

El dataset final conserva `fecha_ingreso` como primera columna y `valor_ingreso` como última columna.

---

## Fases desarrolladas

### 1. Recolección de datos

Se generó un dataset sintético llamado:

`ingresos_personales_crudo.xlsx`

Este archivo contiene 15.000 registros e incluye errores intencionales para practicar limpieza de datos.

Problemas incluidos en el dataset crudo:

- registros duplicados,
- valores faltantes,
- formatos diferentes de fecha,
- inconsistencias de texto,
- valores atípicos en ingresos.

---

### 2. Diagnóstico inicial

Se revisó la calidad inicial del dataset.

Resultados principales:

- 15.000 registros iniciales.
- 400 registros duplicados.
- 1.479 valores faltantes.
- Inconsistencias en columnas categóricas.
- Diferentes formatos en `fecha_ingreso`.
- Valores atípicos en `valor_ingreso`.

---

### 3. Limpieza de datos

Durante la limpieza se realizaron los siguientes procesos:

- eliminación de duplicados con `drop_duplicates()`,
- normalización de texto en columnas categóricas,
- normalización de fechas,
- imputación de valores faltantes en variables categóricas usando la moda,
- reemplazo de detalles faltantes por `Sin detalle`,
- eliminación de registros sin `valor_ingreso`, por tratarse de la variable objetivo.

Resultado final:

- 14.483 registros.
- 9 columnas.
- 0 valores nulos.
- 0 registros duplicados.

Archivo final:

`ingresos_personales_limpio_final.xlsx`

---

### 4. Almacenamiento

Se organizó el almacenamiento de los datasets en dos etapas principales:

- dataset crudo,
- dataset limpio final.

También se generó un archivo de resumen:

`almacenamiento_datasets.xlsx`

Este archivo documenta la diferencia entre la base cruda y la base limpia final.

---

### 5. Análisis descriptivo

Se realizó un análisis descriptivo de la variable objetivo `valor_ingreso` y de las variables categóricas.

Algunos resultados:

| Métrica | Valor aproximado |
|---|---:|
| Media | $2.166.251 |
| Mediana | $1.371.843 |
| Moda | $47.367 |
| Mínimo | $10.146 |
| Máximo | $43.809.340 |
| Desviación estándar | $2.315.734 |

Hallazgos principales:

- La media es mayor que la mediana, lo que indica presencia de ingresos altos que elevan el promedio.
- Existen valores atípicos importantes.
- La categoría más frecuente es `Salario formal`.
- La ocupación más frecuente es `Mixto`.
- La frecuencia más común es `Ocasional`.

Archivo generado:

`analisis_descriptivo_ingresos.xlsx`

---

### 6. Análisis diagnóstico

Se revisaron relaciones entre las variables y `valor_ingreso`.

Se aplicaron:

- matrices de correlación,
- correlación de Pearson,
- correlación de Spearman,
- tablas cruzadas,
- agrupaciones por categoría, ocupación y frecuencia.

Hallazgos principales:

- `categoria_ingreso` mostró una relación importante con `valor_ingreso`.
- Las variables temporales mostraron una relación débil con el ingreso.
- `Salario formal` y `Rentas` presentaron ingresos promedio altos.
- `Empleado formal` fue la ocupación con mayor ingreso promedio.
- Las frecuencias `Quincenal` y `Mensual` se asociaron con mayores ingresos promedio.

Archivo generado:

`analisis_diagnostico_ingresos.xlsx`

---

### 7. Visualización

Se generaron gráficas para interpretar mejor los datos.

Visualizaciones generadas:

- distribución de ingresos,
- boxplot de ingresos,
- registros por categoría,
- ingreso total por categoría,
- ingreso promedio por categoría,
- ingreso promedio por ocupación,
- ingreso total por frecuencia,
- ingreso total por mes,
- ingreso total por año,
- mapa de calor entre categoría y ocupación.

Hallazgos visuales:

- La distribución de ingresos tiene asimetría hacia la derecha.
- Existen valores atípicos superiores a $40.000.000.
- La mayoría de registros se concentra por debajo de $5.000.000.
- `Salario formal` concentra el mayor ingreso total y promedio.
- `Empleado formal` presenta el mayor ingreso promedio.
- El año 2024 registra el mayor ingreso total.

---

## Análisis causal

No se aplicó análisis causal como fase principal porque el dataset es sintético y observacional.

No existe:

- una intervención real,
- un grupo control,
- un grupo tratado definido desde el diseño,
- ni una comparación formal antes/después.

Por esta razón, las relaciones encontradas se interpretan como asociaciones y no como causalidad.

El análisis causal queda planteado como una posible extensión futura si se cuenta con datos recolectados bajo un diseño experimental o cuasi-experimental.

---

## Estructura del repositorio

```text
Proyecto-IA-Talentotech/
├── codigo/
├── datos/
│   ├── crudos/
│   └── procesados/
├── documentos/
├── graficas/
├── notebooks/
├── reportes/
└── README.md