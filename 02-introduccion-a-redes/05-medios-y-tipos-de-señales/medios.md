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

---

# Velocidad de transmision

El **ancho de banda** es la cantidad de información que recibes cada segundo, mientras que la velocidad es cuán rápido esa información se recibe o descarga. Este término se puede definir como la velocidad a la que se transmite la información.

Cuando un usuario adquiere un paquete con una empresa prestadora de servicios de internet, recibe, por ejemplo, 10 `mbps`, 30 `mbps`, 100 `mbps`, etc. Y esto se refiere a la cantidad de datos que podemos descargar o subir a la red.

## Latencia

Es el tiempo total que transcurre desde que envía una información, hasta que la misma llega a un receptor. Su valor de medición se hace en `milisegundos`, también se conoce como `ping` y está presente en actividades que realiza cotidianamente como jugar en línea o hacer videollamadas.

El protocolo de capa 3 del modelo `OSI` que nos permite medir la latencia es el protocolo `ICMP`, y el programa `ping` es el más utilizado para no solo hacer estas mediciones sino también corroborar que efectivamente un paquete sale de un hosts llega a destino y regresa al origen.

## Tasa de transferencia

Una tasa de transferencia de datos (`DTR`) es la velocidad a la que se pueden transmitir los
datos entre dispositivos. Esto a veces se denomina **rendimiento**.

La tasa de transferencia de un dispositivo a menudo se expresa en `kilobits` o `megabits` por segundo, abreviados como `kbps` y `mbps` respectivamente.

# Calcular la velocidad de transferencia

Se calcula la velocidad de transferencia dividiendo la cantidad de datos entre el tiempo de transferencia.

Reemplaza la cantidad de datos (`D`) y el tiempo de transferencia (`T`) en la ecuación `V = D / T` para encontrar la tasa o velocidad (`V`).

Por ejemplo, se transfiere `25 MB` en 2 minutos. Lo primero que debes hacer es convertir los 2 minutos a segundos. Entonces:

``` text
V = 25MB / 120s
V = 0,208 MB/s
```

---

# Medios de transmision guiada

Los medios de transmisión guiados están
constituidos por cables que se encargan de la
conducción (o guiado) de las señales desde un
extremo al otro.

La velocidad de transmisión depende directa-
mente de la distancia entre los terminales, y de

si el medio se utiliza para realizar un enlace
punto a punto o un enlace multipunto. Debido a
esto, los diferentes medios de transmisión
tendrán diferentes velocidades de conexión que
se adaptarán a utilizaciones dispares.
Dentro de los medios de transmisión guiados,

los más utilizados en el campo de las telecomu-
nicaciones y la interconexión de computadoras

son tres: cable de par trenzado, cable coaxial
y fibra óptica.

## Cable de par trenzado UTP

El cable de par trenzado es el tipo de cable más
utilizado en redes LAN y está tipificado en el
estándar Ethernet.
Se trata de pares de hilos trenzados de manera
helicoidal, estos hilos están hechos de aleaciones
de cobre o aluminio y conducen corrientes
eléctricas.

### Conectores en cables UTP

RJ45 es una interfaz física comúnmente utilizada
para conectar redes de computadoras con
cableado estructurado. Posee ocho pines o
conexiones eléctricas, que normalmente se usan
como extremos de cables de par trenzado (UTP).
Es utilizada comúnmente con estándares como
TIA/EIA-568-B o TIA/EIA-568-A, que define la
disposición de los pines o wiring pinout según el
código de colores bajo las normas TIA/EIA-568-B
o TIA/EIA-568-A.

### Normas y códigos de colores

Cuando hablamos de vías de comunicación
tenemos que identificar los roles de estas vías
o canales. Un canal es para el envío de datos
mientras que el otro canal es para la recepción
y en sistemas electrónicos se denominan de la
siguiente manera:
● Rx: receiver o receptor de señales.
● Tx: transmitter o transmisor de señales.

En el cable de par trenzado se usan un par para
enviar señales (Tx) y otro para para recibir
señales (Rx), tanto en la interfaz de red como en
los pines del conector existe una relación con los
pares para enviar y recibir señales.

### Armado de cables: recto y cruzado

Cuando se arma un cable o se compra ya
armado se indica el tipo de armado según la
norma usada.

● Cable recto: usa la misma norma en ambos
extremos, ya sea A o B. RJ-45 Plug

● Cable cruzado o crossover: usa normas
distintas en cada extremo.