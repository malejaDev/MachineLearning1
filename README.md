# Machine Learning I

Repositorio de **Maria Alejandra Colorado Ríos** para Machine Learning I, Especialización de Big Data y Analytics.

Aquí se guardan las entregas de la materia. Cada una tiene su carpeta y su README.

**Docente:** José Daniel Ramírez Soto  
**Periodo:** 2026-02  
**Repositorio:** [malejaDev/MachineLearning1](https://github.com/malejaDev/MachineLearning1)

## Entregas

| Carpeta | Contenido |
| --- | --- |
| [tarea1](tarea1/) | Tarea 1. Exploración de datos, PCA, regresión y productos de Amazon. El detalle de cada punto está en su README. |
| [parcial](parcial/) | Parcial. Simulador de anuncios de electrodomésticos: una CNN clasifica la imagen, una LSTM y una regresión logística clasifican el texto, y un Random Forest estima si el post superará la tasa de interacción de su cuenta. El enunciado está en [ENUNCIADO.md](parcial/ENUNCIADO.md). El desarrollo va en [notebooks/parcial.ipynb](parcial/notebooks/parcial.ipynb). |
| [tarea2](tarea2/) | Tarea 2. Gradiente descendente de una señal y clasificación de contratos SECOP II. El punto 1 está en [01_gradiente_descendente.ipynb](tarea2/src/notebook/01_gradiente_descendente.ipynb). El punto 2 está en [02_clasificacion_secop.ipynb](tarea2/src/notebook/02_clasificacion_secop.ipynb). Las respuestas y los puntajes públicos están en el PDF de `tarea2/doc/`. El detalle está en su README. |

## Cómo se organiza cada entrega

La Tarea 1 tiene esta forma:

- `README.md` dice qué hay en esa carpeta.
- `docs/` guarda el documento de la entrega y las tablas.
- `src/notebook/` guarda el notebook que reproduce el análisis.
- `src/notebook/data/` guarda los datos que el notebook lee desde su carpeta. En la tarea 1 están las caras y el archivo de productos de Amazon.

La Tarea 2 sigue el enunciado:

- `README.md` dice qué hay en esa carpeta, los puntajes registrados y el avance de cada punto.
- `doc/` guarda el PDF con el enunciado, las respuestas y las interpretaciones. Las gráficas del punto 1 están en `doc/figuras/`.
- `src/notebook/` guarda los dos notebooks. Se ejecutan desde esa carpeta.
- `src/notebook/data/senal/` y `src/notebook/data/secop/` guardan los CSV de las dos competencias.
- `src/notebook/resultados/secop/` guarda las métricas y los envíos de SECOP.
- `src/submissions/senal/submission.csv` es el envío del punto 1.5.
- `senal.wav` es el audio del punto 1.5 y queda en la carpeta de la tarea.

El parcial trae la estructura del proyecto del curso:

- `app.py` es el simulador. Se abre desde `parcial/` con el entorno de `requirements.txt` y `streamlit run app.py`.
- `notebooks/parcial.ipynb` es el notebook de la entrega. `notebooks/plantilla_parcial.ipynb` queda como guía.
- `data/` guarda las imágenes, los textos y los posts.
- `modelos/entrenados/` es donde se guardan los modelos ya entrenados.
- `entrega/` es donde quedan las predicciones y la presentación.
