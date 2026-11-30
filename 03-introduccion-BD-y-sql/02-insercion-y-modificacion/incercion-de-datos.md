# Comando INSERT

Para insertar datos en una tabla utilizamos la sentencia `INSERT`. Con ella, podemos añadir registros uno a uno o añadir tantos registros como deseemos en una sola sentencia.
Existen distintas formas de ingresar registros en una tabla. 
Dichas formas son reconocidas con los siguientes nombres:

## Manera completa

``` sql
INSERT INTO PRODUCTOS (Nombre, Precio, Marca, Categoria, Stock, Disponible)
VALUES ('iPhone 5', 499.99, 'Apple', 'Smartphone', 500, false);
```

En este caso, a continuación del nombre de la tabla, se deben especificar los campos que ella contiene.
Posteriormente, se especifican los valores a cargar en cada uno de ellos.

## Manera SQL

``` sql
INSERT INTO PRODUCTOS
SET Nombre = 'iPhone 5', Precio = 499.99, Marca = 'Apple', Categoria = 'Smartphone', Stock = 500,
Disponible = false;
```

En este caso, los datos a cargar o insertar en cada uno de los campos se definen junto a su nombre. 

## Manera simplificada

``` sql
INSERT INTO Productos
VALUES ('iPhone 5', 499.99, 'Apple', 'Smartphone', 500, false)
```

En este caso, solo se especifican los valores a cargar en cada uno de los campos.

## El valor `NULL`

La expresión NULL significa `dato desconocido` o `valor inexistente`. *No es lo mismo* que un valor 0 en un campo numérico, una cadena vacía o una cadena de texto con la palabra NULL en un campo de tipo texto.
