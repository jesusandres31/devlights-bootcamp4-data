# Semana 9 · Clase 18 — Del SQL a pandas: dataset, CSV y análisis exploratorio

> 🎯 **Objetivo:** convertir Northwind transaccional en un **dataset plano** (una sola tabla, todo desnormalizado), exportarlo a **CSV** desde Docker y hacer un **análisis exploratorio (EDA)** con **pandas** y **matplotlib** en un **Jupyter Notebook** dentro de VS Code.
>
> 📝 **Tarea:** [Tarea Clase 18 — EDA de Northwind](../../tasks/semana_9/clase_18.md)
>
> 📓 **Notebook:** [clase_18_eda.ipynb](clase_18_eda.ipynb)

---

## 🧩 1. ¿Dónde estamos?

```
Base transaccional  →  Data warehouse  →  BI (Metabase)          ← clases 15 y 16
OLTP (public)          OLAP (dw)

Base transaccional  →  Dataset plano   →  CSV  →  pandas (EDA)   ← HOY
OLTP (public)          dataset.ventas
```

| Formato          | Tablas                   | Pensado para                          | Quién lo usa             |
| ---------------- | ------------------------ | ------------------------------------- | ------------------------ |
| OLTP (`public`)  | Muchas, normalizadas     | Registrar la operación sin duplicar   | El sistema de ventas     |
| Estrella (`dw`)  | 1 de hechos + dimensiones | Sumar y agrupar con SQL               | Metabase, Power BI       |
| **Dataset plano**| **Una sola tabla ancha** | **Analizar en Python, ML, compartir** | **pandas, data science** |

> 💡 **¿Por qué más desnormalizado todavía?** En la estrella todavía hay que hacer `JOIN`. pandas y los modelos de machine learning trabajan con **una tabla**: cada fila es una observación y cada columna es una variable. Por eso juntamos todo de antemano.

### El precio de desnormalizar ⚠️

En una tabla plana **los datos se repiten**. Un pedido con 3 productos ocupa 3 filas, y el nombre del cliente, el empleado y el **flete** aparecen 3 veces.

| pedido_id | producto        | importe_neto | flete_pedido |
| --------- | --------------- | ------------ | ------------ |
| 10248     | Queso Cabrales  | 168.00       | 32.38        |
| 10248     | Singaporean ... | 98.00        | 32.38        |
| 10248     | Mozzarella ...  | 174.00       | 32.38        |

- `SUM(importe_neto)` ✅ está bien: cada fila es una venta distinta.
- `SUM(flete_pedido)` ❌ está mal: suma 3 veces el mismo flete. Hay que quedarse con **una fila por pedido** antes de sumar.

> 📏 **Granularidad:** 1 fila = 1 producto dentro de un pedido (igual que `fact_ventas`). Siempre hay que saber qué representa una fila antes de sumar.

---

## 🧩 2. Práctica: crear el dataset en pgAdmin

Abrir pgAdmin (<http://localhost:8080>) → base `northwind` → **Query Tool**.

Vamos a usar un schema nuevo, `dataset`, para no mezclar con `public` (transaccional) ni con `dw` (estrella).

```sql
CREATE SCHEMA IF NOT EXISTS dataset;

DROP TABLE IF EXISTS dataset.ventas;

CREATE TABLE dataset.ventas AS
SELECT
    -- 🧾 Pedido
    o.order_id                                        AS pedido_id,
    o.order_date                                      AS fecha_pedido,
    o.required_date                                   AS fecha_requerida,
    o.shipped_date                                    AS fecha_envio,
    EXTRACT(YEAR    FROM o.order_date)::int           AS anio,
    EXTRACT(QUARTER FROM o.order_date)::int           AS trimestre,
    EXTRACT(MONTH   FROM o.order_date)::int           AS mes,
    EXTRACT(ISODOW  FROM o.order_date)::int           AS dia_semana,   -- 1 = lunes … 7 = domingo

    -- 👤 Cliente
    c.customer_id                                     AS cliente_id,
    c.company_name                                    AS cliente,
    c.city                                            AS cliente_ciudad,
    c.country                                         AS cliente_pais,

    -- 🧑‍💼 Empleado (y su jefe, con un self join)
    e.employee_id                                     AS empleado_id,
    e.first_name || ' ' || e.last_name                AS empleado,
    e.title                                           AS empleado_cargo,
    j.first_name || ' ' || j.last_name                AS empleado_jefe,

    -- 📦 Producto
    p.product_id                                      AS producto_id,
    p.product_name                                    AS producto,
    cat.category_name                                 AS categoria,
    s.company_name                                    AS proveedor,
    s.country                                         AS proveedor_pais,
    (p.discontinued = 1)                              AS producto_discontinuado,

    -- 🚚 Envío
    sh.company_name                                   AS transportista,
    o.ship_city                                       AS envio_ciudad,
    o.ship_country                                    AS envio_pais,
    ROUND(o.freight::numeric, 2)                      AS flete_pedido,  -- ⚠️ se repite en cada línea del pedido
    o.shipped_date - o.order_date                     AS dias_envio,
    CASE
        WHEN o.shipped_date IS NULL             THEN 'Pendiente'
        WHEN o.shipped_date > o.required_date   THEN 'Tarde'
        ELSE 'A tiempo'
    END                                               AS estado_envio,

    -- 💰 Montos (precio de la venta, no el precio actual del producto)
    ROUND(od.unit_price::numeric, 2)                  AS precio_unitario,
    od.quantity                                       AS cantidad,
    ROUND(od.discount::numeric, 2)                    AS descuento,
    ROUND((od.unit_price * od.quantity)::numeric, 2)                         AS importe_bruto,
    ROUND((od.unit_price * od.quantity * (1 - od.discount))::numeric, 2)     AS importe_neto

FROM order_details od
JOIN      orders     o   ON o.order_id     = od.order_id
JOIN      products   p   ON p.product_id   = od.product_id
LEFT JOIN categories cat ON cat.category_id = p.category_id
LEFT JOIN suppliers  s   ON s.supplier_id  = p.supplier_id
LEFT JOIN customers  c   ON c.customer_id  = o.customer_id
LEFT JOIN employees  e   ON e.employee_id  = o.employee_id
LEFT JOIN employees  j   ON j.employee_id  = e.reports_to
LEFT JOIN shippers   sh  ON sh.shipper_id  = o.ship_via
ORDER BY o.order_id, p.product_id;
```

### Decisiones del diseño

| Decisión                                         | Por qué                                                                                   |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| Partir de `order_details`                        | Es el nivel más fino. En pandas se puede agrupar hacia arriba, pero nunca bajar.          |
| `od.unit_price` y no `p.unit_price`              | El de `order_details` es el precio **al que se vendió**; el de `products` es el de hoy.    |
| `LEFT JOIN` en las tablas de contexto            | Si falta un cliente o un transportista, no perdemos la venta.                             |
| Dos veces `employees` (`e` y `j`)                | Self join: el jefe está en la misma tabla (`reports_to`).                                 |
| `::numeric` + `ROUND`                            | Las columnas son `real` (decimales aproximados). Redondeamos para que el CSV quede limpio. |
| Columnas calculadas (`anio`, `dias_envio`, …)    | El trabajo pesado lo hace la base; en pandas solo analizamos.                             |
| Nombres en español y `snake_case`                | Fáciles de escribir en Python: `df.importe_neto`.                                         |
| `CREATE TABLE AS` y no `VIEW`                    | Es una **foto** fija: el CSV y la tabla tienen los mismos datos.                          |

### Validar antes de exportar ✅

```sql
-- 1. ¿Cuántas filas? Tiene que dar lo mismo que order_details (2155)
SELECT
    (SELECT COUNT(*) FROM dataset.ventas)  AS filas_dataset,
    (SELECT COUNT(*) FROM order_details)   AS filas_origen;

-- 2. ¿Cuánto se vendió? (~1.265.793)
SELECT SUM(importe_neto) AS ventas_totales FROM dataset.ventas;

-- 3. El flete bien sumado: una vez por pedido
SELECT
    SUM(flete_pedido)                                       AS flete_mal_sumado,
    (SELECT SUM(freight)::numeric(12,2) FROM orders)        AS flete_correcto
FROM dataset.ventas;

-- 4. Un vistazo
SELECT * FROM dataset.ventas LIMIT 20;
```

> 💡 Si el conteo de filas no coincide, algún `JOIN` está **duplicando** (un join por una columna que no es única) o **perdiendo** filas (un `JOIN` que debería ser `LEFT JOIN`).

---

## 🧩 3. Exportar el dataset a CSV con Docker

La idea: `psql` escribe el CSV **dentro** del contenedor y `docker cp` lo copia a nuestra PC. Es lo mismo que hicimos en la [Clase 14](../semana_7/clase_14.md) para cargar `northwind.sql`, pero al revés.

Abrir la terminal en la carpeta del repo (`btcmp-data-devli`):

```bash
# 1. Generar el CSV dentro del contenedor
docker exec my_postgres_bootcamp psql -U myuser -d northwind -c "\copy dataset.ventas TO '/tmp/ventas.csv' WITH (FORMAT csv, HEADER)"

# 2. Copiarlo del contenedor a la PC
docker cp my_postgres_bootcamp:/tmp/ventas.csv ./datasets/ventas_northwind.csv

# 3. Mirar las primeras líneas
#    PowerShell: Get-Content .\datasets\ventas_northwind.csv -TotalCount 3
#    bash:       head -3 datasets/ventas_northwind.csv
```

| Parte                         | Qué hace                                               |
| ----------------------------- | ------------------------------------------------------ |
| `\copy ... TO '/tmp/...'`     | Comando de `psql`: exporta una tabla (o una query) a un archivo |
| `FORMAT csv`                  | Separado por comas, con comillas donde haga falta      |
| `HEADER`                      | La primera línea tiene los nombres de las columnas     |
| `docker cp origen destino`    | Copia archivos entre el contenedor y la PC             |

> ⚠️ **¿Por qué no `... > archivo.csv` directo?** En PowerShell el `>` puede cambiar la codificación del archivo y romper los acentos (`Gumbär Gummibärchen`, `Côte de Blaye`). Con `docker cp` el archivo llega idéntico.

> 💡 `\copy` también acepta una query: `\copy (SELECT * FROM dataset.ventas WHERE anio = 1997) TO '/tmp/ventas_1997.csv' WITH (FORMAT csv, HEADER)`

> 💡 **Alternativa sin terminal:** en pgAdmin, clic derecho en `dataset.ventas` → **Import/Export Data** → Export. El archivo queda dentro del contenedor de pgAdmin y se descarga desde **Tools → Storage Manager**. Funciona, pero tiene más pasos.

---

## 🧩 4. Preparar Python y Jupyter en VS Code

### Una sola vez

1. Instalar **Python 3.12+** desde <https://www.python.org/downloads/>. En Windows, tildar **"Add python.exe to PATH"**.
2. En VS Code, instalar las extensiones **Python** y **Jupyter** (de Microsoft).

### En el repo

```bash
# 1. Crear un entorno virtual (una carpeta con un Python aislado para este proyecto)
python -m venv .venv

# 2. Activarlo
#    PowerShell: .\.venv\Scripts\Activate.ps1
#    bash/mac:   source .venv/bin/activate

# 3. Instalar las librerías
pip install pandas matplotlib ipykernel

# 4. Deactivate
deactivate
```

| Librería     | Para qué                                                   |
| ------------ | ---------------------------------------------------------- |
| `pandas`     | Leer el CSV y trabajar la tabla (filtrar, agrupar, sumar)  |
| `matplotlib` | Gráficos                                                   |
| `ipykernel`  | Permite que Jupyter use el Python del `.venv`              |

> ⚠️ Si PowerShell no deja activar el entorno (*"running scripts is disabled"*): `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` y volver a probar.

### Abrir el notebook

1. Abrir [`clase_18_eda.ipynb`](clase_18_eda.ipynb).
2. Arriba a la derecha: **Select Kernel → Python Environments → `.venv`**.
3. Ejecutar celda por celda con **Shift + Enter**.

> 💡 La carpeta `.venv` **no se sube a git** (ya está en el `.gitignore`). Cada uno la crea en su PC.

---

## 🧩 5. ¿Qué es un análisis exploratorio (EDA)?

**EDA** (*Exploratory Data Analysis*) es la primera mirada a un dataset: **conocer los datos antes de sacar conclusiones o entrenar un modelo**. No buscamos responder una pregunta puntual, buscamos entender qué hay.

| # | Paso                     | Pregunta                                         | En pandas                               |
| - | ------------------------ | ------------------------------------------------ | --------------------------------------- |
| 1 | Estructura               | ¿Cuántas filas y columnas? ¿De qué tipo?         | `shape`, `info()`, `dtypes`             |
| 2 | Calidad                  | ¿Hay nulos? ¿Duplicados? ¿Valores raros?         | `isna().sum()`, `duplicated()`          |
| 3 | Variables numéricas      | ¿Qué rango tienen? ¿Hay valores extremos?        | `describe()`, histograma, boxplot       |
| 4 | Variables categóricas    | ¿Qué valores toman? ¿Cuál es el más común?       | `value_counts()`, barras                |
| 5 | Tiempo                   | ¿Cómo evolucionan las ventas?                    | `resample()`, línea                     |
| 6 | Relaciones               | ¿Una variable se mueve con otra?                 | `groupby()`, dispersión, `corr()`       |
| 7 | Conclusiones             | ¿Qué aprendimos? ¿Qué hay que revisar?           | Celda de texto (markdown)               |

### pandas en 10 líneas

```python
import pandas as pd

df = pd.read_csv("ventas.csv", parse_dates=["fecha_pedido"])   # leer
df.head()                                                       # primeras filas
df["categoria"].value_counts()                                  # contar por valor
df[df["anio"] == 1997]                                          # filtrar (WHERE)
df.groupby("categoria")["importe_neto"].sum()                   # agrupar (GROUP BY)
df.sort_values("importe_neto", ascending=False)                 # ordenar (ORDER BY)
df["pedido_id"].nunique()                                       # COUNT(DISTINCT)
```

| SQL                            | pandas                                         |
| ------------------------------ | ---------------------------------------------- |
| `SELECT col1, col2`            | `df[["col1", "col2"]]`                         |
| `WHERE anio = 1997`            | `df[df["anio"] == 1997]`                       |
| `GROUP BY x` + `SUM(y)`        | `df.groupby("x")["y"].sum()`                   |
| `ORDER BY y DESC LIMIT 10`     | `.sort_values("y", ascending=False).head(10)`  |
| `COUNT(DISTINCT pedido_id)`    | `df["pedido_id"].nunique()`                    |

> 💡 Todo lo que ya sabemos de SQL se traduce casi uno a uno. Lo nuevo es que en un notebook cada resultado queda guardado junto con el gráfico y el comentario.

---

## 🧩 6. Hoja de ruta del notebook

| # | Sección                 | Qué hacemos                                                          |
| - | ----------------------- | -------------------------------------------------------------------- |
| 1 | Cargar el CSV           | `read_csv` con fechas parseadas                                      |
| 2 | Primera mirada          | Forma, tipos, primeras filas, valores distintos                      |
| 3 | Calidad de datos        | Nulos, duplicados, validar contra los números de SQL                 |
| 4 | Variables numéricas     | `describe`, histograma de importes, boxplot de cantidades            |
| 5 | Variables categóricas   | Ventas por categoría, país, cliente y empleado                       |
| 6 | Evolución en el tiempo  | Ventas por mes y comparación entre años                              |
| 7 | Descuentos              | ¿Cuánto se descuenta? ¿Se vende más con descuento?                   |
| 8 | Envíos                  | A tiempo vs. tarde, días de envío por transportista, el flete        |
| 9 | Relaciones              | Precio vs. cantidad, matriz de correlación                           |
| 10| Pareto                  | ¿Qué pocos productos concentran la mayoría de las ventas?           |
| 11| Conclusiones            | Hallazgos en texto                                                   |

### Trampas de Northwind 🪤

- **1998 está incompleto:** los datos llegan hasta **mayo de 1998**. Comparar el total anual de 1998 con 1997 dice que "caímos", y es falso. Comparar por mes o solo los meses que existen en los dos años.
- **1996 también:** empieza en **julio**.
- **Nulos esperables:** `fecha_envio` y `dias_envio` son nulos en los pedidos que todavía no se enviaron (`estado_envio = 'Pendiente'`). No es un error del dataset.
- **El flete se repite** en cada línea del pedido (ver sección 1).
