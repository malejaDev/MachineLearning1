# Tarea 2. Gradiente descendente y clasificación de texto

Machine Learning I, Especialización de Big Data y Analytics.

**Autora:** Maria Alejandra Colorado Ríos  
**Docente:** José Daniel Ramírez Soto  
**Entrega:** martes 15 de diciembre de 2026, 11:59 p. m. (hora de Colombia).

El enunciado pide, en el repositorio de la Tarea 1, una carpeta de esta tarea con:

- una carpeta `doc`, con el documento de respuestas, interpretaciones y gráficos;
- una carpeta `src`, con los notebooks y el código utilizado;
- el audio del punto 1.5 en la carpeta de la tarea.

La carpeta se llama `tarea2`, igual que `tarea1`. Dentro quedan `doc` y `src`, como indica el enunciado.

## Qué hay

- [Tarea2_gradiente_NLP_BigData_2026.pdf](doc/Tarea2_gradiente_NLP_BigData_2026.pdf): enunciado de la entrega.
- `doc/`: aquí va el documento con las respuestas, las interpretaciones y los gráficos. Las figuras de apoyo quedan en `doc/figuras/`.
- `src/notebook/`: notebooks y código. Se ejecutan desde esa carpeta.
- `src/notebook/data/senal/`: `train.csv` y `test.csv` de la competencia *Descubrir senal sonido 2026*.
- `src/notebook/data/secop/`: `train.csv` y `test.csv` de la competencia *Clasificar contratos SECOP II 2026*.
- `src/submissions/`: archivos enviados a Kaggle.
- `senal.wav`: audio del punto 1.5. Se genera al ejecutar el notebook y se guarda en esta carpeta.
- [requirements.txt](requirements.txt): dependencias de Python.

Los notebooks previstos son:

- `src/notebook/01_gradiente_descendente.ipynb`: puntos 1.1 a 1.5.
- `src/notebook/02_clasificacion_secop.ipynb`: puntos 2.1 a 2.6.

## Datos

Las dos competencias de Kaggle son restringidas. Hay que unirse con el enlace de invitación del enunciado y descargar los CSV en las carpetas de datos.

| Competencia | Archivos | Métrica | Envío |
| --- | --- | --- | --- |
| Descubrir senal sonido 2026 | `train.csv` (`example_id`, `x`, `TARGET`) y `test.csv` (`example_id`, `x`) | RMSE | Un envío con el mejor modelo, formato `example_id,TARGET` |
| Clasificar contratos SECOP II 2026 | 54.729 contratos de entrenamiento y 23.456 de prueba | F1 macro | Un envío por algoritmo (regresión logística, random forest y LSTM/GRU), formato `id,categoria` |

Hay 5 envíos por día en cada competencia. Al final se seleccionan 2 envíos para el leaderboard privado. El puntaje público de cada envío debe aparecer en el documento. Un resultado sin envío en Kaggle no se califica.

## Cómo reproducir

Todo el trabajo se hace en Python. La semilla queda fija (`random_state`, `np.random.seed`, `tf.random.set_seed`).

```bash
cd tarea2
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

En los puntos que piden hacerlo sin librerías, solo se usan `numpy`, `scipy.sparse` y `pandas`. No se usan `scipy.optimize`, `sklearn`, `torch.autograd` ni equivalentes para ese cálculo. Después sí se puede usar la librería para verificar el resultado.

Cada gráfico y cada tabla lleva una interpretación de 2 a 4 líneas.

## Avance

| Punto | Qué cubre | Estado |
| --- | --- | --- |
| 1.1 | Derivadas parciales de la pérdida respecto a \(a\), \(b\), \(c\) y \(d\). | Pendiente |
| 1.2 | Gradiente descendente por mini-lotes, sin librerías. | Pendiente |
| 1.3 | Función aprendida en los epochs 10, 400, 1000 y 2000, tabla de parámetros y curva de pérdida. | Pendiente |
| 1.4 | Tres learning rates y comparación de las curvas de pérdida. | Pendiente |
| 1.5 | Extrapolación, `senal.wav`, envío a Kaggle y captura del leaderboard. | Pendiente |
| 2.1 | Exploración: vocabulario, ley de Zipf, hapax, longitud, clases y duplicados. | Pendiente |
| 2.2 | Stop words del dominio y palabras más y menos informativas. | Pendiente |
| 2.3 | TF-IDF con numpy y pandas, verificación contra sklearn y fuga de información. | Pendiente |
| 2.4 | Regresión logística, random forest sobre SVD truncado y LSTM o GRU bidireccional. | Pendiente |
| 2.5 | Coeficientes, pares de clases confundidos y clase más difícil. | Pendiente |
| 2.6 | Comparación de validación con el puntaje público y elección de los 2 envíos finales. | Pendiente |
| 3 | Leaderboard privado de las dos competencias. | Pendiente |

## Estructura

```
tarea2/
├── README.md
├── requirements.txt
├── senal.wav
├── doc/
│   ├── Tarea2_gradiente_NLP_BigData_2026.pdf
│   └── figuras/
└── src/
    ├── notebook/
    │   ├── 01_gradiente_descendente.ipynb
    │   ├── 02_clasificacion_secop.ipynb
    │   └── data/
    │       ├── senal/
    │       └── secop/
    └── submissions/
```

`senal.wav` y los dos notebooks aparecen en el árbol como destino de la entrega. Se crean al desarrollar los puntos.
