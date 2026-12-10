# ¿Dos clientes en enero y dos en febrero, pero tres en total?

Imagina que en enero compran Ana y Luis. En febrero compran Ana y Paula. Si sumas los clientes de cada mes, te da cuatro. Si quieres saber cuántas personas distintas compraron en esos dos meses, te da tres: Ana compró en ambos.

## Pruébalo en Power BI

1. Descarga [ventas.csv](./ventas.csv) e impórtalo como tabla `Ventas`. Deja `Mes` y `Cliente` como texto. Son cinco ventas ficticias; Ana tiene dos compras en enero para que puedas distinguir ventas de clientes.
2. Crea estas dos medidas y pon `Mes` en las filas de una matriz. Agrega ambas medidas a los valores.

```dax
Clientes únicos =
    DISTINCTCOUNT ( Ventas[Cliente] )
```

```dax
Clientes por mes =
    SUMX ( VALUES ( Ventas[Mes] ), [Clientes únicos] )
```

| Mes | Clientes únicos | Clientes por mes |
| --- | ---: | ---: |
| 2026-01 | 2 | 2 |
| 2026-02 | 2 | 2 |
| **Total** | **3** | **4** |

En el total, **Clientes únicos** cuenta a Ana una sola vez porque se evalúa sobre todo el período visible. **Clientes por mes** cuenta a Ana una vez en cada mes y luego suma los resultados mensuales. Sus dos compras de enero no la cuentan dos veces en ese mes con ninguna de las medidas.

Si la pregunta es «¿a cuántas personas distintas les vendimos?», usa **Clientes únicos**. Si necesitas sumar los recuentos de cada mes, usa **Clientes por mes** y ponle ese nombre en el reporte para que el 4 no se lea como cuatro personas.

Para profundizar: [DISTINCTCOUNT y los totales no aditivos](https://learn.microsoft.com/es-es/dax/distinctcount-function-dax) · [SUMX](https://learn.microsoft.com/es-es/dax/sumx-function-dax).

[Volver al perfil de Dr. Excel&BI](https://github.com/drexcelcol-pixel/)
