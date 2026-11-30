# Funciones de agrupamiento

Estas funciones se denominan **funciones de agrupamiento** porque operan sobre *conjuntos* de registros, en lugar de hacerlo sobre datos individuales. Tienen la característica de **agrupar** los resultados en un solo registro de salida.

## `COUNT`()

Esta función retorna la **cantidad** de valores que contiene un campo especificado.

Por ejemplo, si se quiere saber la cantidad de productos que hay en la tabla Productos:

``` sql
SELECT COUNT(*) FROM Productos; 
```

## `SUM`()

Esta función retorna **la suma de los valores** que contiene el campo especificado.

Por ejemplo, si se quiere saber el stock de productos que hay en la tabla Productos:

``` sql
SELECT SUM(Stock) FROM Productos;
```

## `MIN`()

Esta función permite calcular el valor **mínimo** de un campo.

Por ejemplo, para conocer cuál es el menor precio que figura en la tabla Productos:

``` sql
SELECT MIN(Precio) FROM Productos;
```

## `MAX`()

Permite averiguar el valor **máximo** de un campo.

Por ejemplo, para conocer cuál es el mayor precio de todos los Productos:

``` sql
SELECT MAX(Precio) FROM Productos;
```

## `AVG`()

Esta función retorna el valor promedio de los valores del campo especificado.

Por ejemplo, para calcular el precio promedio de todos los productos contenidos en la tabla Productos:

``` sql
SELECT AVG(Precio) FROM Productos;
```

---

# `GROUP BY`

La agrupación es un concepto básico de Bases de Datos. La cláusula `GROUP BY` tiene como propósito **agrupar información** de acuerdo a un criterio en común.

* Por lo general se utiliza con funciones de agrupación o de agregación.
* El comportamiento de la cláusula `GROUP BY` dependerá de la función de agrupación que se esté utilizando.

`EJ`

Suponiendo que se quiere calcular la cantidad de productos existentes en la categoría Smartphone, entonces habrá que agrupar los registros por el campo Categoria.

La cláusula `GROUP BY` permite hacer esto de manera automática a partir de un valor o dato común:

``` sql
SELECT Categoria, SUM(Stock) FROM Productos GROUP BY Categoria;
```

## `HAVING`

La cláusula `HAVING` permite hacer selecciones en situaciones en las que no es posible usar la cláusula `WHERE`, dado que se establece un criterio sobre un **valor dado** por una función de agrupamiento y no por valores de registros.