# Regresion logistica y validacion cruzada

Base de datos: trabajo con pib_turismo del INEGI, ya limpiada y lista para modelar. Organizo el notebook con una celda por punto y uso Markdown para explicar cada paso y su salida.

Instrucciones que sigo

Datos y salida binaria. Importo pib_turismo (INEGI, limpio) y defino mi variable de salida binaria. Si no existe como tal, la creo binarizando la variable objetivo (p. ej., arriba/abajo de la mediana) y dejo claro el umbral y qué significa clase 1.

Split 80/20 con balance. Separo en entrenamiento y prueba (80/20) con estratificación. Imprimo las proporciones de clase para total, train y test para demostrar que el balance se conserva.

Validación cruzada en train. Con el set de entrenamiento, evalúo una Regresión Logística mediante validación cruzada estratificada (p. ej., 5 folds) y reporto Accuracy y ROC-AUC (media ± desviación). Si la base lo amerita, limito a ~5 características.

Modelo final y umbrales. Entreno la Regresión Logística con todo train, predigo probabilidades en test y, para tres umbrales (0.5, uno menor y uno mayor), muestro la matriz de confusión y reporto exactitud, sensibilidad (TPR) y especificidad (TNR).

ROC y AUC. Grafico la curva ROC con las probabilidades de test y reporto la AUC.

Interpretación. Interpreto los coeficientes (signo y magnitud) y sus Odds Ratios para explicar cómo cada variable de pib_turismo (INEGI, limpio) afecta la probabilidad de la clase positiva.

La actividad va de 3 documentos:

[Reporte ipynb](Act2.1.ipynb)

[Reporte html](Act2.1.html)

[Reporte pib_turismo](pib_turismo.csv)
