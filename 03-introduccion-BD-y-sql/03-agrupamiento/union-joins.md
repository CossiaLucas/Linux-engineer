# UNION

Utilizamos `UNION` para comparar los resultados de varias consultas y combinarlos en un único conjunto de resultados.

Su característica principal es que *elimina* automáticamente los registros **duplicados**. Es decir, si dos consultas devuelven una misma fila, esta aparecerá una sola vez en el resultado final.

``` sql
SELECT columna1, columna2
FROM tabla1

UNION

SELECT columna1, columna2
FROM tabla2;
```

> UNION no relaciona las tablas ni busca coincidencias entre sus registros. Simplemente agrega verticalmente los resultados de las consultas.

## UNION ALL

A diferencia de `UNION`, el operador `UNION ALL` combina los resultados de las consultas *sin eliminar* los registros duplicados.

Esto significa que conserva todas las filas devueltas por cada consulta, incluso cuando existen registros idénticos.

``` sql
SELECT columna1, columna2
FROM tabla1

UNION ALL

SELECT columna1, columna2
FROM tabla2;
```
> Consideración de rendimiento: `UNION` necesita realizar una operación adicional para identificar y eliminar duplicados. Dependiendo del motor de base de datos y del volumen de información, esto puede implicar operaciones de ordenamiento o estructuras temporales.

---

# JOINS

Hasta ahora hemos utilizado una *sola* tabla en cada consulta. Sin embargo, en una base de datos relacional la información suele distribuirse en **distintas** tablas para evitar redundancias y mantener la integridad de los datos.

Cuando queremos consultar campos que se encuentran en distintas tablas, necesitamos combinarlas mediante la cláusula `JOIN`.

Un JOIN permite relacionar registros de dos o más tablas a partir de una condición de coincidencia, generalmente utilizando claves primarias y claves foráneas.

Sintaxis general de JOIN

``` sql
SELECT columnas
FROM tabla1
JOIN tabla2
    ON tabla1.campo = tabla2.campo;
```

Ejemplo práctico
Supongamos que tenemos las siguientes tablas:

Tabla clientes
| id_cliente | nombre |
|---|---|
| 1	 | Lucas |
| 2	 | Martín |
| 3	 | Sofía |

Tabla pedidos
|id_pedido | id_cliente | producto |
|---|---|---|
|101 | 1 | Teclado |
|102 | 1 | Mouse |
|103 | 2 | Monitor |
|104 | 5 | Impresora |

> La relación entre ambas tablas se establece mediante id_cliente.

``` sql
SELECT
    clientes.nombre,
    pedidos.producto
FROM clientes
INNER JOIN pedidos
    ON clientes.id_cliente = pedidos.id_cliente;
```

**Resultado**:
| Nombre |	Producto |
|---|---|
| Lucas |	Teclado |
| Lucas |	Mouse |
| Martín |	Monitor |

## 1. INNER JOIN

El `INNER JOIN` devuelve únicamente los registros que tienen coincidencias en ambas tablas según la condición especificada mediante ON.

**Sintaxis**

``` sql
SELECT columnas
FROM tabla1
INNER JOIN tabla2
    ON tabla1.campo = tabla2.campo;
```

> También podemos escribir simplemente JOIN, ya que JOIN sin especificar el tipo equivale a INNER JOIN en SQL.

Ejemplo

``` sql
SELECT
    clientes.id_cliente,
    clientes.nombre,
    pedidos.producto
FROM clientes
INNER JOIN pedidos
    ON clientes.id_cliente = pedidos.id_cliente;
```

Resultado:
| id_cliente |	nombre |	producto |
|---|---|---|
| 1 |	Lucas |	Teclado |
| 1 |	Lucas |	Mouse |
| 2 |	Martín |	Monitor |

## 2. LEFT JOIN 

El `LEFT JOIN` devuelve todos los registros de la tabla ubicada a la izquierda de la cláusula `JOIN`, independientemente de que tengan o no coincidencias en la tabla derecha.

Sintaxis

``` sql
SELECT columnas
FROM tabla1
LEFT JOIN tabla2
    ON tabla1.campo = tabla2.campo;
```

Ejemplo

``` sql
SELECT
    clientes.id_cliente,
    clientes.nombre,
    pedidos.producto
FROM clientes
LEFT JOIN pedidos
    ON clientes.id_cliente = pedidos.id_cliente;
```

Resultado:

| id_cliente |	nombre |	producto |
|---|---|---|
| 1 |	Lucas |	Teclado |
| 1 |	Lucas |	Mouse |
| 2 |	Martín |	Monitor |
| 3 |	Sofía |	NULL |

> Es especialmente útil cuando necesitamos identificar registros que todavía no tienen una relación asociada.

## 3. RIGHT JOIN 

El `RIGHT JOIN` funciona de manera similar al `LEFT JOIN`, pero invierte el criterio de conservación de registros.

Devuelve todos los registros de la tabla ubicada a la derecha de JOIN, independientemente de que tengan coincidencias en la tabla izquierda.

Sintaxis

``` sql
SELECT columnas
FROM tabla1
RIGHT JOIN tabla2
    ON tabla1.campo = tabla2.campo;
```
