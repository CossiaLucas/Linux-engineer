# Modelo TCP/IP

## 1. ¿Qué es el modelo TCP/IP?

El modelo **TCP/IP** describe la arquitectura de comunicación utilizada por las redes actuales, incluida Internet. Define cómo se generan los datos, cómo se identifican las aplicaciones y los equipos, cómo se transporta la información y cómo se entrega a través de distintos medios de red.

Su objetivo es permitir la comunicación **de extremo a extremo** entre aplicaciones que pueden ejecutarse en equipos y redes diferentes.

TCP/IP es tanto el nombre habitual de una familia de protocolos como el de la arquitectura organizada en capas. No es un único protocolo: incluye protocolos con funciones distintas, como HTTP, TCP, UDP, IP, Ethernet y DNS.

A diferencia del modelo OSI, que tiene siete capas, TCP/IP suele representarse con **cuatro capas**:

| TCP/IP | Función principal | Equivalencia aproximada en OSI |
|---|---|---|
| 4. Aplicación | Servicios y protocolos utilizados por las aplicaciones | Aplicación, presentación y sesión (7, 6 y 5) |
| 3. Transporte | Comunicación entre procesos mediante puertos | Transporte (4) |
| 2. Internet | Direccionamiento IP y encaminamiento entre redes | Red (3) |
| 1. Acceso a la red | Tramas, direcciones físicas y transmisión por el medio | Enlace de datos y física (2 y 1) |

La equivalencia es aproximada: los modelos organizan las funciones de manera diferente y no existe una correspondencia perfecta entre todas sus capas.

## 2. Encapsulamiento: cómo viajan los datos

Cuando una aplicación envía información, los datos atraviesan las capas de TCP/IP. Cada capa agrega información de control —normalmente una cabecera— para que la capa equivalente del destino pueda interpretar y procesar lo recibido. Este proceso se denomina **encapsulamiento**.

En el equipo receptor ocurre el proceso inverso, llamado **desencapsulamiento**.

| Capa | Unidad de datos habitual | Información relevante |
|---|---|---|
| Aplicación | Datos o mensaje | Formato y contenido definido por el protocolo de aplicación |
| Transporte | Segmento (TCP) o datagrama (UDP) | Puertos de origen y destino y control propio de TCP o UDP |
| Internet | Paquete o datagrama IP | Direcciones IP de origen y destino |
| Acceso a la red | Trama | Direcciones físicas, como MAC en Ethernet, y datos de control de enlace |

La capa de acceso a la red finalmente transmite los bits por el medio físico: cobre, fibra óptica o un enlace inalámbrico.

> **Idea clave:** transporte identifica los procesos mediante puertos; IP permite llevar paquetes entre redes; y acceso a la red permite entregar tramas en el enlace correspondiente.

## 3. Capa 4: Aplicación

La capa de aplicación reúne los protocolos que utilizan los programas para intercambiar información y ofrecer servicios de red. En TCP/IP también incorpora funciones que en el modelo OSI se describen en las capas de sesión y presentación.

| Protocolo | Función | Puerto habitual |
|---|---|---:|
| HTTP | Transferencia de contenido web | TCP 80 |
| HTTPS | HTTP protegido mediante TLS | TCP 443 |
| FTP | Transferencia de archivos | TCP 20/21, según el uso |
| SSH | Acceso remoto seguro y administración | TCP 22 |
| SMTP | Envío y transferencia de correo | TCP 25; 587 para envío autenticado |
| DNS | Resolución de nombres de dominio | UDP/TCP 53 |
| DHCPv4 | Asignación automática de configuración IPv4 | UDP 67/68 |

Los puertos indicados son valores habituales, no una garantía de que todo servicio esté configurado para utilizarlos. Un administrador puede cambiar el puerto de escucha.

### 3.1. Relación cliente-servidor

Muchas aplicaciones de red utilizan una arquitectura cliente-servidor:

- **Cliente:** programa que inicia una solicitud para utilizar un servicio.
- **Servidor:** programa que escucha solicitudes y ofrece un servicio.

Por ejemplo, un navegador web actúa como cliente y un servidor web como Apache o Nginx atiende las solicitudes.

El rol depende del software y del servicio que se ejecuta, no necesariamente del hardware. Una computadora personal puede actuar como servidor si comparte archivos, aloja una página web o brinda otro servicio. Un mismo equipo puede ser cliente y servidor al mismo tiempo, según la comunicación considerada.

### 3.2. Ejemplo: compartir archivos en una LAN

Supongamos que el equipo `192.168.1.100` comparte una carpeta. Los equipos `192.168.1.15`, `192.168.1.90` y `192.168.1.200` acceden a ella.

- `192.168.1.100` ejecuta el servicio de archivos y cumple el rol de servidor.
- Los otros equipos ejecutan aplicaciones cliente que solicitan acceder al recurso.
- Todos deben contar con conectividad de red y permisos adecuados para utilizar la carpeta.

## 4. Capa 3: Transporte

La capa de transporte permite la comunicación **entre procesos o aplicaciones** que se ejecutan en los hosts. Para identificar a qué aplicación debe entregarse la información, utiliza números de puerto.

Los dos protocolos de transporte más conocidos son **TCP** y **UDP**.

### 4.1. Puertos de red

Un puerto es un número lógico de 16 bits que identifica un extremo de comunicación asociado a un proceso o servicio. Sus valores van desde `0` hasta `65535`.

| Rango | Clasificación | Uso general |
|---|---|---|
| `0–1023` | Puertos conocidos (*well-known*) | Servicios ampliamente estandarizados |
| `1024–49151` | Puertos registrados | Aplicaciones y servicios registrados |
| `49152–65535` | Puertos dinámicos o privados | Habitualmente usados como puertos temporales de cliente |

Los sistemas operativos suelen asignar automáticamente un puerto de origen temporal al cliente. El servidor normalmente escucha en un puerto conocido o configurado.

### 4.2. Ejemplo de comunicación mediante puertos

Supongamos que un usuario abre desde su navegador una aplicación web alojada en `192.168.1.200`, que escucha en el puerto `8080`.

```text
CLIENTE                                      SERVIDOR
IP: 192.168.1.15                             IP: 192.168.1.200
Google Chrome                                Servidor web Apache
------------------------------------------------------------------
Puerto origen: 35665                         Puerto destino: 8080
Puerto destino: 8080                         Puerto origen: 8080
```

El navegador utiliza el puerto temporal `35665` y se conecta al puerto `8080` del servidor. Las respuestas se dirigen al puerto temporal del cliente.

Para acceder a un servicio en un puerto no estándar, el cliente debe conocerlo:

```text
http://192.168.1.200:8080
```

El `:8080` indica el puerto al que debe conectarse el navegador.

Una comunicación TCP se identifica mediante los extremos de origen y destino —direcciones IP y puertos— y el protocolo de transporte. Esta combinación permite distinguir conexiones concurrentes.

### 4.3. TCP: transmisión confiable y orientada a conexión

**TCP (Transmission Control Protocol)** es un protocolo de transporte orientado a conexión. Antes de intercambiar datos establece un estado de comunicación entre ambos extremos.

Sus características principales son:

- Proporciona un flujo de bytes confiable y ordenado.
- Detecta pérdidas mediante números de secuencia y acuses de recibo (ACK).
- Puede retransmitir datos que no fueron confirmados.
- Evita entregar datos duplicados a la aplicación.
- Implementa mecanismos de control de flujo y control de congestión.

TCP no garantiza que la red nunca pierda paquetes; ofrece mecanismos para detectar y recuperarse de determinadas pérdidas mientras la conexión pueda mantenerse.

#### 4.3.1. Segmentación y cabecera TCP

La aplicación entrega datos a TCP. Si el volumen de información lo requiere, TCP los divide en unidades más pequeñas llamadas **segmentos**.

Cada segmento incluye una cabecera TCP con campos como:

- **Puerto de origen y destino:** identifican los extremos de la comunicación.
- **Número de secuencia:** permite ordenar los bytes transmitidos.
- **Número de acuse de recibo (ACK):** indica qué datos se recibieron y qué se espera a continuación.
- **Flags o indicadores:** controlan estados y funciones de la conexión, como SYN, ACK, FIN y RST.
- **Ventana:** participa en el control de flujo.
- **Checksum:** permite detectar corrupción en la cabecera y los datos del segmento.

Los números de secuencia y ACK se refieren a posiciones dentro del flujo de bytes, no necesariamente a un número simple asignado a cada segmento.

#### 4.3.2. Acuses de recibo y retransmisión

Cuando un extremo recibe datos correctamente, puede enviar un ACK que confirma la recepción. Si no llega una confirmación dentro del tiempo esperado, TCP puede retransmitir los datos.

La ausencia de un ACK no demuestra por sí sola que el segmento original se haya perdido: también puede haberse perdido o demorado el propio ACK. TCP gestiona estas situaciones mediante temporizadores y otros mecanismos.

**Importante:** TCP no necesariamente espera un ACK por cada segmento antes de enviar el siguiente. Utiliza ventanas deslizantes, que permiten mantener varios bytes o segmentos en tránsito al mismo tiempo y mejorar el rendimiento.

#### 4.3.3. Establecimiento de conexión: three-way handshake

Antes del intercambio normal de datos, TCP establece la conexión mediante el **saludo de tres vías**:

1. **SYN:** el cliente solicita iniciar una conexión y comunica su número de secuencia inicial.
2. **SYN-ACK:** el servidor acepta la solicitud y confirma el SYN recibido; a la vez, envía su propio SYN.
3. **ACK:** el cliente confirma el SYN del servidor. La conexión queda establecida.

```text
CLIENTE                                  SERVIDOR
   |                                         |
   | ------------ SYN -------------------->  |
   | <--------- SYN + ACK -----------------  |
   | ------------ ACK -------------------->  |
   |                                         |
   |          Conexión establecida           |
```

Al finalizar la comunicación, TCP realiza un intercambio de segmentos con el indicador FIN y sus correspondientes ACK para cerrar ordenadamente la conexión. Un cierre abrupto también puede producirse mediante RST.

### 4.4. UDP: transmisión sin conexión

**UDP (User Datagram Protocol)** es un protocolo de transporte no orientado a conexión. Envía datagramas sin establecer previamente una conexión mediante un saludo como el de TCP.

Características principales:

- Tiene una cabecera más pequeña y menor sobrecarga que TCP.
- Utiliza puertos para entregar los datagramas a las aplicaciones.
- No garantiza la entrega, el orden ni la ausencia de duplicados.
- No realiza retransmisiones automáticas ni control de congestión equivalente al de TCP.
- Incluye un checksum para detectar errores; la detección no implica que UDP corrija o retransmita los datos.

UDP suele elegirse cuando importa reducir la latencia, cuando la aplicación puede tolerar pérdidas o cuando implementa sus propios mecanismos de confiabilidad.

Ejemplos de uso:

- Consultas DNS habituales.
- Voz y video en tiempo real.
- Juegos en línea.
- Streaming y protocolos multimedia, como RTP.
- Aplicaciones que implementan sus propios mecanismos de confirmación o recuperación.

### 4.5. Comparación entre TCP y UDP

| Característica | TCP | UDP |
|---|---|---|
| Tipo | Orientado a conexión | Sin conexión |
| Establecimiento previo | Sí, normalmente mediante handshake | No |
| Entrega confiable | Sí, mediante confirmaciones y retransmisiones | No garantizada |
| Orden de datos | Mantiene el orden del flujo entregado a la aplicación | No garantiza orden |
| Retransmisiones | Sí | No automáticas |
| Control de flujo | Sí | No |
| Control de congestión | Sí | No equivalente incorporado |
| Sobrecarga | Mayor | Menor |
| Usos típicos | Web, SSH, transferencia de archivos, correo | DNS, voz, video, juegos y tráfico en tiempo real |

No es correcto decir que UDP carece por completo de control de errores: dispone de checksum para detectar corrupción, pero no proporciona los mecanismos de entrega confiable y recuperación de TCP.

## 5. Capa 2: Internet

La capa de Internet se encarga del **direccionamiento lógico y del encaminamiento de paquetes entre redes**. Su protocolo principal es IP (*Internet Protocol*).

IP permite que un paquete salga de una red y atraviese routers hasta alcanzar la red de destino. Es un servicio de mejor esfuerzo (*best effort*): no garantiza por sí mismo que los paquetes lleguen, que lo hagan en orden ni que no se dupliquen.

### 5.1. IPv4 e IPv6

- **IPv4:** utiliza direcciones de 32 bits, representadas habitualmente como cuatro octetos decimales, por ejemplo `192.168.1.20`.
- **IPv6:** utiliza direcciones de 128 bits, representadas en hexadecimal y separadas por dos puntos, por ejemplo `2001:db8::20`.

IPv6 amplía enormemente el espacio de direccionamiento disponible e incorpora otros cambios en el funcionamiento del protocolo. No es simplemente una dirección IPv4 más larga.

### 5.2. Paquetes IP y cabecera

Cuando la capa de transporte entrega un segmento TCP o un datagrama UDP a IP, la capa de Internet lo encapsula en un **paquete IP** (también denominado datagrama IP).

La cabecera IP incluye información necesaria para transportar el paquete, entre ella:

- Dirección IP de origen.
- Dirección IP de destino.
- Versión del protocolo IP.
- Longitud de la cabecera y del paquete, según la versión.
- Identificación del protocolo de capa superior (por ejemplo, TCP o UDP en IPv4).
- Tiempo de vida o límite de saltos (TTL en IPv4; Hop Limit en IPv6).

El paquete contiene la cabecera IP y los datos transportados. A diferencia de TCP, IP no utiliza puertos: los puertos pertenecen a la capa de transporte.

### 5.3. Direccionamiento y enrutamiento

El **direccionamiento** determina qué direcciones IP identifican al origen y al destino. El **enrutamiento** determina por qué camino se deben enviar los paquetes para alcanzar una red de destino.

Los routers interconectan redes diferentes. Analizan la dirección IP de destino y consultan su tabla de enrutamiento para decidir por qué interfaz o próximo salto reenviar el paquete.

Un router no necesita conocer el contenido de la aplicación para realizar el reenvío IP: su función principal es encaminar paquetes según la información de red.

### 5.4. Comunicación dentro de la misma subred

Supongamos que dos equipos tienen estas configuraciones:

```text
PC A: 192.168.1.15/24
PC B: 192.168.1.90/24
```

Ambos pertenecen a `192.168.1.0/24`. El PC A determina que el destino está en su propia subred y puede enviarle el tráfico directamente a través de la LAN.

En una red Ethernet, si no conoce la dirección MAC del destino, PC A utiliza ARP para resolver la dirección IPv4 de PC B a su dirección MAC. Luego construye una trama Ethernet dirigida a esa MAC. El switch reenvía la trama hacia el puerto correspondiente.

### 5.5. Comunicación entre subredes y gateway

Supongamos:

```text
PC A:                  192.168.1.15/24
Gateway de PC A:       192.168.1.1

Interfaz del router:   10.5.0.1/24
Servidor:              10.5.0.23/24
```

PC A detecta que `10.5.0.23` no pertenece a su subred. Por lo tanto, envía el paquete a su **gateway predeterminado**, normalmente la interfaz del router conectada a su LAN.

El router recibe el paquete, consulta su tabla de enrutamiento y lo reenvía hacia la red `10.5.0.0/24`.

```text
PC A                 ROUTER                         SERVIDOR
192.168.1.15         192.168.1.1 / 10.5.0.1         10.5.0.23
    |                       |                            |
    |---- paquete IP ------>|                            |
    |                       |---- paquete IP ----------> |
```

El gateway es la dirección del próximo salto al que un host envía tráfico destinado a otras redes. En una LAN doméstica suele ser la dirección IP local del router.

**Distinción importante:** al pasar por un router, las direcciones MAC de la trama cambian en cada enlace. En condiciones normales, las direcciones IP de origen y destino del paquete se mantienen de extremo a extremo. Existen excepciones, como cuando se utiliza NAT.

### 5.6. Protocolos de enrutamiento y métricas

Los routers pueden aprender rutas de forma estática o mediante protocolos de enrutamiento dinámico.

- **RIP:** protocolo de enrutamiento interior que utiliza, entre otros criterios, el número de saltos como métrica.
- **OSPF:** protocolo de estado de enlace utilizado para intercambiar información de rutas dentro de un sistema autónomo.
- **BGP:** protocolo utilizado para intercambiar información de enrutamiento entre sistemas autónomos, fundamental para el funcionamiento global de Internet.

Una **métrica** es un valor utilizado para comparar rutas. Puede representar saltos, costo, ancho de banda, retardo u otros criterios, según el protocolo. La ruta elegida depende de las reglas y métricas de cada protocolo y de la tabla de enrutamiento.

## 6. Capa 1: Acceso a la red

La capa de acceso a la red reúne las funciones necesarias para transportar paquetes IP sobre una tecnología de enlace concreta. Incluye aspectos de las capas física y de enlace de datos del modelo OSI.

En una LAN Ethernet, esta capa se ocupa principalmente de:

- Encapsular paquetes IP dentro de tramas Ethernet.
- Identificar interfaces mediante direcciones MAC.
- Controlar el acceso al medio y el formato de las tramas.
- Transmitir y recibir bits mediante la interfaz de red (NIC) y el medio físico.

La tecnología utilizada puede ser Ethernet sobre cobre, fibra óptica o Wi-Fi, entre otras.

### 6.1. Dirección MAC

La dirección MAC (*Media Access Control*) es un identificador utilizado en la comunicación de capa de enlace. En Ethernet suele tener 48 bits y se representa mediante seis pares de dígitos hexadecimales.

```text
30:9C:23:A1:2D:CE
```

Una dirección MAC identifica una interfaz en el contexto de la red de enlace. No debe confundirse con una dirección IP:

| Dirección MAC | Dirección IP |
|---|---|
| Identificador de capa de enlace | Dirección lógica de capa de Internet |
| Se utiliza para entregar tramas en el enlace local | Se utiliza para identificar origen y destino entre redes |
| En Ethernet suele tener 48 bits | IPv4 tiene 32 bits; IPv6 tiene 128 bits |
| Se utiliza en cada tramo de enlace | Normalmente se mantiene de origen a destino, salvo traducciones como NAT |

Las direcciones MAC pueden modificarse o suplantarse mediante software; por eso, no es correcto considerarlas una identidad inmutable o una garantía de seguridad.

### 6.2. Tramas Ethernet

Antes de transmitir un paquete IP por Ethernet, se encapsula dentro de una **trama**.

Una trama Ethernet incluye, entre otros campos:

- Dirección MAC de destino.
- Dirección MAC de origen.
- Campo de tipo o longitud.
- Datos transportados (por ejemplo, un paquete IP).
- Secuencia de verificación de trama (FCS), utilizada para detectar errores.

La trama se utiliza para la entrega en el enlace local. Cuando un paquete atraviesa un router, el router elimina la trama recibida y genera una nueva para el siguiente enlace.

### 6.3. Subcapas LLC y MAC

En el modelo IEEE 802, la capa de enlace suele describirse mediante dos subcapas:

- **LLC (Logical Link Control):** proporciona una interfaz lógica entre los protocolos de capas superiores y la capa de enlace. Participa en la identificación o multiplexación del protocolo transportado.
- **MAC (Media Access Control):** define aspectos del acceso al medio y del direccionamiento físico de las tramas, como las direcciones MAC de origen y destino.

En las redes Ethernet conmutadas modernas, los enlaces suelen funcionar en full-duplex, lo que permite transmitir y recibir simultáneamente y evita las colisiones propias de los antiguos segmentos Ethernet compartidos mediante hubs. El método CSMA/CD se asocia al Ethernet compartido half-duplex y no se utiliza en enlaces full-duplex conmutados.

### 6.4. Switch y hub

- **Hub o concentrador:** dispositivo antiguo de capa física que repite la señal recibida hacia los demás puertos. No aprende direcciones MAC ni decide a qué puerto reenviar una trama.
- **Switch o conmutador:** dispositivo de capa 2 que aprende direcciones MAC y construye una tabla para reenviar las tramas hacia el puerto donde se encuentra el destino. Si desconoce el destino, puede inundar la trama por los puertos correspondientes de la VLAN, excepto el de entrada.

El switch no enruta entre subredes IP diferentes por el solo hecho de conocer direcciones MAC. Para comunicar subredes se necesita una función de capa 3, como la de un router o switch multicapa.

### 6.5. ARP: relación entre IPv4 y MAC

En una LAN Ethernet con IPv4, el host necesita conocer la dirección MAC del siguiente salto para construir la trama. Para ello utiliza **ARP (Address Resolution Protocol)**.

Ejemplo: PC A quiere enviar un paquete a `192.168.1.90`, que está en su misma subred, pero desconoce su MAC.

1. PC A consulta su caché ARP.
2. Si no encuentra la asociación, envía una solicitud ARP en broadcast preguntando quién tiene `192.168.1.90`.
3. El equipo que utiliza esa IPv4 responde indicando su dirección MAC.
4. PC A guarda temporalmente la asociación en su caché ARP y envía la trama Ethernet al destino.

Si el destino está en otra subred, PC A no busca la MAC del host remoto: busca la MAC de su **gateway** y entrega la trama al router. El paquete IP conserva la dirección IP del servidor remoto como destino.

ARP se utiliza con IPv4. En IPv6, la resolución de vecinos se realiza mediante Neighbor Discovery Protocol (NDP), que utiliza ICMPv6.

## 7. Ejemplo completo: abrir una página web

Supongamos que una computadora con IP `192.168.1.15` abre en su navegador:

```text
http://192.168.1.200:8080
```

El servidor web está en `192.168.1.200` y escucha en TCP `8080`. Si ambos están en la misma subred, el intercambio simplificado es:

1. **Aplicación:** el navegador genera una solicitud HTTP dirigida al servidor.
2. **Transporte:** TCP establece la conexión mediante SYN, SYN-ACK y ACK. Luego transporta los datos usando un puerto de origen temporal (por ejemplo, `35665`) y el puerto destino `8080`.
3. **Internet:** IP agrega la dirección de origen `192.168.1.15` y la dirección de destino `192.168.1.200`.
4. **Acceso a la red:** Ethernet encapsula el paquete IP en una trama con la MAC de origen y la MAC del servidor como destino.
5. **Red local:** el switch reenvía la trama al puerto donde aprendió la MAC del servidor.
6. **Servidor:** recibe la trama, procesa el paquete IP, entrega el segmento TCP al puerto `8080` y el servidor web procesa la solicitud HTTP.
7. **Respuesta:** el servidor devuelve la información siguiendo el proceso inverso, con los puertos de transporte correspondientes.

Si el servidor estuviera en otra subred, la trama inicial tendría como MAC de destino la del gateway, y el router encaminaría el paquete IP hacia la red remota.

## 8. Herramientas para observar el modelo en la práctica

### 8.1. Wireshark

Wireshark permite capturar y analizar tráfico de red. Es útil para observar cómo se relacionan las capas:

- Ethernet: direcciones MAC de origen y destino.
- IPv4/IPv6: direcciones IP y campos de la cabecera.
- TCP/UDP: puertos y campos de transporte.
- DNS, HTTP y otros protocolos: información de aplicación, cuando no está cifrada.

Filtros de visualización útiles:

```text
ip
ipv6
arp
tcp
udp
dns
http
tcp.port == 8080
ip.addr == 192.168.1.200
```

HTTPS cifra el contenido de aplicación mediante TLS; por eso, una captura normal permite observar metadatos de la conexión, pero no necesariamente leer el contenido HTTP.

### 8.2. Comandos útiles en Linux

```bash
ip addr
```
Muestra las interfaces y sus direcciones IP.

```bash
ip route
```
Muestra la tabla de rutas y permite identificar la ruta predeterminada.

```bash
ip neigh
```
Muestra la tabla de vecinos, que en IPv4 incluye asociaciones aprendidas mediante ARP.

```bash
ss -tulpen
```
Muestra sockets TCP y UDP, puertos en escucha y procesos asociados (algunos detalles requieren privilegios).

```bash
ping 192.168.1.200
```
Prueba la conectividad IP mediante ICMP. Que no haya respuesta no demuestra necesariamente que el host esté apagado: un firewall puede bloquear ICMP.

```bash
traceroute 8.8.8.8
```
Permite observar los saltos de capa 3 que responden en la ruta hacia un destino. Según la distribución, puede ser necesario instalar la herramienta o utilizar `tracepath`.

## 9. Resumen de las cuatro capas

| Capa | Pregunta que responde | Protocolos o tecnologías de ejemplo |
|---|---|---|
| Aplicación | ¿Qué información o servicio se intercambia? | HTTP, HTTPS, DNS, DHCP, SSH, SMTP |
| Transporte | ¿A qué proceso se entrega y cómo se transportan los datos? | TCP, UDP |
| Internet | ¿A qué host y red se dirige el paquete? | IPv4, IPv6, ICMP |
| Acceso a la red | ¿Cómo se entrega la trama por el enlace local? | Ethernet, Wi-Fi, MAC, ARP para IPv4 |