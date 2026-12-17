# Ejercicio ML - Unidad 5, Módulo 8: División Train/Test

**Autor:** Miguel Pettigrew

## Objetivo
Predecir el precio de una venta (`Precio`) a partir de la edad del cliente (`Edad_Cliente`) con una regresión lineal, y evaluar si el modelo generaliza usando una división entrenamiento/prueba.

## Datos
Base de ventas de TechWorld (82 registros, `ventas_techworld.csv`), limpiada en el notebook. Se excluyeron las 9 ventas con precio imputado con la mediana, para entrenar solo con precios reales: quedan **73 filas**.

- **X:** `Edad_Cliente`
- **y:** `Precio`

## División de los datos
- `train_test_split` con `test_size=0.2` y `random_state=42`
- Entrenamiento: **58** filas
- Prueba: **15** filas

## Modelo
`LinearRegression` de scikit-learn, entrenado solo con el conjunto de entrenamiento (`fit` sobre `X_train`, `y_train`).

## Resultados (R²)

| Conjunto | Score |
|----------|-------|
| Train    | 0.023 |
| Test     | -0.139 |

  ## Conclusión
Ambos scores son muy bajos, por lo que el modelo presenta **subajuste (underfitting)**: no logra aprender la relación entre las variables. En test, el score negativo indica que predice peor que usar siempre el precio promedio. La edad del cliente casi no explica el precio, que depende sobre todo del tipo de producto.

## Acción propuesta
Incorporar la variable `Producto` como característica (convertida a números) y reunir más datos, ya que con 15 ventas en test los resultados son inestables.

## Archivos
- `Ej.ML.Unidad5.mod8.Miguel_Pettigrew.ipynb`: notebook con el análisis
- `ventas_techworld.csv`: base de datos
