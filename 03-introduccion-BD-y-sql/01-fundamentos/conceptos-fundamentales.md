# Que es una base de datos?

Una base de datos (`BD`) es una colección de datos **organizados y estructurados** según un determinado modelo de información que refleja la relación entre ellos.

Un Motor de Bases de Datos (`DBMS`), es un sistema que permite la **creación, gestión y administración** de bases de datos, así como la elección y manejo de las estructuras necesarias para el almacenamiento, búsqueda y construcción de información del modo más eficiente posible.

> Algunas de las principales marcas son `ORACLE`, `MySQL`, `SQL Server`, `PostgreSQL` y `SQLite`.

# Repositorio de datos

Un repositorio, depósito, o almacén de datos es un sitio centralizado donde se **almacena y mantiene** información digital, habitualmente de bases de datos o archivos informáticos.

Los repositorios de datos pueden distribuirse sirviéndose de una red informática como Internet o en un medio físico. Pueden ser de acceso público o pueden estar protegidos y necesitar de una autentificación previa. Los repositorios más conocidos son los de carácter académico e institucional.

## Ventajas

Las principales ventajas del `DBMS` son:

* Facilidad de uso y gran rendimiento.
* Facilidad para instalar y configurar.
* Soporte multiplataforma.
* Soporte SSL.

## Desventajas

La principal desventaja es la **escalabilidad**. Es decir, no trabaja de manera *eficiente* con bases de datos muy grandes que superan un tamaño determinado.

---

# SQL

Significa `Structured Query Language` (Lenguaje Estructurado de Consultas), el cual puede referirse como lenguaje de programación o
lenguaje de consulta.
El objetivo principal de `SQL` es interactuar con la base de datos *relacional* en la que se almacenan los datos de forma tabular (tabla formada por filas y columnas). El motor recopila e interpreta *sentencias* SQL para que se puedan realizar las operaciones apropiadas en la base de datos relacional.

## Sentencias en SQL

Una `sentencia` en SQL es una instrucción completa que se utiliza para ejecutar una *acción específica* en una base de datos. SQL proporciona un conjunto de sentencias que permiten manipular y gestionar los datos en bases de datos relacionales.

| **Lenguaje** | **Sentencia** | **Descripcion** |
|---|---|---|
| `DML` | `SELECT` | Consulta datos de una o varias tablas |
| `DML` | `INSERT` | Inserta nuevas filas en una tabla |
| `DML` | `UPDATE` | Modifica datos ya existentes en una tabla |
| `DML` | `DELETE` | Elimina una fila de una tabla | 
| `DDL` | `CREATE` | Crea un objeto (*Schema, tabla, etc.*) | 
| `DDL` | `ALTER`  | Modifica un objeto |
| `DDL` | `DROP`   | Elimina un objeto | 
| `DCL` | `GRANT`  | Asigna permisos a un objeto | 
| `DCL` | `REVOKE` | Revoca permisos a un objeto | 
| `DCL` | `START`  | Inicia una transaccion | 
| `DCL` | `COMMIT` | Comfirma una transaccion | 

---

# Creacion de una BD

Ejecutaremos el comando 

``` sql
CREATE DATABASE Comercio;
```

Para la creacion de la BD.

Despues para empezar a crear tablas lo podemos hacer desde la interfaz grafica o con el siguiente comando:

``` sql
CREATE TABLE Productos(
idProducto INT(11) UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
Nombre VARCHAR(50) NOT NULL,
Precio DOUBLE,
Marca VARCHAR(30) NOT NULL,
Categoria VARCHAR(30) NOT NULL,
Stock INT(6) NOT NULL,
Disponible BOOLEAN DEFAULT false
);
```

---

# Demas conceptos

## Tipos de datos

| `CHAR`    | Este tipo se utiliza para almacenar cadenas de longitud fija. Su longitud abarca desde `1 a 255 caracteres`. |
| `VARCHAR` | Al igual que el anterior, se utiliza para almacenar cadenas, en el mismo rango de `1-255` caracteres, pero en este caso, de *longitud variable*. VARCHAR solo almacena la longitud del dato |
| `BOOL`    | Un numero entero que puede ser `0` o `1` |
| `INT`     | Para almacenar números enteros, en un rango de `-2.147.463.848` a `2.147.483.647`. |
| `FLOAT`   | Representa números decimales |
| `DECIMAL` | Almacena los números como cadenas de texto |
| `DATE`    | Para almacenar fechas. El formato por defecto es `YYYY-MM-DD` |
| `DATETIME`| Combinación de fecha y hora. El formato de almacenamiento es de `año`-`mes`-`día` `horas`:`minutos`:`segundos`. |

## Modificadores aplicables a un campo

| `NOT NULL` | No permite valores nulos. La carga del dato en ese campo será obligatoria. |
| `DEFAULT`  | Permite especificar un valor predeterminado. |
| `Clave primaria` | Una tabla suele tener una columna o una combinación de columnas cuyos valores identifican de forma única a cada registro de la tabla.
| `UNIQUE` | Indica que la columna no tendrá ningún valor repetido. Similar a PRIMARY KEY, pero a diferencia de esta última, UNIQUE permite un valor nulo, y puede haber varias columnas de este tipo en una tabla. |
| `BINARY` | Indica que los valores en esta columna se almacenarán en modo binario. Respeta el uso de mayúsculas y minúsculas. |
| `UNSIGNED` | Esta columna no usará un byte para el signo; es decir, permitirá almacenar números positivos únicamente. |
| `ZERO FILL` | Indica que el contenido del campo se completará con ceros (siempre que sea numérico). |
| `AUTO_INCREMENT` | El motor de base de datos incrementará automáticamente su valor. Una tabla solo puede tener un campo autoincremental y este tiene que formar parte de la PK. |

## Operadores de comparación

| `Operador` | `Descripción` |
|---|---|
| `=` | Igual a   |
| `<` | Menor que |
| `>` | Mayor que |
| `>=`| Mayor o igual que |
| `<=`| Menor o igual que |
| `<>`| No es igual a |

## Operadores logicos

| `Operador` | `Descripción` |
|---|---|
| `AND` | Se deben cumplir todas las condiciones especificadas. |
| `OR`  | Se debe cumplir al menos una de las condiciones especificadas. |
| `NOT` | No debe cumplir las condiciones especificadas. |

## Funciones de texto

| `Funcion` | `Descripción` |
|---|---|
| `CONCAT` | Esta función permite **concatenar** cadenas de caracteres. |
| `UPPER` | Esta función convierte a **mayúsculas** el valor de un campo. |
| `LOWER` | Esta función convierte a **minúsculas** el valor de un campo. |
| `LEFT` | Esta función permite obtener los primeros caracteres de una cadena. |
| `RIGHT` | Esta función permite obtener los últimos caracteres de una cadena. |
| `CHAR_LENGTH` | Esta función permite **contabilizar** la cantidad de caracteres que contiene una cadena, e incluye los espacios en blanco. |
| `LOCATE` | Esta función devuelve la primera posición en la que aparece una cadena. |
| `LTRIM` | Esta función permite quitar los espacios en blanco iniciales de una cadena. |
| `RTRIM` | Esta función permite quitar los espacios en blanco finales de una cadena.  |
| `TRIM` | Esta función permite quitar los espacios en blanco, tanto iniciales como finales, de una cadena |
| `REPLACE` | Esta función permite buscar y reemplazar una cadena de caracteres por otra. |
| `SUBSTRING` | Esta función permite extraer, a partir de una determinada posición, una determinada cantidad de caracteres. |

## Funciones de fechas

| `Funcion` | `Descripción` |
|---|---|
| `YEAR` | Esta función permite obtener el año de un campo de tipo fecha. |
| `MONTH` | Esta función permite obtener el mes de un campo de tipo fecha. |
| `DAY` | Esta función permite obtener el día de un campo de tipo fecha. |
| `HOUR` | Esta función permite obtener la hora de un campo de tipo fecha/hora (DATETIME). |
| `CURDATE` | Esta función devuelve la fecha actual. |
| `CURTIME` | Esta función devuelve la hora actual. |
| `TIMESTAMPDIFF` | Esta función permite calcular la cantidad de meses o años transcurridos entre 2 fechas. |
| `DATEDIFF` | Esta función permite calcular la cantidad de días transcurridos entre 2 fechas. |