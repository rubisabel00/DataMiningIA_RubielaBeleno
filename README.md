# DataMiningIA_RubielaBeleno

## Proyecto: Minería de Datos con IA

Este proyecto desarrolla un proceso de minería de datos apoyado por inteligencia artificial, desde la formulación de una pregunta de análisis hasta la generación de visualizaciones, aplicación de un modelo predictivo y redacción de conclusiones.

El análisis se realiza sobre el dataset **Student Performance**, específicamente el archivo `student-mat.csv`, que contiene información demográfica, familiar, social y académica de estudiantes.

---

## 1. Objetivo

Analizar los factores que influyen en el rendimiento académico final de los estudiantes, utilizando técnicas de minería de datos e inteligencia artificial para preparar, explorar, visualizar y modelar la información.

---

## 2. Pregunta central

**¿Qué factores influyen más en que un estudiante apruebe o repruebe la asignatura de Matemáticas?**

---

## 3. Hipótesis inicial

Los estudiantes con mejor desempeño en los periodos anteriores, mayor tiempo de estudio, menor cantidad de ausencias y menos materias perdidas previamente tienen mayor probabilidad de aprobar la asignatura.

---

## 4. Fuente de los datos

- **Nombre del dataset:** Student Performance
- **Archivo usado:** `student-mat.csv`
- **Fuente:** UCI Machine Learning Repository
- **URL directa del archivo:** `https://archive.ics.uci.edu/ml/machine-learning-databases/00320/student-mat.csv`
- **Formato:** CSV separado por punto y coma `;`
- **Cantidad de registros:** 395 filas
- **Cantidad de variables originales:** 33 columnas

---

## 5. Descripción general del dataset

El dataset contiene variables relacionadas con estudiantes de educación secundaria. Algunas de las variables más importantes son:

| Variable | Descripción |
|---|---|
| `school` | Colegio del estudiante |
| `sex` | Sexo del estudiante |
| `age` | Edad |
| `address` | Tipo de residencia: urbana o rural |
| `studytime` | Tiempo de estudio semanal |
| `failures` | Número de materias perdidas previamente |
| `schoolsup` | Apoyo educativo adicional |
| `famsup` | Apoyo familiar |
| `internet` | Acceso a internet en casa |
| `absences` | Número de ausencias |
| `G1` | Nota del primer periodo |
| `G2` | Nota del segundo periodo |
| `G3` | Nota final |

---

## 6. Preparación y limpieza de datos

Durante la preparación de los datos se realizaron las siguientes acciones:

1. Carga del dataset desde la fuente pública.
2. Revisión del tamaño del dataset.
3. Identificación de valores nulos.
4. Identificación de registros duplicados.
5. Eliminación de duplicados, en caso de existir.
6. Creación de una nueva variable objetivo llamada `estado`.
7. Clasificación de los estudiantes como:
   - `Aprobado`, si `G3 >= 10`.
   - `Reprobado`, si `G3 < 10`.
8. Exportación del dataset limpio como `student-mat-limpio.csv`.

---

## 7. Técnica de minería de datos aplicada

La técnica seleccionada fue **clasificación supervisada**, ya que el objetivo es predecir si un estudiante aprueba o reprueba.

Se utilizó el modelo:

- **Random Forest Classifier**

Este modelo permite trabajar con variables numéricas y categóricas, además de entregar una aproximación de la importancia de las variables en la predicción.

---

## 8. Variables usadas en el modelo

La variable objetivo fue:

```text
estado
```

Las variables predictoras fueron todas las columnas disponibles excepto:

```text
G3
estado
```

Esto permite predecir la aprobación o reprobación a partir de información académica, social, familiar y demográfica.

---

## 9. Visualizaciones generadas

El notebook genera las siguientes visualizaciones:

1. Distribución de estudiantes aprobados y reprobados.
2. Relación entre ausencias y nota final.
3. Relación entre nota del segundo periodo y nota final.
4. Promedio de nota final según tiempo de estudio.
5. Matriz de confusión del modelo.
6. Gráfico de importancia de variables.

---

## 10. Resultados esperados

Al ejecutar el notebook, se espera identificar que variables como `G2`, `G1`, `failures`, `absences` y `studytime` pueden tener una relación importante con el rendimiento final del estudiante.

Los resultados exactos pueden variar ligeramente según la partición de datos de entrenamiento y prueba.

---

## 11. Conclusiones

El análisis permite concluir que el rendimiento académico final no depende de una sola variable, sino de la combinación de factores académicos, personales y sociales.

En particular, las notas de periodos anteriores, la cantidad de materias perdidas previamente, el tiempo de estudio y las ausencias pueden ayudar a identificar estudiantes con mayor riesgo académico.

Estos hallazgos pueden ser útiles para proponer estrategias de acompañamiento, seguimiento académico y acciones preventivas para mejorar el desempeño estudiantil.

---

## 12. Limitaciones

- El dataset contiene menos de 500 registros, por lo que el modelo debe interpretarse como un ejercicio académico.
- Los datos pertenecen a un contexto educativo específico y no necesariamente representan a todos los estudiantes.
- Algunas variables sociales o familiares pueden requerir interpretación cuidadosa para evitar conclusiones injustas o sesgadas.
- El modelo no debe usarse como única herramienta para tomar decisiones académicas sobre los estudiantes.

---

## 13. Recomendaciones futuras

- Comparar varios modelos de clasificación, como árbol de decisión, regresión logística y Random Forest.
- Ampliar el dataset con información de otros cursos o instituciones.
- Incluir variables relacionadas con participación, asistencia real y entrega de actividades.
- Crear un tablero visual para facilitar la interpretación de los resultados.
- Validar los hallazgos con docentes o expertos del contexto educativo.

---

## 14. Uso de inteligencia artificial en el proyecto

La inteligencia artificial fue utilizada como apoyo para:

- Refinar la pregunta de investigación.
- Seleccionar variables relevantes.
- Proponer hipótesis iniciales.
- Sugerir técnicas de minería de datos.
- Apoyar la construcción del código en Python.
- Interpretar visualizaciones y resultados.
- Redactar conclusiones y recomendaciones.

---

## 15. Estructura sugerida del repositorio

```text
DataMiningIA_RubielaBeleno/
│
├── README.md
├── proyecto_mineria_datos_ia.ipynb
├── data/
│   ├── student-mat.csv
│   └── student-mat-limpio.csv
└── enlace_video.txt
```

---

## 16. Video explicativo

El video debe durar entre 2 y 3 minutos y puede explicar:

1. El objetivo del proyecto.
2. La pregunta central.
3. El dataset utilizado.
4. El proceso de limpieza.
5. Las visualizaciones principales.
6. La técnica de clasificación aplicada.
7. Los principales hallazgos.
8. Cómo la IA apoyó el desarrollo del proyecto.

---

## 17. Herramientas utilizadas

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab o Jupyter Notebook
- GitHub

---

## 18. Instrucciones para ejecutar

1. Abrir el archivo `proyecto_mineria_datos_ia.ipynb` en Google Colab o Jupyter Notebook.
2. Ejecutar las celdas en orden.
3. El notebook descargará automáticamente el dataset desde la fuente pública.
4. El notebook creará la carpeta `data/` y guardará:
   - `student-mat.csv`
   - `student-mat-limpio.csv`
5. Revisar las gráficas, métricas y conclusiones generadas.
