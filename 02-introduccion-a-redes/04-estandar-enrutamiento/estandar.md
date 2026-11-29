# Parte I — Ethernet y dispositivos de red

## 1. Ethernet

**Ethernet** es una familia de tecnologías y estándares utilizados principalmente en redes LAN cableadas. Define el formato de las tramas, el direccionamiento de enlace, el acceso al medio y aspectos de la transmisión física.

Ethernet abarca principalmente dos capas OSI:

- **Capa 1 — Física:** medios, conectores, señalización y velocidades.
- **Capa 2 — Enlace de datos:** tramas, direcciones MAC y acceso al medio.

Estándares relacionados:
- **IEEE 802.3:** Ethernet, incluyendo MAC y la capa física.
- **IEEE 802.2:** especificación histórica de LLC en redes IEEE 802.

### 1.1. Subcapas LLC y MAC

La capa de enlace IEEE 802 suele dividirse en:

- **LLC (Logical Link Control):** interfaz lógica entre protocolos superiores —como IP— y la capa de enlace. Ayuda a identificar o multiplexar el protocolo transportado.
- **MAC (Media Access Control):** controla aspectos del acceso al medio y del direccionamiento de enlace. En Ethernet utiliza direcciones MAC de origen y destino y define el formato de la trama.

La capa física transmite señales y bits; por sí sola no identifica dispositivos ni organiza el flujo en tramas. La capa de enlace agrega esas funciones.

## 2. Trama Ethernet

Cuando un paquete IP se transmite por Ethernet, se encapsula dentro de una **trama** (*frame*), que es la unidad de datos de la capa de enlace.

| Campo | Tamaño | Función |
|---|---:|---|
| Preámbulo | 7 bytes | Sincronización entre emisor y receptor |
| SFD (delimitador de inicio) | 1 byte | Marca el inicio de la trama |
| MAC destino | 6 bytes | Interfaz de enlace destinataria |
| MAC origen | 6 bytes | Interfaz de enlace emisora |
| Etiqueta 802.1Q | 4 bytes, opcional | VLAN y prioridad |
| EtherType | 2 bytes | Identifica el protocolo encapsulado, por ejemplo IPv4/IPv6 |
| Payload | 46–1500 bytes en Ethernet clásico sin etiqueta | Datos de capas superiores, por ejemplo un paquete IP |
| FCS | 4 bytes | Verificación de errores mediante CRC |

**Precisiones importantes:**
- La etiqueta 802.1Q es opcional y agrega cuatro bytes.
- En Ethernet II, EtherType identifica el protocolo encapsulado. En IEEE 802.3, el campo equivalente puede interpretarse como longitud y utilizar LLC/SNAP para identificar el protocolo.
- El preámbulo, SFD y el intervalo entre tramas se transmiten en el medio, pero no se cuentan como parte del tamaño de trama habitual.
- Una trama Ethernet clásica mide como mínimo 64 bytes desde MAC destino hasta FCS; el máximo común es 1518 bytes sin etiqueta y 1522 con una etiqueta 802.1Q.
- La MTU Ethernet habitual para el paquete IP es 1500 bytes. Las tramas jumbo dependen del soporte de los equipos.

### 2.1. FCS y CRC

El **FCS (Frame Check Sequence)** contiene un valor calculado mediante CRC (*Cyclic Redundancy Check*). El receptor vuelve a calcularlo y, si detecta una discrepancia, normalmente descarta la trama. CRC detecta errores; no corrige los datos ni solicita por sí mismo una retransmisión.

### 2.2. Encapsulamiento

En una conexión web, una trama Ethernet puede contener un paquete IP, que contiene un segmento TCP, que transporta datos HTTP:

```text
TRAMA ETHERNET
┌──────────────────────────────────────────┐
│ MAC destino | MAC origen | EtherType     │
│  ┌────────────────────────────────────┐  │
│  │ PAQUETE IP                         │  │
│  │  ┌──────────────────────────────┐  │  │
│  │  │ SEGMENTO TCP | Datos HTTP    │  │  │
│  │  └──────────────────────────────┘  │  │
│  └────────────────────────────────────┘  │
│ FCS                                      │
└──────────────────────────────────────────┘
```

## 3. Medios, tecnologías y velocidades

Ethernet define variantes según el medio, señalización, velocidad y distancia.

- **Par trenzado de cobre:** muy habitual en LAN; utiliza conectores 8P8C, comúnmente llamados RJ-45.
- **Fibra óptica:** transmite señales luminosas, permite mayores distancias y es inmune a interferencias electromagnéticas.
- **Coaxial:** utilizado en Ethernet antiguo; hoy sigue presente en otras tecnologías, como redes de acceso de TV y cablemódem.

La distancia depende de la variante Ethernet, cable, categoría, instalación y transceptores.

### 3.1. Nomenclatura

Ejemplo: `1000BASE-T`.

- `1000`: velocidad nominal de 1000 Mbit/s (1 Gbit/s).
- `BASE`: transmisión en banda base.
- `T`: variante física sobre par trenzado.

| Tecnología | Velocidad | Medio habitual | Distancia típica |
|---|---:|---|---:|
| 10BASE-T | 10 Mbit/s | Par trenzado | 100 m |
| 100BASE-TX | 100 Mbit/s | Par trenzado | 100 m |
| 1000BASE-T | 1 Gbit/s | Par trenzado | 100 m |
| 1000BASE-SX | 1 Gbit/s | Fibra multimodo | Cientos de metros, según fibra/óptica |
| 1000BASE-LX | 1 Gbit/s | Fibra, habitualmente monomodo | Varios kilómetros, según óptica |
| 10GBASE-T | 10 Gbit/s | Par trenzado adecuado | Hasta 100 m con cableado apropiado |

**Corrección del material:** `10BASE-T` utiliza par trenzado, no coaxial grueso. La referencia a 500 m corresponde a Ethernet coaxial antiguo como 10BASE5.

Topologías históricas y actuales:
- **Bus:** Ethernet coaxial antiguo, medio compartido.
- **Estrella con hub:** todos los equipos conectados al concentrador, que repite señales.
- **Estrella con switch:** cada equipo conectado a un puerto del switch; es la topología predominante hoy.

## 4. NIC o interfaz de red

La **NIC (Network Interface Card)** permite que un dispositivo se conecte a una red. Puede ser Ethernet cableada, Wi-Fi integrada o un adaptador externo.

Una interfaz puede tener:
- Dirección MAC para la comunicación de enlace.
- Una o más direcciones IP.
- Un controlador que permite al sistema operativo interactuar con el hardware.

Un host puede tener varias NIC (Ethernet y Wi-Fi, por ejemplo), cada una con su propia configuración IP. También se pueden asignar varias IP a una misma interfaz.

En Linux:

```bash
ip link
ip addr
```

`ip link` muestra interfaces y propiedades de enlace; `ip addr` muestra las direcciones configuradas.

## 5. Dispositivos de red

### 5.1. Repetidor

Opera en **capa 1**. Recibe y regenera/retransmite señales para extender el alcance físico. No interpreta direcciones MAC o IP, no procesa tramas y no separa dominios de colisión.

### 5.2. Hub o concentrador

Es un repetidor multipuerto de capa 1. Cuando recibe una señal por un puerto, la repite hacia los demás.

Consecuencias:
- Todos los dispositivos comparten el mismo medio lógico.
- Comparten un dominio de colisión.
- El ancho de banda se comparte.
- En Ethernet half-duplex podían producirse colisiones y se utilizaba CSMA/CD.

Los hubs prácticamente desaparecieron de las LAN modernas y fueron reemplazados por switches.

### 5.3. Bridge o puente

Opera en **capa 2**. Conecta segmentos y reenvía tramas según las direcciones MAC que aprende.

- Aprende la MAC de origen y el segmento/puerto por el que llegó.
- Construye una tabla MAC.
- Reenvía tramas al segmento donde está el destino.
- Filtra tráfico que no necesita cruzar entre segmentos.

Históricamente se utilizaba para dividir redes compartidas y reducir colisiones. Los switches modernos realizan funciones equivalentes con múltiples puertos.

### 5.4. Switch o conmutador

Un switch Ethernet tradicional opera principalmente en **capa 2**. Aprende direcciones MAC y las asocia con sus puertos.

Ejemplo de aprendizaje:
1. PC-A, conectada al puerto 1, envía una trama.
2. El switch aprende la MAC de origen asociándola al puerto 1.
3. Busca la MAC destino en su tabla.
4. Si no la conoce, inunda la trama por los puertos de la misma VLAN, excepto el de entrada.
5. El destino responde y el switch aprende su MAC y puerto.
6. En adelante, reenvía las tramas conocidas únicamente por el puerto correspondiente.

Ejemplo de tabla:

| MAC | VLAN | Puerto |
|---|---:|---|
| `AA:AA:AA:AA:AA:AA` | 10 | Gi0/1 |
| `BB:BB:BB:BB:BB:BB` | 10 | Gi0/2 |

No confundir:
- **Tabla MAC del switch:** MAC → puerto/VLAN.
- **Caché ARP de un host/router:** IPv4 → MAC.

### 5.5. Dominios de colisión y broadcast

- En un hub, todos los puertos comparten un dominio de colisión.
- En un switch moderno, cada puerto constituye un dominio de colisión separado.
- Por defecto, los puertos de una misma VLAN pertenecen al mismo dominio de broadcast.
- Las VLAN separan dominios de broadcast.

En enlaces conmutados full-duplex no se producen colisiones Ethernet y no se utiliza CSMA/CD.

Un switch L2 no comunica automáticamente subredes IP diferentes. Para ello se necesita routing, realizado por un router o switch multicapa.

### 5.6. Comparación

| Dispositivo | Capa OSI | Procesa | Función |
|---|---|---|---|
| Repetidor | 1 | Señales/bits | Extender señal |
| Hub | 1 | Señales/bits | Repetir a todos los puertos |
| Bridge | 2 | Tramas/MAC | Filtrar y reenviar segmentos |
| Switch L2 | 2 | Tramas/MAC | Conmutar según tabla MAC |
| Router | 3 | Paquetes IP | Encaminarlos entre redes |
