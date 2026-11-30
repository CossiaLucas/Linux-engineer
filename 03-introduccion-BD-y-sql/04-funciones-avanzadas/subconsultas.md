# Subconsultas

Una subconsulta es una consulta dentro de otra, es decir, un `SELECT` dentro de otra consulta.
Su objetivo es obtener un resultado y utilizarlo como criterio de búsqueda para obtener un determinado listado de registros.

Ejemplo:

``` sql
SELECT * FROM articulos WHERE articuloID IN
(SELECT articuloID FROM facturas);
```

## Subconsulta escalar

Se denomina subconsulta escalar a aquella subconsulta que devuelve un **único resultado** (como puede ser una suma, un promedio, un valor máximo, un valor mínimo, etc.).

Ej.
Se define una consulta que devuelve de la tabla alumnos a todos aquellos alumnos cuya edad **supera la edad promedio**.

``` sql
SELECT * FROM alumnos WHERE edad >
(SELECT AVG(edad) FROM alumnos);
```

---

# Condicional Case

El condicional `CASE` permite asignar un valor a una columna tomando como referencia otro valor de la tabla.

Por cada valor o grupo de valores existe un `WHEN` y un `THEN`. Si encuentra un valor coincidente en algún `WHEN`, ejecuta el `THEN` correspondiente a ese `WHEN`. Caso contrario, se ejecuta el `ELSE`. Este condicional se debe cerrar con la palabra `END` para indicar que el `CASE` ha finalizado.