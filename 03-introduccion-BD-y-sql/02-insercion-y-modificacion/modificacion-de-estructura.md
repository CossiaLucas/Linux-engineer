# Comando ALTER TABLE

Este comando permite **modificar** la estructura de una tabla. Se utiliza para *agregar o eliminar* columnas, *modificar* el tipo de datos de una columna existente o renombrar una columna o una tabla.

``` sql
ALTER TABLE articulos ADD COLUMN Observaciones VARCHAR(50) NULL;
```

Aca se agrega una nueva columna, `Observaciones`, a una tabla con el nombre `articulos`.

---

``` sql
ALTER TABLE articulos
CHANGE observaciones comentarios VARCHAR(40) NULL;
```

Aca se modifica el nombre de la columna `observaciones` por `comentarios`, en la tabla `articulos`.

``` sql
ALTER TABLE articulos
MODIFY comentarios TEXT NULL;
```

En este ejemplo se modifica el tipo de dato de la columna `comentarios` en la tabla `articulos`.

``` sql
ALTER TABLE articulos DROP COLUMN comentarios;
```

En este ejemplo se elimina la columna `comentarios` de la tabla `articulos`.

``` sql
ALTER TABLE Articulos RENAME Productos;
```

En este ejemplo, se modifica el nombre de la tabla `Articulos` por `Productos`.

