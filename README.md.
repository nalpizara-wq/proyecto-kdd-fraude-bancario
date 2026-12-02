# Prevención de fraude bancario mediante KDD

## Información académica

- Universidad: Universidad Cenfotec
- Curso: SINF-633 - Análisis Exploratorio de Datos
- Estudiante: Nicole Alpízar Alvarado
- Profesor: Alexander A. Arce Q.
- Año: 2026

## Descripción del proyecto

Este proyecto implementa las cinco etapas del proceso
Knowledge Discovery in Databases (KDD), propuesto por
Fayyad et al. (1996), para identificar patrones asociados
al fraude en transacciones bancarias.

El estudio integra análisis exploratorio, aprendizaje
no supervisado y aprendizaje supervisado.

## Pregunta central

¿Qué patrones permiten distinguir transacciones bancarias
legítimas de fraudulentas, y cómo puede el banco
operacionalizar esos patrones para reducir pérdidas
sin degradar la experiencia del cliente legítimo?

## Dataset

- Archivo: transacciones_bancarias.csv
- Registros: 5,000
- Variables originales: 11
- Transacciones legítimas: 4,891
- Transacciones fraudulentas: 109
- Tasa global de fraude: 2.18%
- Atributos predictivos transformados: 26

El dataset no se incluye en el repositorio público.
Debe obtenerse a partir del material original del curso.

## Metodología

El proyecto desarrolla las cinco etapas del proceso KDD:

1. Selección de datos.
2. Preprocesamiento.
3. Transformación e ingeniería de atributos.
4. Minería de datos.
5. Interpretación y visualización de resultados.

## Algoritmos implementados

### Aprendizaje no supervisado

- K-Means.
- DBSCAN.
- PCA de dos y tres componentes.

### Aprendizaje supervisado

- Modelo base de referencia.
- Regresión logística balanceada.
- Random Forest balanceado.

### Evaluación

- División entrenamiento/prueba: 80/20.
- Muestreo estratificado.
- Semilla aleatoria: 42.
- Validación cruzada estratificada de cinco particiones.
- Pipeline de transformación ajustado sobre entrenamiento.

## Resultados principales

Resultados sobre el conjunto de prueba:

| Métrica | Regresión logística | Random Forest |
|---|---:|---:|
| Accuracy | 83.70% | 99.50% |
| Precision | 10.17% | 94.74% |
| Recall | 81.82% | 81.82% |
| F1-score | 18.09% | 87.80% |
| ROC-AUC | 89.28% | 91.94% |
| Average Precision | 48.93% | 82.63% |
| Verdaderos positivos | 18 | 18 |
| Falsos positivos | 159 | 1 |
| Falsos negativos | 4 | 4 |

Random Forest redujo los falsos positivos en un 99.37%
respecto a la regresión logística en el conjunto de
prueba, utilizando un umbral experimental de 0.50.

La validación cruzada mostró un Recall promedio de
67.84% para Random Forest y 73.40% para la regresión
logística, evidenciando la necesidad de realizar
validaciones adicionales.

## Hallazgos relevantes

- El monto transformado mediante log1p constituye
  el atributo de mayor importancia relativa MDI.
- Los cinco atributos principales concentran
  aproximadamente el 82.49% de la importancia MDI.
- DBSCAN identificó 88 anomalías en entrenamiento,
  de las cuales 26 corresponden a fraudes reales.
- PCA de dos componentes explica el 30.23%
  de la varianza total.
- PCA de tres componentes explica el 44.80%
  de la varianza total.

## Estructura prevista del repositorio

- proyecto_kdd_fraude.ipynb
- requirements.txt
- README.md
- .gitignore
- informe_tecnico.pdf
- presentacion_defensa.pptx
- output/

## Requisitos de ejecución

El entorno utilizado durante el desarrollo corresponde
a Google Colab con Python 3.13.18.

Las versiones de las bibliotecas utilizadas se
documentan en requirements.txt.

## Instrucciones de reproducción

1. Obtener una copia del repositorio.
2. Instalar las dependencias mediante el comando
   pip install -r requirements.txt
3. Obtener el dataset original del curso.
4. Abrir proyecto_kdd_fraude.ipynb en Google Colab.
5. Cargar transacciones_bancarias.csv en el entorno
   de ejecución, según la ruta indicada en el notebook.
6. Ejecutar todas las celdas en orden.
7. Consultar los resultados y las visualizaciones
   generadas en el directorio output.

## Visualizaciones

El proyecto incorpora 23 archivos gráficos PNG
con resolución de 300 DPI, incluyendo:

- Análisis exploratorio de datos.
- Distribución de variables y valores atípicos.
- Matriz de correlación.
- Evaluación de K-Means.
- Visualizaciones PCA.
- Análisis de anomalías mediante DBSCAN.
- Matrices de confusión.
- Curvas ROC y Precision-Recall.
- Importancia de atributos.
- Validación cruzada.
- Dashboard ejecutivo.
- Dashboard técnico KDD.

## Limitaciones

Los resultados corresponden a un estudio académico
sobre un conjunto limitado de transacciones.

La importancia de atributos no establece causalidad.

El desempeño observado no garantiza resultados
equivalentes en un entorno bancario productivo.

Se requiere validación externa y temporal,
calibración de probabilidades, evaluación de costos
operativos y supervisión humana.

## Conclusión

Random Forest constituye la alternativa preliminar
recomendada para apoyar la detección de fraude,
especialmente por su capacidad de reducir falsas
alertas en el conjunto de prueba.

Su implementación productiva requiere evaluaciones
adicionales y mecanismos de monitoreo continuo.

## Referencia metodológica

Fayyad, U., Piatetsky-Shapiro, G., & Smyth, P. (1996).
From data mining to knowledge discovery in databases.
AI Magazine, 17(3), 37-54.

## Uso académico

Proyecto desarrollado con fines académicos para
Universidad Cenfotec.
