# Dónde pierde dinero un negocio que crece

Superstore crece **20% al año** con **12,47% de margen**. Aun así, tres categorías
y diez estados le restan utilidad — y el promedio los tapa.

![Página Overview del reporte: ventas de 2,3 millones, utilidad de 286 mil, rentabilidad de 12,47%, cantidad de 38 mil y crecimiento anual de 20,36%, sobre un gráfico de ventas y utilidad indexadas con año base 2014 donde ambas crecen hasta 2017](capturas/overview.png)

<table width="100%">
<tr>
<td align="center" width="25%"><h3>2,3 M</h3>en ventas</td>
<td align="center" width="25%"><h3>9.994</h3>líneas de pedido</td>
<td align="center" width="25%"><h3>6</h3>páginas de reporte</td>
<td align="center" width="25%"><h3>2014–2017</h3>de historia</td>
</tr>
</table>

---

## 🔍 Tres cosas que el promedio escondía

### Tables y Bookcases

> [!CAUTION]
> ~~Los descuentos se comen su utilidad~~
>
> **Pierden dinero incluso al 0% de descuento.** El margen no está mal negociado: no existe.

<details>
<summary><b>Cómo lo comprobé</b> — la evidencia detrás del hallazgo</summary>

<br>

Filtré ambas categorías sin ningún descuento y la utilidad seguía siendo mínima.
Eso descarta la política comercial y apunta al precio o al costo del producto.
En el reporte, Tables cierra en **−8,6%** de rentabilidad y Bookcases en **−3,0%**.

</details>

### Binders

> [!TIP]
> ~~Es lo más riesgoso: 38% de descuento promedio~~
>
> **Es rentable, con 14,86% de margen.** El promedio mezclaba dos comportamientos opuestos.

<details>
<summary><b>Cómo lo comprobé</b> — la evidencia detrás del hallazgo</summary>

<br>

Transacción por transacción aparecen dos grupos: la mayoría con descuento bajo y
buena utilidad, y unas pocas ventas al 70–80% que sí pierden. Es una distribución
**bimodal**, no un problema estructural. La recomendación es poner un tope al
descuento, no tocar el producto.

</details>

### Los envíos

> [!NOTE]
> ~~Enviar más rápido cuesta rentabilidad~~
>
> **El margen casi no se mueve entre modalidades.** Y 6 de cada 10 pedidos van por la más lenta.

<details>
<summary><b>Cómo lo comprobé</b> — la evidencia detrás del hallazgo</summary>

<br>

El modo de envío define el tiempo de entrega — Standard 5,01 días · Second 3,24 ·
First 2,18 · Same Day 0,04 — pero la rentabilidad se mueve solo entre 12,08% y
13,93%. El dataset no contiene costo de envío, así que no existe un mecanismo que
conecte ambas variables: es un hallazgo nulo, y se reporta como tal.

</details>

<br>

<table width="100%">
<tr>
<td align="center" width="50%"><h3>43%</h3>de las ventas del año se concentran en<br><b>setiembre, noviembre y diciembre</b></td>
<td align="center" width="50%"><h3>10 de 49</h3>estados pierden dinero y recortan<br><b>26% de la utilidad</b> que generan los demás</td>
</tr>
</table>

---

## ✅ Qué haría con esto

- Revisar **precio y costo** de Tables y Bookcases, no su descuento.
- Mantener el **tope de 20%** en Binders: ahí el descuento sí funciona.
- Negociar tarifas de envío apoyándose en el **volumen de Standard Class**.
- Auditar los **10 estados en pérdida**, empezando por Texas y Ohio.
- Concentrar campañas de **setiembre a diciembre**; liquidar stock lento en febrero.

---

## 🎯 El encargo

> **Vender más no es ganar más.** El trabajo era encontrar dónde se rompe esa relación.

|  | Pregunta |
|:--:|:--|
| 1 | ¿Qué productos dejan ganancia y cuáles solo movimiento? |
| 2 | ¿Los descuentos venden, o regalan margen? |
| 3 | ¿Qué zonas del país rinden mejor? |
| 4 | ¿Cómo evoluciona la utilidad en el tiempo? |
| 5 | ¿El modo de envío afecta la rentabilidad? |

---

## 🧹 Cuatro trampas en los datos

Ninguna saltaba a la vista. Todas aparecieron al contrastar los resultados contra
el sentido común.

> [!WARNING]
> Sin corregir estas cuatro, el mapa, el catálogo y tres indicadores daban cifras equivocadas.

**👉 Haz clic en cada trampa para ver por qué importaba y cómo se resolvió.**

<details>
<summary><b>Un código postal, dos ciudades</b> — el mapa atribuía ventas al lugar equivocado</summary>

<br>

**Por qué importaba** — El 92024 estaba asignado a Encinitas y a San Diego a la
vez, así que el mapa atribuía ventas a la ciudad equivocada.

**Qué hice** — Filtro en Power Query con condición OR que excluye únicamente esa
combinación (`City <> "San Diego"` **o** `Postal Code <> 92024`), conservando el
resto de las ventas de San Diego, que sí tiene otros códigos válidos.

</details>

<details>
<summary><b>32 productos con el mismo código</b> — el catálogo los contaba como distintos</summary>

<br>

**Por qué importaba** — Variantes de escritura del mismo artículo. El catálogo
contaba como diferentes cosas que eran la misma.

**Qué hice** — Depuración de la dimensión de producto conservando `Product ID`
como llave natural. Se pierde la variante del nombre, que ninguna pregunta del
proyecto necesita.

</details>

<details>
<summary><b>Ciudades homónimas</b> — los rankings mezclaban lugares sin relación</summary>

<br>

**Por qué importaba** — Lancaster existe en California, Pensilvania y Ohio;
Springfield, en cuatro estados. Cualquier ranking de ciudades mezclaba lugares
sin relación. `City` no es llave única.

**Qué hice** — Tabla de referencia con las abreviaturas de los 50 estados más DC,
mergeada a la dimensión de geografía, y una columna `Ciudad, Estado` como grano
correcto para los visuales de ciudad.

</details>

<details>
<summary><b>Un calendario con años vacíos</b> — tres indicadores comparaban contra la nada</summary>

<br>

**Por qué importaba** — La tabla de fechas se extendía ±3 años más allá del rango
real, así que el filtro de año ofrecía periodos sin ninguna venta y tres tarjetas
de indicador comparaban contra periodos inexistentes.

**Qué hice** — Reducir el buffer a ±90 días, justificado porque la fecha de envío
nunca se aleja más de unos días de la fecha de pedido. Una sola corrección de
origen resolvió las tres fallas, que parecían independientes.

</details>

---

## 🏗️ Cómo está armado

El archivo original era **una sola tabla plana de 21 columnas**. Reorganizarla por
capas es lo que hace que el reporte responda rápido y que cada métrica signifique
lo mismo en todas las páginas.

```mermaid
graph LR
    C["Clientes<br/>793"] --- P
    PR["Productos<br/>1.862"] --- P
    P["PEDIDOS<br/>9.994 líneas"]
    G["Geografía<br/>49 estados"] --- P
    F["Calendario<br/>2014–2017"] -- "fecha de pedido" --- P
    F -. "fecha de envío · en reserva" .-> P

    classDef hecho fill:#1F4E79,stroke:#1F4E79,stroke-width:2px,color:#ffffff
    classDef dim fill:#EAF3FB,stroke:#2E75B6,stroke-width:1px,color:#1F4E79
    class P hecho
    class C,PR,G,F dim
```

Todas las relaciones son de varios a uno, de hechos hacia dimensión, con llaves
naturales (`Customer ID`, `Product ID`, `Postal Code`). El calendario tiene dos
relaciones con la tabla de hechos: la activa por `Order Date` y una **inactiva**
por `Ship Date`, que se habilita con `USERELATIONSHIP` cuando el análisis lo pide.

<details>
<summary><b>Las medidas DAX</b> — el código de los cálculos del modelo</summary>

<br>

```dax
Total Sales      = SUM('Hechos - Superstore'[Sales])
Total Profit     = SUM('Hechos - Superstore'[Profit])
Total Quantity   = SUM('Hechos - Superstore'[Quantity])
Discount $       = SUMX('Hechos - Superstore', [Sales] * [Discount])
Profit Margin %  = DIVIDE([Total Profit], [Total Sales], 0)

Ventas_Año_Pasado = CALCULATE([Total Sales], DATEADD(Fechas[Date], -1, YEAR))
Ventas_Mes_Pasado = CALCULATE([Total Sales], DATEADD(Fechas[Date], -1, MONTH))
%Crecimiento_YoY  = DIVIDE([Total Sales] - [Ventas_Año_Pasado], [Ventas_Año_Pasado], 0)

Ventas_usando_FechaEnvio =
    CALCULATE(
        [Total Sales],
        USERELATIONSHIP('Hechos - Superstore'[Ship Date], Fechas[Date])
    )
```

`Discount $` usa `SUMX` y no `SUM` porque el descuento es una tasa, no un monto:
hay que multiplicarlo por las ventas fila a fila. `Sales` ya es el total de la
línea, no el precio unitario, así que multiplicar además por `Quantity` sería
doble conteo.

Y una columna calculada, no medida, porque el cálculo es fila a fila y no depende
del contexto de filtro:

```dax
Tiempo_Entrega = DATEDIFF([Order Date], [Ship Date], DAY)
```

</details>

---

## 📊 El reporte

Seis páginas, una por cada pregunta del encargo.

**👉 Haz clic en cualquier página para ver su captura.**

<details>
<summary><b>Overview</b> — el estado general y dónde están los focos rojos</summary>

<br>

![Página Overview del reporte](capturas/overview.png)

Sin filtros: la página tiene que responder sola.

</details>

<details>
<summary><b>Producto</b> — qué categorías dejan utilidad y cuáles la drenan</summary>

<br>

![Página Producto del reporte](capturas/producto.png)

Rentabilidad por sub-categoría con color condicional, dispersión de ventas contra
utilidad, y el detalle de los cinco productos con peor utilidad.

</details>

<details>
<summary><b>Descuento</b> — lo que se rebaja contra lo que se gana</summary>

<br>

![Página Descuento y Rentabilidad del reporte](capturas/descuento.png)

La dispersión está a nivel de transacción, no de promedio: es lo que deja ver la
bimodalidad de Binders.

</details>

<details>
<summary><b>Geografía</b> — por región todo parece sano</summary>

<br>

![Página Geografía del reporte](capturas/geografia.png)

Los problemas solo aparecen al bajar a estado y ciudad. Philadelphia pierde
13,8 mil dólares (−12,69% de margen); otras ciudades tienen márgenes peores en
porcentaje pero con volúmenes pequeños. Son dos problemas de negocio distintos,
de ahí la dispersión que combina ambas métricas.

</details>

<details>
<summary><b>Evolución</b> — tendencia y estacionalidad 2014–2017</summary>

<br>

![Página Evolución del reporte](capturas/evolucion.png)

Con un mapa de calor que cruza año y mes, y una regla de color de fuente por
umbral para que el texto siga siendo legible sobre las celdas oscuras.

</details>

<details>
<summary><b>Envíos</b> — si la velocidad de entrega tiene precio</summary>

<br>

![Página Envíos del reporte](capturas/envios.png)

La respuesta fue que no, y también eso es un hallazgo. El tamaño de la burbuja es
la cantidad de pedidos.

</details>

---

## 📁 Archivos

| Archivo | Qué es |
|:--|:--|
| [`superstore-dashboard.pbix`](superstore-dashboard.pbix) | El reporte completo, con modelo y medidas |
| [`Sample - Superstore.csv`](Sample%20-%20Superstore.csv) | El dataset original, sin modificar |
| [`capturas/`](capturas) | Las seis páginas del reporte |

Dataset: **Sample Superstore**, público, de Kaggle.

---

<div align="center">

**Italo Rodríguez** · Analista de datos · Lima, Perú

</div>
