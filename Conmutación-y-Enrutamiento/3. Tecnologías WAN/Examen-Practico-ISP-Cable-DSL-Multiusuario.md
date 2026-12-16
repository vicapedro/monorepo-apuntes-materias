# Examen práctico: ISP con enlaces dedicados Frame Relay, cable y DSL

## Información general

- **Asignatura:** Conmutación y Enrutamiento en Redes de Datos.
- **Unidades:** 3. Tecnologías WAN y 4. Tecnologías inalámbricas.
- **Modalidad:** equipos de cuatro estudiantes; cada integrante implementa y demuestra un ISP.
- **Herramienta:** Cisco Packet Tracer, con conexión multiusuario.
- **Tiempo:** preparación individual previa y 120 minutos para integración y evaluación.
- **Evaluación:** rúbrica de tres niveles, con 120 puntos brutos, ajustables a la escala del curso.

## Competencias específicas

**Unidad 3:**

- Analiza y configura enlaces WAN para diseñar una red, utilizando diferentes tecnologías y topologías afines.
- Analiza los requerimientos de ancho de banda y tráfico, para elaborar un proyecto de red de datos.

**Unidad 4:**

- Integra las tecnologías inalámbricas en un proyecto de planeación, diseño e implementación de redes WLAN/WAN para satisfacer las necesidades de comunicación.
- Analiza y aplica los diferentes mecanismos para implementar la seguridad en redes inalámbricas que mejoren la fiabilidad del servicio en la transmisión de datos.

Este examen evalúa accesos cable y DSL, enlaces dedicados Frame Relay, una topología WAN en anillo y WLAN domésticas seguras. Frame Relay se utiliza deliberadamente como tecnología histórica de laboratorio. No pretende evaluar por completo todas las tecnologías mencionadas en el programa oficial.

## Caso y organización

Cuatro ISP ficticios colaboran para ofrecer conectividad y alojar sitios web de prueba. ISP1 presta enlaces dedicados Frame Relay privados a dos empresas; cada empresa tiene una oficina central y dos sucursales. Sus oficinas no tienen acceso a Internet ni a los sitios del anillo y permanecen aisladas entre sí. ISP2, ISP3 e ISP4 atienden un hogar cada uno. Cada integrante construirá su ISP en un archivo `.pkt` independiente. Cuando cada red funcione localmente, el equipo interconectará los cuatro archivos mediante Packet Tracer Multiusuario.

| Integrante | ISP | Acceso de clientes | Bloque asignado | Sitio web alojado |
|---|---|---|---|---|
| 1 | ISP1 | Enlaces dedicados Frame Relay: dos empresas | `90.89.88.0/24` | `facebook.com` |
| 2 | ISP2 | Cable | `8.8.8.0/24` | `google.com` |
| 3 | ISP3 | DSL | `200.34.149.0/24` | `tecnm.mx` |
| 4 | ISP4 | DSL | `142.25.88.0/24` | `wikipedia.com` |

Cada sitio es una **página ficticia de laboratorio**, con el nombre asignado y la identificación del ISP; no es necesario reproducir contenidos, logotipos o servicios de los sitios reales. Las direcciones se usan únicamente en el simulador y no representan control sobre los dominios o las redes públicas reales.

**No se requiere DNS.** Los nombres identifican las páginas hospedadas; para abrirlas se utilizarán sus direcciones IP mediante HTTP. No se evaluará la resolución de nombres.

## Recursos y condiciones previas

Cada integrante necesita:

- Una computadora con Packet Tracer y conectividad de la red de laboratorio necesaria para Multiusuario.
- Un router de proveedor con al menos tres interfaces Ethernet enrutables: dos para vecinos y una para el switch local. Utilice un modelo o módulos compatibles.
- Un switch con VLAN y un servidor web. ISP2–ISP4 requieren además troncal 802.1Q y un servidor DHCP.
- Cables e interfaces compatibles con los modelos seleccionados. Identifique los puertos utilizados en su archivo.

Además, ISP2–ISP4 necesitan un objeto **Cloud**, un **Cable Modem** o **DSL Modem** según corresponda, un punto de acceso inalámbrico y un cliente inalámbrico compatible. ISP1 necesita seis routers de cliente con interfaces seriales compatibles, un switch y un cliente por oficina, un servidor DHCP por empresa y dos nubes Frame Relay independientes con suficientes interfaces seriales para sus PVC. Para probar su web antes de integrar, necesita también una PC de prueba en su red de servidores.

Antes del examen, la persona docente comprobará en la versión instalada de Packet Tracer la conexión Ethernet–Cloud–Cable Modem o Ethernet–Cloud–DSL Modem, la configuración de los PVC y puertos seriales de Frame Relay, los comandos del protocolo asignado y la operación de Multiusuario. **No se autoriza sustituir cable, DSL o Frame Relay por Ethernet simulado.** Si un componente, interfaz o enlace no funciona, el equipo debe registrar la limitación y avisar a la persona docente; no debe afirmar que la tecnología quedó validada.

Trabaje en una red de laboratorio autorizada. Las conexiones Multiusuario se limitarán a las computadoras del equipo y a los parámetros indicados por la persona docente.

## Topología detallada de ISP2, ISP3 e ISP4

Estos tres ISP comparten esta estructura lógica. El medio y el módem cambian según la tabla de asignación; cada ISP utiliza su propio bloque de direcciones.

```mermaid
flowchart LR
    V1["Vecino anterior<br/>enlace Multiusuario"] --- R["Router del ISP<br/>VLAN, DHCP relay y enrutamiento"]
    R --- V2["Vecino siguiente<br/>enlace Multiusuario"]
    R ---|"Troncal 802.1Q<br/>VLAN 10 y 20"| SW["Switch del ISP"]
    SW ---|"Acceso VLAN 20"| WEB["Servidor web<br/>HTTP"]
    SW ---|"Acceso VLAN 20"| DHCP["Servidor DHCP"]
    SW ---|"Acceso VLAN 10"| CLOUD["Cloud<br/>configurada para el medio"]
    CLOUD ---|"Coaxial o telefónico"| MODEM["Cable Modem o DSL Modem"]
    MODEM ---|"Ethernet"| AP["Punto de acceso del hogar<br/>puente sin NAT ni DHCP"]
    AP -.-|"Wi-Fi seguro"| CLIENTE["Cliente inalámbrico<br/>DHCP"]
```

La VLAN 10 corresponde a clientes y la VLAN 20 a servidores. Configure Cloud y el módem para transportar la conectividad del segmento de clientes; no representan una tercera VLAN ni una red de enrutamiento adicional. El punto de acceso debe operar como puente, sin NAT ni servidor DHCP propio, para que el cliente obtenga su dirección del servidor del ISP. Si se usa un dispositivo doméstico con funciones de router, verifique que realmente pueda configurarse de esta forma en la versión disponible.

## Topología detallada de ISP1: enlaces dedicados Frame Relay

ISP1 presta dos servicios Frame Relay independientes. Dentro de cada empresa, la central es el **hub** de una red multipunto y tiene un PVC hacia cada una de sus dos sucursales. Las dos líneas hacia Cloud en cada central representan PVC lógicos sobre la misma interfaz serial, no dos conexiones físicas. No hay PVC directo entre sucursales.

Las nubes de las empresas están **físicamente separadas en el simulador** y no se conectan al router de ISP1 ni al anillo: el proveedor representa el servicio de transporte, no un gateway de Internet. Su servidor web conserva conexión al anillo, pero no a las empresas. Cada central aloja el DHCP de su empresa y atiende sus sucursales mediante relay.

```mermaid
flowchart LR
    N1["Vecino ISP2<br/>Multiusuario"] --- ISP["Router ISP1"]
    N4["Vecino ISP4<br/>Multiusuario"] --- ISP
    ISP --- SW["Switch ISP1<br/>VLAN 20: servidores"]
    SW --- WEB["Web facebook.com<br/>90.89.88.66"]
    SW --- TEST["PC de prueba del proveedor"]
    CA["Central A<br/>hub multipunto"] ---|"PVC A1 y A2"| FRA["Cloud A<br/>Frame Relay privada"]
    CB["Central B<br/>hub multipunto"] ---|"PVC B1 y B2"| FRB["Cloud B<br/>Frame Relay privada"]
    FRA ---|"PVC A1"| A1["Sucursal A1"]
    FRA ---|"PVC A2"| A2["Sucursal A2"]
    FRB ---|"PVC B1"| B1["Sucursal B1"]
    FRB ---|"PVC B2"| B2["Sucursal B2"]
    CA --- LA["LAN central A<br/>VLAN 10"]
    LA --- DHA["DHCP empresa A"]
    A1 --- L1["LAN sucursal A1<br/>VLAN 10"]
    A2 --- L2["LAN sucursal A2<br/>VLAN 10"]
    CB --- LB["LAN central B<br/>VLAN 10"]
    LB --- DHB["DHCP empresa B"]
    B1 --- L3["LAN sucursal B1<br/>VLAN 10"]
    B2 --- L4["LAN sucursal B2<br/>VLAN 10"]
```

Cada oficina tiene su propio dominio de capa 2 con VLAN 10 y un cliente de prueba. El identificador de VLAN se reutiliza localmente: **no se extiende la misma VLAN entre oficinas por Frame Relay**. Los routers enrutan únicamente entre las LAN de su empresa; la VLAN 20 del servidor web permanece en ISP1. No se requiere WLAN en las oficinas de ISP1.

## Interconexión entre ISP

Los enlaces forman un anillo: **1–2, 2–3, 3–4 y 4–1**. Cada línea representa una conexión Multiusuario entre los archivos de los dos integrantes; no es un enlace interno dentro de un único archivo.

```mermaid
flowchart LR
    I1["ISP1<br/>90.89.88.0/24"] ---|"10.10.10.0/30"| I2["ISP2<br/>8.8.8.0/24"]
    I2 ---|"10.10.10.4/30"| I3["ISP3<br/>200.34.149.0/24"]
    I3 ---|"10.10.10.8/30"| I4["ISP4<br/>142.25.88.0/24"]
    I4 ---|"10.10.10.12/30"| I1
```

| Enlace | Red /30 | Primer extremo | Segundo extremo | Broadcast |
|---|---|---|---|---|
| ISP1–ISP2 | `10.10.10.0/30` | ISP1: `10.10.10.1` | ISP2: `10.10.10.2` | `10.10.10.3` |
| ISP2–ISP3 | `10.10.10.4/30` | ISP2: `10.10.10.5` | ISP3: `10.10.10.6` | `10.10.10.7` |
| ISP3–ISP4 | `10.10.10.8/30` | ISP3: `10.10.10.9` | ISP4: `10.10.10.10` | `10.10.10.11` |
| ISP4–ISP1 | `10.10.10.12/30` | ISP4: `10.10.10.13` | ISP1: `10.10.10.14` | `10.10.10.15` |

Máscara de todos los enlaces: `255.255.255.252`. El equipo acuerda qué interfaz física de cada router corresponde a cada vecino y registra esa equivalencia en la entrega.

## Direccionamiento interno de ISP2–ISP4

Para ISP2–ISP4, divida cada `/24` con máscara `/26` (`255.255.255.192`). Utilice las dos primeras subredes; las demás quedan reservadas. Sustituya `P` por los tres primeros octetos del bloque de su ISP.

| Uso | Subred | Gateway en router | Asignación |
|---|---|---|---|
| VLAN 10: clientes | `P.0/26` | `P.1` | DHCP: `P.10` a `P.62` |
| VLAN 20: servidores | `P.64/26` | `P.65` | Web: `P.66`; DHCP: `P.67` |

| ISP | Red de clientes | Red de servidores | IP del servidor web | IP del servidor DHCP |
|---|---|---|---|---|
| ISP2 | `8.8.8.0/26` | `8.8.8.64/26` | `8.8.8.66` | `8.8.8.67` |
| ISP3 | `200.34.149.0/26` | `200.34.149.64/26` | `200.34.149.66` | `200.34.149.67` |
| ISP4 | `142.25.88.0/26` | `142.25.88.64/26` | `142.25.88.66` | `142.25.88.67` |

Los servidores utilizan IP fija, máscara `/26` y el gateway de la VLAN 20. El servidor DHCP configura un pool para la VLAN 10 con gateway `P.1`, inicio `P.10`, máscara `/26` y un máximo de 53 direcciones. El router reenvía las solicitudes de la VLAN 10 hacia `P.67` mediante DHCP relay. No se requiere configurar DNS.

## Direccionamiento privado y PVC de ISP1

El servidor web del proveedor conserva `90.89.88.66/26` y gateway `90.89.88.65`. La PC de prueba del proveedor usa `90.89.88.68/26` y el mismo gateway. Estas direcciones pertenecen al anillo simulado, no a las oficinas Frame Relay.

Las empresas utilizan los bloques privados solicitados, subdivididos sin solapamientos:

| Empresa y segmento | Subred | Gateway o direcciones asignadas |
|---|---|---|
| A: LAN central | `172.19.1.0/24` | Gateway `172.19.1.1`; servidor DHCP `172.19.1.2` |
| A: LAN sucursal A1 | `172.19.2.0/24` | Gateway `172.19.2.1` |
| A: LAN sucursal A2 | `172.19.3.0/24` | Gateway `172.19.3.1` |
| A: Frame Relay multipunto | `172.19.0.0/29` | Central `172.19.0.1`; A1 `172.19.0.2`; A2 `172.19.0.3` |
| B: LAN central | `192.168.1.0/24` | Gateway `192.168.1.1`; servidor DHCP `192.168.1.2` |
| B: LAN sucursal B1 | `192.168.2.0/24` | Gateway `192.168.2.1` |
| B: LAN sucursal B2 | `192.168.3.0/24` | Gateway `192.168.3.1` |
| B: Frame Relay multipunto | `192.168.0.0/29` | Central `192.168.0.1`; B1 `192.168.0.2`; B2 `192.168.0.3` |

Las máscaras son `255.255.255.0` para `/24` y `255.255.255.248` para `/29`. Cada empresa configura en su servidor DHCP **tres pools**, uno por LAN: inicio `.10`, máscara `/24`, gateway `.1` de la LAN y máximo 245 direcciones, hasta `.254`. El servidor tiene IP fija `.2` y gateway `.1` de su central. Las sucursales configuran DHCP relay hacia el servidor de su propia central; la LAN central recibe DHCP directamente, sin relay.

| PVC | Extremo central: DLCI local | Extremo sucursal: DLCI local |
|---|---|---|
| A1 | Central A: 101 | Sucursal A1: 201 |
| A2 | Central A: 102 | Sucursal A2: 301 |
| B1 | Central B: 111 | Sucursal B1: 211 |
| B2 | Central B: 112 | Sucursal B2: 311 |

En cada Cloud, vincule los DLCI de la tabla al puerto físico y extremo correspondiente en **ambos sentidos**. Cada central tiene una interfaz serial multipunto con dos PVC; cada sucursal tiene una interfaz serial multipunto con un PVC hacia su central. Los DLCI tienen significado local. Configure los mapeos IP–DLCI y el reenvío de difusión necesarios para el protocolo; para llegar a la otra sucursal, el tráfico debe pasar por la central, sin inventar un PVC directo.

En cada central, relacione la IP de cada sucursal con el DLCI local de su PVC. En cada sucursal, relacione la IP de la central y la de la otra sucursal con el único DLCI local hacia la central; habilite difusión para la central sin duplicarla innecesariamente. Así la central puede reenviar el tráfico a la otra sucursal por el segundo PVC.

## Requisitos

### A. Implementación individual y funcionamiento autónomo

1. Identifique su ISP y prepare su archivo `.pkt` con nombres claros para los dispositivos, las sedes y los clientes que correspondan.
2. Cree la VLAN 20 para servidores y la VLAN 10 en cada red de clientes. En ISP2–ISP4, configure la troncal router–switch y el enrutamiento inter-VLAN. En ISP1, conecte cada LAN de oficina a su router local y mantenga la VLAN 20 en el switch de servidores del proveedor.
3. Configure el DHCP y los relay necesarios: ISP2–ISP4 usan el servidor de su proveedor; ISP1 usa un servidor local en cada empresa y relay en sus sucursales. Cada cliente debe obtener una dirección, máscara y gateway de su propia red.
4. Configure su servidor web con HTTP activo y una página que identifique el dominio ficticio y el número de ISP.
5. **ISP2–ISP4:** configure el acceso Cable o DSL asignado y una WLAN doméstica con SSID identificable y WPA2-PSK, si el modelo lo admite. La clave es solo para laboratorio; no utilice credenciales reales.
6. **ISP1:** configure los cuatro PVC y las interfaces multipunto de las dos empresas. Verifique la conexión central–sucursales y entre sucursales de cada empresa a través de su central. Mantenga las dos empresas aisladas entre sí y del router del proveedor.
7. **Antes de integrar**, demuestre que cada cliente obtiene dirección dinámica y alcanza su gateway. En ISP2–ISP4, abra además por IP la página web propia desde el hogar. En ISP1, verifique la comunicación entre oficinas de cada empresa y abra su web desde la PC de prueba de la red de servidores del proveedor. Esta fase no depende de otros ISP.

### B. Integración multiusuario y enrutamiento

1. La persona docente asignará **un solo protocolo común al equipo**: RIPv2, EIGRP o OSPF. Anoten el protocolo asignado en la entrega.
2. Configure desde la fase autónoma el protocolo asignado en los routers necesarios de su ISP, incluidos los seis routers de oficinas de ISP1. Anuncie en el anillo las redes de los ISP y los enlaces /30 entre ellos. En cada red Frame Relay, anuncie solo las LAN y la red de tránsito de esa empresa: **no anuncie las redes privadas al anillo ni entre empresas**. Configure los parámetros comunes que correspondan: RIPv2 sin resumen automático, el mismo sistema autónomo EIGRP sin resumen automático, o la misma área OSPF dentro de cada red de enrutamiento aislada. No sustituya el protocolo asignado por rutas estáticas como mecanismo principal.
3. Coordinen dirección IP de la computadora anfitriona, puertos de escucha, permisos y extremos de cada una de las cuatro conexiones Multiusuario. Usen puertos distintos cuando una misma instancia necesite varios escuchas; registren la asignación. Conecten cada interfaz de router a su extremo remoto siguiendo la tabla /30 y confirmen que los dos extremos correspondan al mismo enlace.
4. Activen los enlaces, esperen la convergencia y comprueben que los routers de proveedor conocen las redes del anillo y que cada oficina recibe las rutas necesarias de su propia empresa. Las interfaces conectadas a redes locales no deben formar vecindades con clientes o servidores; use interfaces pasivas donde lo permita el protocolo.
5. Desde cada uno de los tres hogares de ISP2–ISP4, acceda por HTTP a los cuatro servidores web. Registre las **12 combinaciones** de origen–servidor, incluidas las tres locales. Las seis oficinas Frame Relay no deben acceder a ninguno de esos servidores ni a la otra empresa.

En Frame Relay, las dos sucursales de cada empresa se comunican a través de la central. Para EIGRP y RIPv2, revise el horizonte dividido en la interfaz multipunto del hub y permita la propagación entre sus PVC; para OSPF use un tipo de red multipunto compatible con la topología hub-and-spoke, por ejemplo, point-to-multipoint, en los tres extremos. Verifique los mapeos y las rutas resultantes para evitar suponer que existe un PVC entre sucursales.

No se requiere conexión a Internet real, NAT, DNS ni una red adicional para cada hogar. No configure rutas por defecto ni enlaces hacia el anillo en los routers de las empresas privadas.

## Tiempo de la sesión de integración

| Fase | Tiempo |
|---|---:|
| Comprobación individual de cada ISP autónomo | 20 min |
| Coordinación y conexión de los cuatro enlaces Multiusuario | 30 min |
| Enrutamiento dinámico y convergencia | 25 min |
| Pruebas de conectividad y HTTP | 25 min |
| Demostración, evidencias y entrega | 20 min |
| **Total** | **120 min** |

## Pruebas y evidencias

1. **Cada ISP por separado:** muestre VLAN, puertos y, cuando corresponda, troncal. En ISP2–ISP4 documente el recorrido por Cloud, tipo de módem, asociación y seguridad inalámbrica. En ISP1 muestre interfaces y mapeos Frame Relay, estado de los cuatro PVC y conectividad central–sucursal y sucursal–sucursal de cada empresa.
2. **Autonomía:** antes de conectar Multiusuario, verifique concesión DHCP, IP, máscara y gateway en cada cliente y haga `ping` a su gateway. Desde cada hogar de ISP2–ISP4 abra por IP la página de su ISP; en ISP1, pruebe la web desde la PC del proveedor y la conectividad entre las tres oficinas de cada empresa. Capture las evidencias.
3. **Enlaces y rutas:** documente los cuatro pares /30 entre ISP, los enlaces y PVC de ISP1 y las tablas de enrutamiento de los cuatro routers de proveedor y de los seis routers de oficina de ISP1. Según el protocolo, muestre vecinos o rutas aprendidas con comandos compatibles con la versión utilizada.
4. **Servicios locales y remotos:** complete la matriz siguiente con **funciona**, **falla** o **no probado**. Muestre evidencia HTTP suficiente para identificar origen y destino; reporte también las fallas.

| Cliente de origen | ISP1 `90.89.88.66` | ISP2 `8.8.8.66` | ISP3 `200.34.149.66` | ISP4 `142.25.88.66` |
|---|---|---|---|---|
| Hogar ISP2 | | | | |
| Hogar ISP3 | | | | |
| Hogar ISP4 | | | | |

5. **Aislamiento de ISP1:** desde al menos un cliente de cada empresa, intente acceder por HTTP a `90.89.88.66` y hacer `ping` al gateway de una oficina de la otra empresa. Las cuatro pruebas deben fallar. Documente también la ausencia de conexión física y de rutas por defecto hacia el anillo; un intento fallido por sí solo no demuestra aislamiento.
6. Cada estudiante explique su configuración y el equipo describa cómo coordinó los enlaces. Si una prueba falla inesperadamente, registre el síntoma y lo intentado, sin presentar una falla como éxito.

Pueden utilizarse `show vlan brief`, `show interfaces trunk`, `show ip interface brief`, `show ip route`, `show frame-relay pvc`, `show frame-relay map` y los comandos de verificación del protocolo asignado, según su disponibilidad. Espere la convergencia y repita una prueba si falla inicialmente por resolución ARP o mapeo.

## Entrega

- **Individual:** archivo `.pkt` del ISP con la configuración guardada y evidencia de funcionamiento autónomo.
- **Por equipo:** identificación de integrantes e ISP, protocolo asignado, correspondencia de interfaces y enlaces Multiusuario, tablas de rutas, matriz de resultados, evidencias HTTP y pruebas de aislamiento de las empresas.
- **Incidencias:** describa cualquier limitación del simulador o componente no disponible, su efecto y la comunicación realizada a la persona docente.

## Rúbrica de tres niveles

Cada criterio vale **10, 5 o 0 puntos**: logrado, parcial o insuficiente, respectivamente. El máximo es **120 puntos**; si se utiliza una escala de 100, calcule `puntos obtenidos / 120 × 100` o configure el ajuste correspondiente en Moodle. Los criterios marcados «equipo» se aplican al resultado compartido; en los marcados «individual», cada integrante demuestra su propio ISP. La persona docente registra la puntuación individual con la evidencia de ambos tipos.

| Criterio | Alcance | Logrado (10) | Parcial (5) | Insuficiente (0) |
|---|---|---|---|---|
| 1. Organización de cuatro integrantes | Equipo | Cuatro integrantes identificados y responsabilidades coordinadas. | Equipo identificado, con responsabilidades poco claras. | No se identifica la organización ni la participación. |
| 2. Conexión Multiusuario | Equipo | Cuatro enlaces remotos operativos entre los archivos correspondientes. | Hay enlaces Multiusuario funcionales, pero el anillo está incompleto. | No se comprueba ninguna conexión Multiusuario operativa. |
| 3. Un ISP por estudiante | Individual | Implementa y explica los componentes y funciones de su ISP. | Implementa parte del ISP o explica solo algunas funciones. | No demuestra su ISP ni sus funciones. |
| 4. Tecnologías de acceso asignadas | Equipo | Se verifican los cuatro PVC Frame Relay de ISP1, el acceso cable de ISP2 y los accesos DSL de ISP3 e ISP4. | Se verifican solo algunos PVC o accesos asignados. | No se demuestra ningún acceso asignado. |
| 5. Redes de acceso de clientes | Individual | ISP1 verifica comunicación entre oficinas de cada empresa y aislamiento de ambas respecto al anillo y entre sí; ISP2–ISP4 verifican Wi-Fi con SSID y WPA2-PSK. | ISP1 verifica solo parte de la comunicación o aislamiento; ISP2–ISP4 muestran asociación, pero no toda la seguridad. | ISP1 no verifica sus redes privadas; ISP2–ISP4 no demuestran asociación Wi-Fi. |
| 6. Servidor web asignado | Individual | HTTP responde por IP desde los tres hogares y la página identifica el sitio e ISP asignados. | Responde al menos localmente, pero faltan pruebas remotas o la identificación es incompleta. | No se demuestra el servidor web propio. |
| 7. Protocolo de enrutamiento asignado | Individual | El protocolo permite las rutas de cada red aislada y del anillo; ISP2–ISP4 acceden a los cuatro servidores y las empresas privadas no anuncian rutas al anillo. | El protocolo está configurado, pero faltan rutas o pruebas requeridas. | No utiliza o no demuestra el protocolo asignado. |
| 8. Funcionamiento autónomo | Individual | Antes de integrar, demuestra DHCP y gateway para cada cliente; ISP1 prueba comunicación interna y su web desde la PC del proveedor, e ISP2–ISP4 prueban su web desde el hogar. | Demuestra solo parte de las pruebas locales solicitadas. | No aporta pruebas locales previas a la integración. |
| 9. DHCP para clientes | Individual | ISP1 demuestra los dos servidores locales y sus seis pools; ISP2–ISP4 demuestran su servidor y pool. Las concesiones y relay necesarios son correctos. | El servicio está configurado, pero faltan concesiones o parámetros correctos. | No demuestra DHCP ni configuración funcional. |
| 10. VLAN de clientes y servidores | Individual | VLAN 10 en redes de clientes y VLAN 20 en servidores; puertos y enrutamiento funcionan, incluida la troncal de ISP2–ISP4. | Existe segmentación, pero hay alguna configuración o prueba incompleta. | No demuestra la separación de ambas VLAN. |
| 11. Anillo 1–2–3–4–1 | Equipo | Se verifican los cuatro enlaces y sus extremos según la topología. | Se verifican algunos enlaces, pero no el anillo completo. | Los enlaces no corresponden a la topología requerida o no se verifican. |
| 12. Direccionamiento interno y /30 | Individual | Usa correctamente los bloques, subredes, gateways y extremos propios de los enlaces /30; ISP1 incluye las redes privadas de ambas empresas. | Hay errores u omisiones que afectan parte del direccionamiento. | No utiliza los bloques asignados ni demuestra direccionamiento coherente. |
| **Total** | | **120 puntos máximos** | | |

La matriz de 12 pruebas HTTP y las pruebas de aislamiento sustentan los criterios de conexión, enrutamiento y servicios; no se califican como un criterio adicional. Una limitación informada se registra como tal y la persona docente determina su tratamiento conforme a las condiciones de aplicación.

## Referencia

- Tecnológico Nacional de México. (s. f.). [Programa de Conmutación y Enrutamiento en Redes de Datos](../Conmutacio%CC%81n%20y%20Enrutamiento%20en%20Redes%20de%20Datos.txt), unidades 3 y 4.
