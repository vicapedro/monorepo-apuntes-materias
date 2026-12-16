# Práctica: Enrutamiento inter-VLAN con Legacy Routing

## Objetivo

Configurar VLANs en dos switches interconectados mediante un enlace troncal y habilitar la comunicación entre ellas con **legacy inter-VLAN routing**, es decir, una interfaz física del router por cada VLAN. Además, comprobar el efecto de desactivar DTP en el enlace troncal.

**Duración estimada:** 2 horas

## Competencias a desarrollar

- Crea VLANs y asigna puertos de acceso en switches Cisco.
- Configura un enlace troncal 802.1Q entre switches y desactiva DTP.
- Configura interfaces físicas de un router como gateway de cada VLAN.
- Verifica la conectividad de capa 2 y capa 3 con `ping` y comandos `show`.
- Documenta la configuración con evidencia fotográfica y de comprobación.

## Introducción

En el enrutamiento inter-VLAN heredado (*legacy*), cada VLAN se conecta a una interfaz física distinta del router, y la dirección IP de esa interfaz es el *default gateway* de los equipos de la VLAN. Es sencillo de configurar, pero consume un puerto de switch y una interfaz de router por VLAN, por lo que no escala bien. El enfoque *router-on-a-stick* resuelve esta limitación con subinterfaces sobre un solo enlace troncal.

**DTP (Dynamic Trunking Protocol)** es un protocolo propietario de Cisco que negocia automáticamente si un puerto opera como troncal. Por seguridad y previsibilidad, en los enlaces troncales de producción se configura el modo de forma estática y se desactiva la negociación.

### Organización del trabajo

Cada uno de los 6 equipos dispone de:

| Recurso | Cantidad |
|---|---|
| Router | 1 |
| Switch | 2 (SW1 y SW2) |
| PC | 2 (PC-A y PC-B) |

Debido a que solo hay 2 PC por equipo, durante la práctica deberán **cambiar de puerto y reconfigurar la dirección IP** de las PC según la VLAN que se esté probando. Cada equipo trabaja en su propio laboratorio aislado, por lo que todos pueden usar el mismo direccionamiento.

### Plan de direccionamiento

| VLAN | Nombre | Red | Gateway (router) | Puertos SW1 | Puertos SW2 |
|---|---|---|---|---|---|
| 5 | VLAN5 | 10.4.5.0/24 | 10.4.5.1 (g0/0) | f0/1 - f0/12 y g0/1 | f0/1 - f0/6 |
| 10 | VLAN10 | 10.4.10.0/24 | 10.4.10.1 (g0/1) | f0/13 - f0/24 | f0/7 - f0/12 y g0/1 |

Direcciones sugeridas para las PC: **PC-A** = `.10` y **PC-B** = `.11` dentro de la red de la VLAN que se esté probando (por ejemplo, 10.4.5.10 y 10.4.5.11). Máscara 255.255.255.0.

## Equipo de protección e higiene

- Conectar y desconectar cables solo con los equipos en condiciones seguras; no forzar conectores RJ-45.
- Mantener cables ordenados y fuera de las zonas de paso para evitar tropiezos.
- No colocar líquidos ni alimentos sobre los equipos.
- Evitar tocar conexiones eléctricas expuestas y reportar cualquier daño en cables o fuentes.
- Lavarse las manos al terminar la sesión de laboratorio.

## Material y equipo necesario

### Materiales e insumos

- Cables UTP de conexión directa (*straight-through*) para PC-switch y router-switch.
- Cable de consola y adaptador USB a serie, si se requiere.
- Etiquetas o cinta para identificar cables.

### Equipo de laboratorio

- 1 router Cisco con al menos 2 interfaces Gigabit Ethernet (g0/0 y g0/1).
- 2 switches Cisco con puertos f0/1 - f0/24 y g0/1 - g0/2.
- 2 PC con tarjeta de red y emulador de terminal.
- Cámara o teléfono móvil para la evidencia fotográfica.

### Herramientas

- Software de terminal (PuTTY, minicom o equivalente).
- Herramienta de captura de pantalla o texto copiado de la consola.

## Instrucciones

### Fase 0. Preparación

1. Identifique su equipo (número del 1 al 6) y rotule los switches como SW1 y SW2.
2. Borre configuraciones previas en los switches y el router:

```
Switch# erase startup-config
Switch# delete vlan.dat
Switch# reload
```

```
Router# erase startup-config
Router# reload
```

3. Asigne nombres a los dispositivos (`hostname SW1`, `hostname SW2`, `hostname R1`).
4. En **ambos switches**, cree las VLAN:

```
SW1(config)# vlan 5
SW1(config-vlan)# name VLAN5
SW1(config-vlan)# exit
SW1(config)# vlan 10
SW1(config-vlan)# name VLAN10
SW1(config-vlan)# exit
```

Repita en SW2.

### Fase 1. VLAN 5 en un solo switch

1. En SW1, configure los puertos f0/1 a f0/12 y g0/1 como puertos de acceso de la VLAN 5:

```
SW1(config)# interface range f0/1 - 12 , g0/1
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 5
SW1(config-if-range)# exit
```

2. Configure la dirección IP de las PC en la subred 10.4.5.0/24:
   - PC-A: 10.4.5.10 / 255.255.255.0
   - PC-B: 10.4.5.11 / 255.255.255.0
   - Default gateway (ambas): 10.4.5.1
3. Conecte PC-A al puerto **f0/1** y PC-B al puerto **f0/12** de SW1. Espere a que los LED de ambos puertos se pongan en **verde**.
4. Verifique la configuración de VLAN:

```
SW1# show vlan brief
SW1# show interfaces f0/1 switchport
```

5. Compruebe la comunicación entre PC-A y PC-B:

```
C:\> ping 10.4.5.11
```

**Evidencia:** fotografía de las PC conectadas con LED verdes, captura de `show vlan brief` y captura del `ping` exitoso.

### Fase 2. VLAN 5 entre dos switches (troncal)

1. En SW2, configure los puertos f0/1 a f0/6 para la VLAN 5:

```
SW2(config)# interface range f0/1 - 6
SW2(config-if-range)# switchport mode access
SW2(config-if-range)# switchport access vlan 5
SW2(config-if-range)# exit
```

2. Configure el puerto **g0/2 de ambos switches** como troncal y conecte un cable entre ellos:

```
SW1(config)# interface g0/2
SW1(config-if)# switchport mode trunk
```

```
SW2(config)# interface g0/2
SW2(config-if)# switchport mode trunk
```

> **NOTA:** en switches que soportan ISL y 802.1Q (por ejemplo, Catalyst 3560), primero se debe ejecutar `switchport trunk encapsulation dot1q`. Los Catalyst 2960 solo soportan 802.1Q y no requieren ese comando.

3. Verifique el troncal:

```
SW1# show interfaces trunk
```

4. Mueva **PC-B** al puerto **f0/1 de SW2** (PC-A permanece en SW1). Espere a que el LED se ponga en verde.
5. Compruebe que hay conectividad entre PC-A y PC-B (`ping 10.4.5.11`).
6. **Desactive DTP** en el troncal, en ambos switches:

```
SW1(config)# interface g0/2
SW1(config-if)# switchport nonegotiate
```

```
SW2(config)# interface g0/2
SW2(config-if)# switchport nonegotiate
```

7. Verifique que la negociación está desactivada y que sigue habiendo conectividad:

```
SW1# show interfaces g0/2 switchport
```

Observe el campo `Negotiation of Trunking: Off` y repita el `ping`.

**Evidencia:** fotografía del cable troncal entre SW1 y SW2 y de PC-B en SW2; captura de `show interfaces trunk`, de `show interfaces g0/2 switchport` y de ambos `ping` exitosos (antes y después de desactivar DTP).

### Fase 3. VLAN 10

1. En SW1, configure los puertos f0/13 a f0/24 para la VLAN 10:

```
SW1(config)# interface range f0/13 - 24
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# exit
```

2. En SW2, configure los puertos f0/7 a f0/12 para la VLAN 10:

```
SW2(config)# interface range f0/7 - 12
SW2(config-if-range)# switchport mode access
SW2(config-if-range)# switchport access vlan 10
SW2(config-if-range)# exit
```

3. Reconfigure las PC en la subred 10.4.10.0/24:
   - PC-A: 10.4.10.10 / 255.255.255.0
   - PC-B: 10.4.10.11 / 255.255.255.0
   - Default gateway (ambas): 10.4.10.1
4. Conecte PC-A al puerto **f0/13** y PC-B al puerto **f0/24** de SW1. Espere a que los LED se pongan en verde y compruebe la comunicación entre las PC.
5. Mueva **PC-B** al puerto **f0/7 de SW2** y compruebe que sigue habiendo conectividad a través del troncal.
6. Verifique las VLAN y el troncal:

```
SW1# show vlan brief
SW2# show vlan brief
SW1# show interfaces trunk
```

**Evidencia:** fotografía de las conexiones y capturas de `show vlan brief` en ambos switches y de los `ping` exitosos.

### Fase 4. Enrutamiento inter-VLAN (legacy)

1. En SW2, asigne el puerto g0/1 a la VLAN 10 (en SW1, g0/1 ya pertenece a la VLAN 5 desde la Fase 1):

```
SW2(config)# interface g0/1
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 10
```

2. En el router, configure las interfaces, una por VLAN:

```
R1(config)# interface g0/0
R1(config-if)# ip address 10.4.5.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface g0/1
R1(config-if)# ip address 10.4.10.1 255.255.255.0
R1(config-if)# no shutdown
```

3. Conecte **g0/0 del router a g0/1 de SW1** (VLAN 5) y **g0/1 del router a g0/1 de SW2** (VLAN 10). Espere a que los LED se pongan en verde.
4. Verifique las interfaces y la tabla de ruteo; deben aparecer las redes 10.4.5.0/24 y 10.4.10.0/24 como conectadas (`C`):

```
R1# show ip interface brief
R1# show ip route
```

5. Configure y conecte las PC:
   - **PC-A** en **f0/2 de SW1** (VLAN 5): 10.4.5.10 / 255.255.255.0, gateway 10.4.5.1.
   - **PC-B** en **f0/10 de SW2** (VLAN 10): 10.4.10.10 / 255.255.255.0, gateway 10.4.10.1.
6. Compruebe la comunicación entre el router y las PC:

```
C:\> ping 10.4.5.1       (desde PC-A)
C:\> ping 10.4.10.1      (desde PC-B)
```

7. Compruebe la comunicación entre las PC (a través del router) y trace la ruta:

```
C:\> ping 10.4.10.10     (desde PC-A)
C:\> tracert 10.4.10.10  (desde PC-A)
```

**Evidencia:** fotografía de la topología completa conectada, captura de `show ip route`, `show ip interface brief`, configuración IP de ambas PC y los `ping`/`tracert` exitosos.

### Fase 5. Comprobación de DTP y reconexión del troncal

1. Confirme que DTP está desactivado en el troncal de ambos switches:

```
SW1# show interfaces g0/2 switchport
SW2# show interfaces g0/2 switchport
```

2. **Desconecte** el cable que une los switches (g0/2 con g0/2), espere unos segundos y **vuelva a conectarlo**. Espere a que el LED se ponga en verde.
3. Compruebe que el troncal se restablece (`show interfaces trunk`) y que sigue habiendo conectividad entre las PC (`ping 10.4.10.10` desde PC-A).

**Evidencia:** captura de `show interfaces trunk` posterior a la reconexión y del `ping` exitoso entre PC-A y PC-B.

### Topología final

```mermaid
graph TD
    R1["Router R1"]
    SW1["Switch SW1"]
    SW2["Switch SW2"]
    PCA["PC-A<br/>10.4.5.10/24<br/>GW 10.4.5.1<br/>VLAN 5"]
    PCB["PC-B<br/>10.4.10.10/24<br/>GW 10.4.10.1<br/>VLAN 10"]

    R1 ---|"g0/0 (10.4.5.1) - g0/1 (VLAN 5)"| SW1
    R1 ---|"g0/1 (10.4.10.1) - g0/1 (VLAN 10)"| SW2
    SW1 ---|"Troncal 802.1Q: g0/2 - g0/2 (VLAN 5 y 10, sin DTP)"| SW2
    SW1 ---|"f0/2 (VLAN 5)"| PCA
    SW2 ---|"f0/10 (VLAN 10)"| PCB
```

### Preguntas de reflexión

1. ¿Por qué las PC de distintas VLAN no se comunican hasta conectar el router?
2. ¿Qué ocurriría con el enrutamiento legacy si se agregaran 10 VLAN más? ¿Qué alternativa lo resuelve?
3. ¿Qué ventaja ofrece desactivar DTP en un troncal?

## Evidencia a entregar

Entregar un reporte en PDF con el número de equipo, integrantes y fecha, que incluya:

- **Evidencia fotográfica:** al menos una foto por fase donde se aprecien los equipos, el cableado, los puertos usados y los LED en verde, además de una foto de la topología final completa. Las fotos deben mostrar claramente la etiqueta o número del equipo.
- **Evidencia de comprobación de comunicación:** capturas legibles de los `ping` y `tracert` exitosos, de la configuración IP de las PC y de los comandos `show` indicados (`show vlan brief`, `show interfaces trunk`, `show interfaces g0/2 switchport`, `show ip interface brief`, `show ip route`).
- Respuestas breves a las preguntas de reflexión.

## Rúbrica de evaluación

| Criterio | Peso | Excelente (3) | Bueno (2) | Aceptable (1) | Insuficiente (0) |
|---|---|---|---|---|---|
| Conexión física y evidencia fotográfica | 20% | Fotos claras de todas las fases, con equipos, puertos y LED visibles y número de equipo identificable. | Fotos de la mayoría de las fases, con detalles menores poco visibles. | Fotos incompletas o poco claras. | Sin fotos o no corresponden a la práctica. |
| Configuración de VLAN y troncal | 25% | VLAN, puertos de acceso y troncal configurados correctamente, con DTP desactivado y verificados con `show`. | Configuración correcta con omisiones menores en la verificación. | Configuración parcial o con errores corregidos con ayuda. | Configuración ausente o incorrecta. |
| Configuración del router y tabla de ruteo | 20% | Interfaces correctamente direccionadas, tabla de ruteo con ambas redes conectadas y gateways correctos en las PC. | Configuración correcta con errores menores corregidos de forma autónoma. | Configuración parcial; falta alguna interfaz o gateway. | Router sin configurar o inoperante. |
| Comprobación de comunicación | 25% | Evidencia legible de comunicación en VLAN, entre PC y router, entre VLAN y tras reconectar el troncal. | Evidencia de la mayoría de las pruebas. | Evidencia de pocas pruebas o capturas poco legibles. | Sin evidencia de comunicación. |
| Reflexión y presentación del reporte | 10% | Respuestas correctas y fundamentadas; reporte ordenado y completo. | Respuestas correctas con poca profundidad. | Respuestas incompletas o reporte desordenado. | Sin respuestas o reporte no entregado. |

**Calificación:** suma de (nivel obtenido / 3) × peso de cada criterio, sobre 100 puntos.

## Notas

- Si una PC no responde, revise primero: LED del puerto, VLAN asignada con `show vlan brief`, dirección IP, máscara y gateway.
- Si el router no responde al `ping`, confirme `no shutdown` y que el puerto del switch conectado esté en la VLAN correcta.
- Si el troncal no levanta tras desactivar DTP, verifique que **ambos** lados estén en `switchport mode trunk` y que, en equipos que lo requieran, se haya configurado la encapsulación 802.1Q.
- `switchport nonegotiate` solo es válido en puertos con modo estático (`access` o `trunk`).
- Al finalizar, guarde evidencia antes de borrar configuraciones y deje el laboratorio ordenado, con cables identificados y equipos reiniciados.

## Referencias

1. Cisco Networking Academy. *Switching, Routing, and Wireless Essentials (CCNA v7)*. Cisco Press.
2. Cisco. *Configuring VLANs* y *Configuring VLAN Trunks* (Catalyst 2960 Software Configuration Guide). https://www.cisco.com/c/en/us/support/switches/catalyst-2960-series-switches/products-installation-and-configuration-guides-list.html
