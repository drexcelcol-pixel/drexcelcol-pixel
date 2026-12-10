# Segmentación de clientes minoristas

**Caso académico · Python, Power Query y Power BI**

## Pregunta

¿Cómo agrupar compradores para proponer acciones distintas de fidelización, recompra y reactivación, en lugar de tratar toda la base como un solo grupo?

## Qué encontré

![El segmento estratégico representó el 16,4 % de los clientes y el 64,4 % del valor de compra en la muestra analizada.](../assets/segmentacion-concentracion.svg)

El análisis incluyó **4.327 clientes**. Con cuatro grupos, un segmento concentró **64,4 % del valor de compra** con **16,4 % de los clientes**. Es un resultado de la muestra analizada, no una estimación para todo el comercio minorista.

## Cómo elegí el modelo

1. Preparé transacciones e identifiqué cancelaciones con coincidencias no ambiguas.
2. Construí y estandaricé variables RFM: recencia, frecuencia y valor monetario.
3. Comparé agrupaciones K-means y revisé si los perfiles sugerían acciones distintas.

| Número de grupos | Silueta | Lectura |
| ---: | ---: | --- |
| 2 | 0,4324 | Mejor separación según esta métrica. |
| 4 | 0,3330 | Más detalle para diferenciar fidelización y reactivación. |

Elegí cuatro grupos por la utilidad de las acciones que permitían formular, aunque dos agrupaban mejor según la silueta. La segmentación sugiere a quién priorizar; no mide el efecto de una campaña. El tratamiento de cancelaciones tampoco reconstruye todas las devoluciones parciales.

Fuente de datos: [Online Retail, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online%2Bretail). Esta ficha resume el análisis y no redistribuye la base ni el notebook.

[Volver al perfil](https://github.com/drexcelcol-pixel)
