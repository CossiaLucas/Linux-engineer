# D-E-R

Un diagrama `entidad-relación` es una herramienta de **modelado** utilizada para *representar y estructurar*, de *manera visual*, los datos de un sistema de información que parte de una situación real a partir de la cual se definen los componentes del diagrama. 

## Componentes del DER

| `Entidades` | `Atributos` | `Relaciones` | `Cardinalidad` |
|---|---|---|---|
| Representan objetos o cosas del mundo real que tienen una existencia independiente en el contexto del sistema. Cada ejemplar de una entidad se denomina instancia.  Las entidades son modeladas en la base de datos como tablas, en el diagrama se representan con un rectángulo.  Son las propiedades o características de las entidades. | En el diagrama se suelen representar como óvalos conectados a la entidad donde se pueden añadir etiquetas o notaciones para indicar si son claves primarias o claves foráneas. | Representan asociaciones entre dos o más entidades. Indican cómo las entidades están conectadas entre sí. | Describe el número de instancias de una entidad que pueden estar asociadas con una instancia de otra entidad a través de una relación. |

## Tipos de relaciones

| Uno a uno `1:1` | Uno a muchos `1:N` | Muchos a muchos `N:N` |
|---|---|---|
| **Una** entidad solo puede estar relacionada con **una** instancia de otra entidad. | **Una** entidad puede estar relacionada **una o más** instancias de otra entidad. | **Una o mas** entidades pueden estar relacionadas con **una o más** instancias de otra entidad y viceversa. |

## Conceptos importantes

### Clave primaria

La clave primaria es un atributo o *conjunto* de atributos que **identifica** de forma única a cada instancia de una entidad. Debe ser `única`, `no nula`.

### Clave foranea

Una clave foránea en una tabla es aquella que hace **referencia** a la clave primaria de otra tabla o de la misma.