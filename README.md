# Predicción de precios de gemas con Machine Learning

[![Licencia: MIT](https://img.shields.io/badge/licencia-MIT-green)](LICENSE)

Proyecto final de la parte de Machine Learning de **Proyectos II** (2º de Ingeniería del Software, U-TAD), con el profesor Carl McBride Ellis.

El objetivo es predecir el **precio de gemas de circonita cúbica** a partir de sus características físicas y de calidad. Es una competición de Kaggle de la clase, la [U-Tad Proyectos II 2026: Precios de gemas](https://www.kaggle.com/competitions/u-tad-proyectos-ii-2026-precios-de-gemas). La métrica es el **RMSE**. Quedé en el **puesto 10 de 61** participantes.

## Contenido

| Archivo | Descripción |
| --- | --- |
| [`precios-de-gemas.ipynb`](precios-de-gemas.ipynb) | Notebook completo, con las salidas y gráficas ya ejecutadas |

## Datos

Cada gema tiene estas variables:

- `carat`: peso en quilates.
- `cut`: calidad del corte (Fair < Good < Very Good < Premium < Ideal).
- `color`: de D (mejor) a J (peor).
- `clarity`: de FL (sin inclusiones) a I3.
- `depth`, `table`: proporciones de la gema, en porcentaje.
- `x`, `y`, `z`: largo, ancho y alto en mm.
- `price`: variable objetivo.

> Los archivos de datos (`dataset.csv`, `test.csv`, `sample_submission.csv`) **no están en este repositorio**. Son de una competición privada, solo para alumnos de U-TAD, y sus normas no permiten redistribuirlos.

## Proceso

1. **EDA**: análisis exploratorio con pandas, matplotlib y seaborn. Distribuciones, valores ausentes, outliers y relación de cada variable con el precio.
2. **Limpieza de datos**:
   - valores infinitos sustituidos por `NaN`;
   - duplicados eliminados;
   - variables categóricas (`cut`, `color`, `clarity`) codificadas como números (`cut` y `clarity` según su orden de calidad);
   - valores ausentes rellenados con la mediana de cada columna.
3. **Baseline**: predecir siempre la media del precio, como referencia mínima.
4. **Regresión lineal** con scikit-learn.
5. **Árbol de decisión** (`DecisionTreeRegressor`), comparando profundidades de 2 a 12 para ver el sobreajuste.
6. **Predicción sobre `test.csv`**, con la misma limpieza que el entrenamiento, y generación de `submission.csv` para Kaggle.

## Resultados

| Modelo | RMSE validación local | RMSE leaderboard público |
| --- | ---: | ---: |
| Baseline (media) | 3815.5 | 4164.2 |
| LinearRegression | 1600.5 | 1745.1 |
| DecisionTreeRegressor (max_depth=4) | **1125.8** | 1147.2 |
| DecisionTreeRegressor (max_depth=5) | 1166.8 | **970.9** |
| DecisionTreeRegressor (max_depth=8) | 1292.0 | 1075.4 |
| DecisionTreeRegressor (max_depth=12) | 1376.5 | 1072.1 |

La tabla completa, con todas las profundidades, está al final del notebook. A partir de profundidad 4–5 el error de validación vuelve a subir: el árbol empieza a sobreajustarse a los datos de entrenamiento.

## Cómo ejecutarlo

El notebook está pensado para ejecutarse **en Kaggle**. Lee los datos desde `/kaggle/input/u-tad-proyectos-ii-2026-precios-de-gemas/`, así que en Kaggle funciona tal cual si tienes acceso a la competición.

Para ejecutarlo en local, descarga los datos desde la competición (necesitas acceso) y cambia esas rutas por la carpeta donde los tengas. Dependencias:

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn jupyter
```

## Tecnologías

Python · pandas · NumPy · matplotlib · seaborn · scikit-learn · Jupyter · Kaggle

## Licencia

Distribuido bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE).

## Autor

**Jesús León Romero Atienza**: [github.com/chiissuu](https://github.com/chiissuu)
