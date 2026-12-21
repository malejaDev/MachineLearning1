# Tarea 2. Gradiente descendente y clasificación de texto

Machine Learning I, Especialización de Big Data y Analytics.

**Autora:** Maria Alejandra Colorado Ríos  
**Docente:** José Daniel Ramírez Soto  
**Entrega:** martes 15 de diciembre de 2026, 11:59 p. m. (hora de Colombia).

El enunciado pide, en el repositorio de la Tarea 1, una carpeta de esta tarea con:

- una carpeta `doc`, con el documento de respuestas, interpretaciones y gráficos;
- una carpeta `src`, con los notebooks y el código utilizado;
- el audio del punto 1.5 en la carpeta de la tarea.

La carpeta se llama `tarea2`. El documento con las respuestas es el PDF de `doc/`. Los dos notebooks están en `src/notebook/` y se ejecutan desde esa carpeta.

## Qué hay

- [Tarea2_gradiente_NLP_BigData_2026.pdf](doc/Tarea2_gradiente_NLP_BigData_2026.pdf): documento de la entrega. Incluye el enunciado, las derivadas del punto 1.1, las interpretaciones y los puntajes públicos de Kaggle.
- `doc/figuras/`: gráficas del punto 1. El notebook de la señal las vuelve a guardar ahí al ejecutarse.
- `src/notebook/01_gradiente_descendente.ipynb`: puntos 1.2 a 1.5.
- `src/notebook/02_clasificacion_secop.ipynb`: puntos 2.1 a 2.4, incluida la experimentación adicional. Los numerales 2.5 y 2.6 están redactados en el PDF.
- `src/notebook/data/senal/`: `train.csv`, `test.csv` y `sample_submission.csv` de *Descubrir senal sonido 2026*.
- `src/notebook/data/secop/`: `train.csv`, `test.csv` y `sample_submission.csv` de *Clasificar contratos SECOP II 2026*.
- `src/notebook/resultados/secop/`: métricas, matrices por clase y los tres envíos de SECOP.
- `src/notebook/resultados/secop/optimizacion/`: validación cruzada de la experimentación adicional y los dos envíos del ensamble.
- `src/submissions/senal/submission.csv`: predicciones del punto 1.5, formato `example_id,TARGET`.
- `senal.wav`: audio del punto 1.5. Tiene 44.100 Hz, muestras `float32` y 50.266 valores, el mismo largo del intervalo pedido.
- [requirements.txt](requirements.txt): dependencias de Python.

## Datos

Las dos competencias de Kaggle son restringidas. Los CSV ya están en `src/notebook/data/senal/` y `src/notebook/data/secop/`. El enlace de invitación de cada una está en el documento.

| Competencia | Archivos | Métrica | Envío |
| --- | --- | --- | --- |
| Descubrir senal sonido 2026 | `train.csv` (`example_id`, `x`, `TARGET`) y `test.csv` (`example_id`, `x`) | RMSE | Un envío con el mejor modelo, formato `example_id,TARGET` |
| Clasificar contratos SECOP II 2026 | 54.729 contratos de entrenamiento y 23.456 de prueba | F1 macro | Un envío por algoritmo (regresión logística, random forest y GRU), formato `id,categoria` |

## Resultados que quedaron registrados

La señal obtuvo un RMSE público de **0,24938**. El archivo de envío tiene 50.266 filas, las columnas `example_id` y `TARGET`, y los mismos identificadores que `sample_submission.csv`.

En SECOP, la partición usada por todos los modelos es 43.783 contratos de entrenamiento y 10.946 de validación. Los grupos de textos equivalentes no se comparten entre las dos partes. El F1 macro de validación sale de esa partición. El F1 público es el que devolvió Kaggle.

| Envío | F1 macro de validación | F1 macro público |
| --- | --- | --- |
| Regresión logística | 0,7217 | 0,72475 |
| GRU bidireccional | 0,6699 | 0,67289 |
| Random forest + SVD | 0,6201 | 0,62520 |
| Ensamble, entrenado con el 80 % | 0,7578 | 0,75888 |
| Ensamble, reentrenado con el 100 % | No aplica: ya no queda validación aparte | 0,76682 |

En el documento, la selección para el leaderboard privado es el ensamble entrenado con el 80 % (0,75888) y la regresión logística (0,72475). El ensamble reentrenado con todos los contratos etiquetados obtuvo el F1 público más alto (0,76682).

Los cinco CSV de SECOP tienen 23.456 filas, columnas `id,categoria`, las 15 categorías y el mismo orden de identificadores que `sample_submission.csv`.

## Cómo reproducir

Todo el trabajo se hace en Python. La semilla queda fija en 42 (`random_state`, `np.random.seed`, `tf.random.set_seed`).

```bash
cd tarea2
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

En los puntos que piden hacerlo sin librerías, solo se usan `numpy`, `scipy.sparse` y `pandas`. No se usan `scipy.optimize`, `sklearn`, `torch.autograd` ni equivalentes para ese cálculo. Después sí se usa la librería para verificar el resultado. En el punto 2.3, la diferencia máxima entre el TF-IDF manual y `TfidfVectorizer` fue 2,22 × 10⁻¹⁶.

Hay que ejecutar los notebooks desde `src/notebook/`, porque buscan `data/senal/` y `data/secop/` a partir de esa carpeta. La GRU necesita TensorFlow. Cada gráfico y cada tabla del documento lleva una interpretación.

## Avance

| Punto | Qué cubre | Estado |
| --- | --- | --- |
| 1.1 | Derivadas parciales de la pérdida respecto a \(a\), \(b\), \(c\) y \(d\). | En el documento |
| 1.2 | Gradiente descendente por mini-lotes, sin librerías. | En el notebook de la señal |
| 1.3 | Función aprendida en los epochs 10, 400, 1000 y 2000, tabla de parámetros y curva de pérdida. | En el notebook de la señal y en `doc/figuras/` |
| 1.4 | Tres learning rates y comparación de las curvas de pérdida. | En el notebook de la señal y en `doc/figuras/` |
| 1.5 | Extrapolación, `senal.wav`, archivo de envío y captura del puntaje público. | Audio, envío y RMSE público 0,24938 en el documento |
| 2.1 | Exploración: vocabulario, ley de Zipf, hapax, longitud, clases y duplicados. | En el notebook de SECOP y en el documento |
| 2.2 | Stop words del dominio y palabras más y menos informativas. | En el notebook de SECOP y en el documento |
| 2.3 | TF-IDF con numpy y pandas, verificación contra sklearn y fuga de información. | En el notebook de SECOP y en el documento |
| 2.4 | Regresión logística, random forest sobre SVD truncado y GRU bidireccional. | En el notebook de SECOP y en el documento |
| 2.5 | Coeficientes, pares de clases confundidos y clase más difícil. | Redactado en el documento. El notebook deja los modelos listos y no tiene una sección propia con ese análisis |
| 2.6 | Comparación de validación con el puntaje público y elección de los 2 envíos finales. | Puntajes en el notebook y en las tablas de `resultados/`. La justificación de la selección está en el documento |
| 3 | Leaderboard privado de las dos competencias. | Depende de la selección hecha en Kaggle. El documento registra qué dos envíos de SECOP quedaron elegidos |

## Estructura

```
tarea2/
├── README.md
├── requirements.txt
├── senal.wav
├── doc/
│   ├── Tarea2_gradiente_NLP_BigData_2026.pdf
│   └── figuras/
│       ├── 1_2_senal_entrenamiento.png
│       ├── 1_2_senal_suavizada.png
│       ├── 1_3_evolucion_funcion.png
│       ├── 1_3_curva_perdida.png
│       ├── 1_3_tendencia_perdida.png
│       ├── 1_4_learning_rates.png
│       └── 1_5_extrapolacion.png
└── src/
    ├── notebook/
    │   ├── 01_gradiente_descendente.ipynb
    │   ├── 02_clasificacion_secop.ipynb
    │   ├── data/
    │   │   ├── senal/
    │   │   └── secop/
    │   └── resultados/
    │       └── secop/
    │           ├── comparacion_modelos_24.csv
    │           ├── metricas_clase_baseline.csv
    │           ├── metricas_clase_regresion_logistica.csv
    │           ├── metricas_clase_random_forest_svd.csv
    │           ├── metricas_clase_gru_bidireccional.csv
    │           ├── submission_regresion_logistica.csv
    │           ├── submission_random_forest_svd.csv
    │           ├── submission_gru_bidireccional.csv
    │           └── optimizacion/
    │               ├── comparacion_experimentos.csv
    │               ├── comparacion_por_categoria.csv
    │               ├── cv_lineales.csv
    │               ├── cv_representaciones.csv
    │               ├── registro_envios_optimizacion.csv
    │               ├── submission_optimizacion_train80.csv
    │               └── submission_optimizacion_train100.csv
    └── submissions/
        └── senal/
            └── submission.csv
```
