# Pronóstico de temperatura mensual en Bogotá

**Caso académico · Python y validación temporal**

## Pregunta

¿Holt–Winters mejora un pronóstico sencillo que usa como referencia el mismo mes del año anterior?

## Cómo lo comparé

Apliqué el mismo esquema de validación temporal a ambos métodos. Evalué **120 pronósticos mensuales por método**, de 2003 a 2012. La métrica fue el error absoluto medio (MAE), en grados Celsius. Un valor menor indica pronósticos más cercanos a lo observado.

| Ventana | Referencia estacional | Holt–Winters | Mejor resultado |
| --- | ---: | ---: | --- |
| Solo 2012 | 0,3505 °C | 0,3523 °C | Referencia estacional |
| 2003–2012 | 0,5428 °C | 0,4071 °C | Holt–Winters |

En la ventana de diez años, Holt–Winters redujo el MAE aproximadamente **25 %** y obtuvo menor error en ocho de los diez años. En 2012, la diferencia fue pequeña y favoreció al método sencillo.

## Qué me dejó el ejercicio

Para elegir un modelo, primero usaría una referencia sencilla y luego probaría la mejora en varias ventanas. Un buen resultado en un solo año no basta para elegir. Esta ficha resume un ejercicio académico; no publica la serie original ni pretende ser un pronóstico operativo.

[Volver al perfil](https://github.com/drexcelcol-pixel)
