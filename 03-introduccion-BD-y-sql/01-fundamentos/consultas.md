# Consultas en SQL

Una consulta en `SQL` es una instrucción que se utiliza para interactuar con una base de datos y recuperar, insertar, actualizar o eliminar datos almacenados en ella.

| `FROM`    | Especifica la tabla de la que se quieren obtener los registros. |
| `WHERE`   | Especifica los criterios o condiciones que deben cumplir los registros a buscar dentro de la tabla. |
| `GROUP BY`| Permite agrupar los registros seleccionados en función de uno o más campos. |
| `HAVING`  | Especifica las condiciones que deben cumplir los grupos generados. |
| `ORDER BY`| Ordena los registros seleccionados en función de un campo. |
| `BETWEEN` | Se utiliza para comprobar si una expresión está comprendida en un determinado rango de valores. |
| `IN` | Sirve para averiguar si el valor de una expresión determinada se encuentra dentro de un conjunto indicado. |
| `LIKE` | Se usa para hacer comparaciones entre cadenas y patrones. |
| `IS NULL` | Verifica si una expresión determinada es nula. |

Algunos ejemplos de consultas con sus explicaciones:

``` sql
SELECT p.*
FROM productos p;
```

Devuelve todos los registros de la tabla productos (Se ha utilizado un alias con la letra p)


``` sql
SELECT p.nombre, p.precio
FROM productos p;
```

Devuelve solo los campos seleccionados para la tabla productos

``` sql
SELECT p.nombre, p.precio
FROM productos p
ORDER BY p.precio;
```

Devuelve solo los campos seleccionados y ordenados por precio para la tabla productos

``` sql
SELECT p.nombre, p.precio
FROM productos p
WHERE p.precio < 5000;
```

Devuelve solo los campos seleccionados *donde* el precio sea **menor a** 5000.

``` sql
SELECT p.nombre, p.precio
FROM productos p
ORDER BY p.precio DESC
LIMIT 3;
```

Devuelve los 3 productos mas caros