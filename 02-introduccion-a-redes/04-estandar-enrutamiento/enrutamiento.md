# Parte II — Enrutamiento

## 6. ¿Qué es el enrutamiento?

El **enrutamiento (routing)** determina por dónde deben enviarse los paquetes IP para alcanzar una red destino. El **reenvío (forwarding)** es la acción concreta de transmitir un paquete por la interfaz elegida.

El router opera principalmente en la **capa 3** del modelo OSI.

Proceso simplificado:
1. Recibe una trama por una interfaz.
2. Extrae el paquete IP.
3. Examina la IP de destino.
4. Consulta su tabla de enrutamiento.
5. Determina el próximo salto y la interfaz de salida.
6. Encapsula el paquete en una nueva trama apropiada para el siguiente enlace.
7. Reenvía el paquete.

Ethernet transporta tramas en cada enlace; IP permite que el paquete viaje entre redes. Un paquete puede atravesar distintas tecnologías de enlace.

## 7. Saltos, métricas y TTL

Un **salto (hop)** es el paso de un paquete a través de un router hacia el siguiente segmento o red.

```text
LAN A ── R1 ── R2 ── R3 ── LAN B
          1     2     3
```

En el ejemplo, el tráfico atraviesa tres routers. Cada salto puede introducir latencia, pero menos saltos no garantiza por sí solo una ruta más rápida: también importan capacidad, congestión y calidad de los enlaces.

El **hop count** mide la cantidad de routers que atraviesa un paquete. Es una métrica simple, pero no representa necesariamente la calidad de una ruta.

Una **métrica** es un valor que un protocolo utiliza para comparar rutas. Puede considerar:
- Cantidad de saltos.
- Costo del enlace.
- Ancho de banda.
- Retardo.
- Otros criterios propios del protocolo.

Ejemplos:
- RIP utiliza el número de saltos.
- OSPF calcula un costo basado habitualmente en el ancho de banda de referencia/configurado.
- BGP utiliza atributos y políticas de selección de rutas, no simplemente la menor cantidad de saltos.

La **distancia administrativa** (en sistemas que utilizan este concepto, como Cisco) prioriza la fuente de una ruta cuando hay rutas aprendidas por distintos métodos. No es lo mismo que la métrica.

### 7.1. TTL y Hop Limit

El campo **TTL** de IPv4 y **Hop Limit** de IPv6 limita cuántos routers puede atravesar un paquete:
- Cada router que reenvía el paquete decrementa el valor.
- Si llega a cero, se descarta.
- Evita que un paquete permanezca circulando indefinidamente en un bucle.

Aunque TTL significa “tiempo de vida”, en IPv4 funciona en la práctica como un límite de saltos.

## 8. Gateway y next hop

El **gateway** o puerta de enlace es el dispositivo al que un host envía tráfico destinado a redes que no son la suya. Habitualmente es la interfaz de un router conectada a la LAN.

El **next hop** es el próximo router al que debe enviarse un paquete en su camino al destino final. No necesariamente es el router final.

```text
PC 192.168.1.20/24
Gateway 192.168.1.1
       |
     Router A ───── Router B ───── 10.20.0.0/16
```

El PC entrega el paquete al gateway. Router A puede tener a Router B como next hop. Router B continúa el encaminamiento.

El gateway de un host debe ser alcanzable desde su propia red local. En una LAN IPv4 típica, pertenece a la misma subred que el host.

## 9. Tabla de enrutamiento

La **routing table** contiene información que un host o router utiliza para decidir cómo enviar paquetes IP.

| Campo | Significado |
|---|---|
| Destino/prefijo | Red o dirección de destino |
| Máscara/prefijo | Tamaño de la red |
| Gateway/next hop | Próximo router, si corresponde |
| Interfaz | Interfaz de salida |
| Métrica | Costo asociado a la ruta |
| Origen | Conectada, estática o aprendida dinámicamente |

Una tabla normalmente indica el siguiente salto, no todo el camino hasta el destino. Cada router toma su propia decisión.

### 9.1. Tipos de rutas

- **Conectada directamente:** aparece cuando una interfaz está configurada y activa en una red.
- **Estática:** configurada manualmente por un administrador.
- **Dinámica:** aprendida mediante protocolos que intercambian información entre routers.
- **Por defecto:** se utiliza cuando no hay una ruta más específica que coincida con el destino.

Ruta por defecto:
- IPv4: `0.0.0.0/0`
- IPv6: `::/0`

### 9.2. Coincidencia de prefijo más largo

Si varias rutas coinciden con una dirección destino, normalmente se selecciona la de **prefijo más largo**, es decir, la más específica.

```text
10.0.0.0/8       vía Router A
10.20.0.0/16     vía Router B
10.20.30.0/24   vía Router C
```

Para `10.20.30.50`, se selecciona `10.20.30.0/24`. La ruta por defecto `/0` se usa si no hay una coincidencia más específica.

## 10. Encaminamiento directo e indirecto

- **Directo:** la red destino está conectada directamente al router. Puede enviar el paquete por esa interfaz sin otro router como next hop.
- **Indirecto:** la red destino no está conectada directamente. El paquete se envía a un gateway/next hop que continúa el recorrido.

Ejemplo indirecto:

```text
190.0.0.0/24 ── R1 ── 10.0.0.0/30 ── R2 ── 100.10.0.0/24
```

R1 necesita una ruta hacia R2 para alcanzar la red final.

## 11. Decisión de reenvío de un router

De forma simplificada:
1. Recibe la trama y extrae el paquete IP.
2. Lee la IP destino.
3. Consulta la tabla de rutas.
4. Selecciona la coincidencia de prefijo más largo.
5. Aplica criterios de preferencia/métrica si corresponde.
6. Determina interfaz y next hop.
7. Resuelve la dirección de enlace del siguiente salto si hace falta (ARP en IPv4/Ethernet).
8. Decrementa TTL/Hop Limit.
9. Encapsula en una nueva trama y reenvía.

Si no hay ruta válida ni ruta por defecto, el paquete no puede ser encaminado y puede generarse un mensaje ICMP de destino inalcanzable.

## 12. Routing estático y dinámico

### 12.1. Estático

Las rutas estáticas las configura manualmente un administrador.

Ventajas:
- Simples y previsibles en redes pequeñas.
- No requieren intercambiar actualizaciones.
- Permiten controlar explícitamente los caminos.

Desventajas:
- Requieren mantenimiento manual.
- No se adaptan automáticamente a fallas, salvo mecanismos adicionales.
- Pueden ser difíciles de mantener en redes grandes.

### 12.2. Dinámico

Los routers intercambian información mediante protocolos y calculan rutas según sus algoritmos y métricas.

- **RIP:** vector distancia; utiliza hop count y tiene un máximo de 15 saltos útiles.
- **OSPF:** estado de enlace; calcula rutas de menor costo dentro de un sistema autónomo.
- **BGP:** vector de caminos; intercambia rutas entre sistemas autónomos y es fundamental para el enrutamiento global de Internet.

El routing dinámico puede adaptarse a cambios de topología, aunque la convergencia depende del protocolo y la configuración.

## 13. Traceroute

`traceroute` permite observar los routers que responden a lo largo de una ruta. Utiliza valores TTL/Hop Limit progresivos para provocar respuestas de routers intermedios.

Linux:

```bash
traceroute 8.8.8.8
tracepath 8.8.8.8
```

Windows:

```powershell
tracert 8.8.8.8
```

Sirve para investigar rutas, latencia y posibles puntos donde deja de haber respuesta. Un salto que muestra `* * *` no demuestra necesariamente una falla: algunos routers filtran o limitan las respuestas utilizadas por traceroute y aun así reenvían tráfico.

## 14. Topología física y lógica

- **Topología física:** cómo están conectados físicamente dispositivos y enlaces.
- **Topología lógica:** cómo se organizan las redes IP, subredes y caminos de comunicación sobre esa infraestructura.

Varios routers pueden conectarse físicamente en serie, pero cada enlace entre routers puede pertenecer a una subred IP distinta. La redundancia requiere rutas alternativas y mecanismos de convergencia; tener cables redundantes no garantiza por sí solo recuperación ante fallas.

# Parte III — Gateway, NAT y port forwarding

## 15. Gateway predeterminado

El gateway predeterminado es la IP del router al que un host envía paquetes cuyo destino está fuera de su red local.

Ejemplo:

```text
PC
IP       192.168.1.20
Máscara  255.255.255.0 (/24)
Gateway  192.168.1.1
```

- Destino `192.168.1.50`: misma subred; comunicación directa en la LAN.
- Destino `8.8.8.8`: red remota; el PC entrega la trama a la MAC del gateway.

El paquete IP mantiene `8.8.8.8` como destino. El gateway debe ser alcanzable desde la interfaz local; una configuración incorrecta puede permitir la comunicación dentro de la LAN pero impedir el acceso a otras redes.

## 16. NAT (Network Address Translation)

**NAT** modifica direcciones IP de los paquetes al pasar por un router o firewall. En redes domésticas y pequeñas empresas se utiliza principalmente para que varios dispositivos con IPv4 privadas compartan una o pocas IPv4 públicas.

Rangos privados IPv4:

| Rango | Prefijo |
|---|---|
| `10.0.0.0–10.255.255.255` | `10.0.0.0/8` |
| `172.16.0.0–172.31.255.255` | `172.16.0.0/12` |
| `192.168.0.0–192.168.255.255` | `192.168.0.0/16` |

Las IP privadas no se enrutan globalmente en Internet.

### 16.1. NAT con sobrecarga / PAT

En hogares es habitual **PAT** (*Port Address Translation*), también llamado NAT overload o NAPT. Traduce direcciones y puertos para distinguir conexiones simultáneas.

```text
192.168.1.10:51000 ─┐
                    ├─ Router NAT ── 203.0.113.5:40001/40002 ── Internet
192.168.1.20:51000 ─┘
```

El router mantiene una tabla de traducciones. Cuando vuelven las respuestas, consulta esa tabla y las entrega al host privado correspondiente.

Flujo de una conexión saliente:
1. Un host privado genera un paquete a un servidor público.
2. El paquete llega al router NAT.
3. El router traduce la IP origen y, con PAT, posiblemente el puerto origen.
4. El servidor ve como origen la IP pública del router.
5. La respuesta vuelve a la IP/puerto públicos.
6. El router consulta la tabla y traduce el destino hacia el host interno.

**NAT no es routing:** routing decide por dónde enviar; NAT modifica información de direccionamiento. Un router puede enrutar sin NAT.

### 16.2. NAT y seguridad

NAT no reemplaza a un firewall. Que las conexiones entrantes no solicitadas normalmente carezcan de una traducción no convierte a NAT en una política de seguridad completa. El filtrado y control de acceso deben configurarse explícitamente.

### 16.3. Tipos tradicionales de NAT

- **Full-cone:** una asociación de IP/puerto interno con IP/puerto público puede permitir tráfico entrante desde hosts externos a esa asociación.
- **Restricted-cone:** permite tráfico entrante desde direcciones IP externas con las que el host interno se comunicó previamente.
- **Port-restricted-cone:** restringe además por el puerto externo.
- **Symmetric NAT:** la traducción puede variar según el destino (IP y puerto).

Estas categorías describen comportamientos de NAT, especialmente relevantes en conectividad P2P. Los equipos reales pueden combinar comportamientos y filtros.

## 17. Reenvío de puertos (Port Forwarding)

El **port forwarding** configura una regla en el router/firewall para que conexiones entrantes a un puerto público se redirijan a un host y puerto específicos de la red privada.

Ejemplo:

```text
Internet
IP pública del router: 203.0.113.5
Regla TCP puerto público 80
       -> 192.168.1.100 puerto interno 8000
Servidor: 192.168.1.100:8000
```

El usuario externo accede a `http://203.0.113.5`. El router redirige la conexión al servidor interno.

| Puerto externo | Protocolo | Host interno | Puerto interno | Servicio |
|---:|---|---|---:|---|
| 80 | TCP | `192.168.1.100` | 8000 | Aplicación web |
| 2222 | TCP | `192.168.1.50` | 22 | SSH, ejemplo |

El puerto externo e interno no tienen que coincidir.

Para que funcione:
1. El router debe tener una IP pública alcanzable (o existir una configuración equivalente en el proveedor).
2. El servicio debe estar escuchando en el host interno.
3. Los firewalls deben permitir el tráfico.
4. La IP del servidor interno debe ser estable (IP estática o reserva DHCP).
5. La regla debe apuntar al host, puerto y protocolo correctos.

**CGNAT:** si el proveedor utiliza Carrier-Grade NAT, una regla en el router doméstico normalmente no alcanza para recibir conexiones entrantes desde Internet. Se necesita una IP pública o una solución alternativa del proveedor.

### 17.1. Seguridad al publicar servicios

Abrir un puerto expone un servicio a intentos de conexión externos:
- Publicar solo lo necesario.
- Mantener el software actualizado.
- Utilizar autenticación fuerte y cifrado.
- Limitar IP de origen cuando sea posible.
- Evitar exponer paneles administrativos.
- Revisar logs y firewall.
- Preferir VPN para acceder a servicios internos de administración cuando sea viable.

Port forwarding no significa abrir todos los puertos: se limita a los necesarios.

# Parte IV — Práctica en Linux

## 18. Comandos útiles

Ver interfaces y direcciones:

```bash
ip link
ip addr
```

Ver rutas IPv4/IPv6:

```bash
ip route
ip -6 route
```

Ejemplo de salida:

```text
default via 192.168.1.1 dev enp0s3
192.168.1.0/24 dev enp0s3 proto kernel scope link src 192.168.1.20
```

- `default via 192.168.1.1`: gateway predeterminado.
- `dev enp0s3`: interfaz de salida.
- `192.168.1.0/24`: red conectada directamente.
- `src 192.168.1.20`: IP de origen preferida.

Tabla de vecinos:

```bash
ip neigh
```

En equipos Cisco, por ejemplo:

```text
show mac address-table
show interfaces status
show vlan brief
```

Captura de tráfico con tcpdump:

```bash
sudo tcpdump -i enp0s3
sudo tcpdump -i enp0s3 arp
sudo tcpdump -i enp0s3 'tcp port 22'
sudo tcpdump -i enp0s3 -nn host 192.168.1.100
```

`-nn` evita resolver nombres y puertos.

## 19. Ejemplo integrador: host accede a un servidor de Internet

```text
PC LAN:
IP       192.168.1.20/24
Gateway  192.168.1.1

Router:
LAN      192.168.1.1
WAN      203.0.113.5

Servidor público:
IP       198.51.100.20
Puerto   TCP 443
```

1. La aplicación inicia una conexión a `198.51.100.20:443`.
2. El host detecta que el destino no pertenece a `192.168.1.0/24`.
3. Consulta la ruta por defecto y entrega la trama a la MAC del gateway `192.168.1.1`.
4. El router consulta su tabla de rutas y determina la salida WAN.
5. NAT/PAT traduce la IP y posiblemente el puerto de origen privado.
6. El paquete atraviesa routers de Internet.
7. El servidor responde a la IP/puerto públicos observados.
8. El router consulta la tabla NAT y traduce el destino hacia `192.168.1.20`.
9. El host recibe la respuesta y la entrega al proceso cliente.

Este escenario integra Ethernet, MAC, IP, gateway, routing, TCP, puertos y NAT.
