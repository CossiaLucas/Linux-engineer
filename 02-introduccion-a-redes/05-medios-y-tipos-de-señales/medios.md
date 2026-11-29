# Medios

Los medios son las vías físicas por donde se transportan las tramas, según el modelo `OSI` corresponde a la capa 1. Lo que el medio transporta son **señales físicas** y según el tipo de señal los medios se pueden clasificar en dos grandes grupos:

* Medios de transmisión `guiados` o alámbricos.
* Medios de transmisión no guiados o `inalámbricos`.

En el caso de los medios `guiados` los datos se conducen a través de cables o “alambres” en el caso de pulsos eléctricos y cables de fibra que guían los **pulsos de luz**.

En los medios `inalámbricos`, se utiliza el aire como medio de transmisión, a través de **radiofrecuencias**, **microondas** y **luz** (infrarrojos, láser); por ejemplo: puerto `IrDA` (Infrared Data Association), Bluetooth o Wi-Fi.

## Señalizacion 

La información se representa generando señales mediante la variación de voltaje, intensidad lumínica u ondas de radio que se vuelcan en un medio que pueda transportar o conducir dicha señal.

En dispositivos electrónicos se utiliza el sistema binario para representar información y estos valores se representan físicamente con pulsos eléctricos:

| **Voltaje** | **Nro. en binario** |
|---|---|
| `3 Voltios` | `0` |
| `5 Voltios` | `1` |

> Este ejemplo no es totalmente representativo, en determinados contextos se representa el 0 con 0 Voltios y el 1 con voltajes mayores a 2, además que estamos excluyendo las ondas de radio y los pulsos lumínicos.

### Señales digitales

Las señales digitales son señales discretas que tienen valores finitos y en sistemas binarios los valores son `Up` (1) y `Down` (0)

![Imagen de representacion, señales digitales](./img01.png)

### Señales analogicas

En las señales analogicas las **variaciones de voltaje, onda electromagnética, intensidad lumínica o cualquier otro fenómeno físico** medible tienen valores distintos de forma `continua` entre sus puntos más altos y más bajos.

En el caso de las señales digitales se representan como ondas `cuadradas`, en este caso se definen como ondas `senoidales`.

![Imagen de representacion, señales analogicas](./img02.png)

---

# Ancho de banda

Por definición el ancho de banda es la cantidad **máxima** de información (`bits`) que se puede enviar a través de un medio un momento dado.

![Ancho de banda](./img03.png)

## Medicion

En networking las mediciones de ancho de banda, velocidades, tasa de transferencia, etc. se hacen en **bits por segundo**, que es lo que se transporta por un medio, la unidad es el bit por segundo `bps`. 

> Es importante no confundir bits con bytes, que es una unidad de información compuesta por 8 bits: `1 byte = 8 bits`

Los `bytes` componen la información que, *por ejemplo*, hacen a un archivo, ya sea de imagen, de audio, un documento de texto, etc.

El `bit` es la unidad mínima de información, lo que compone los `bytes`.