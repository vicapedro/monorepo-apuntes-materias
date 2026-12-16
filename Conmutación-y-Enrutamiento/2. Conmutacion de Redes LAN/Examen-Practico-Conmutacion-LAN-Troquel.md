# Examen práctico: conmutación LAN del corporativo Troquel

- **Asignatura:** Conmutación y Enrutamiento en Redes de Datos.
- **Unidad:** 2. Conmutación de redes LAN.
- **Modalidad:** individual, en Cisco Packet Tracer.
- **Duración:** 90 minutos.
- **Valor del examen:** 100 puntos; su ponderación en la unidad será indicada por la persona docente.

## Competencia específica

**Aplica las diferentes tecnologías y metodologías de conmutación para el diseño de una red conmutada.**

## Caso

Troquel es una tienda departamental ficticia que necesita segmentar la red de su corporativo. Las áreas de Ventas, Recursos Humanos y Sistemas requieren redes separadas, comunicación entre ellas y una topología que reduzca el riesgo de bucles.

Implemente una versión reducida de la red corporativa con una arquitectura de **núcleo, distribución y acceso**. La topología es académica: el único switch de núcleo y el de distribución representan puntos únicos de falla.

## Material

- Cisco Packet Tracer.
- Un switch multicapa compatible con interfaces VLAN, enrutamiento IP y EtherChannel, por ejemplo, Catalyst 3560.
- Tres switches de capa 2 compatibles con VLAN, STP, PortFast, BPDU Guard y EtherChannel, por ejemplo, Catalyst 2960.
- Un router compatible con DHCP, DHCP relay y rutas estáticas, por ejemplo, 2911.
- Tres PC, dos cámaras IP compatibles con DHCP y los cables necesarios.

Si el modelo utiliza nombres de interfaces distintos, documente la equivalencia sin cambiar las conexiones ni la función de los puertos. Si el simulador presenta una limitación de comandos, comuníquelo a la persona docente antes de sustituir el dispositivo.

## Topología requerida

```mermaid
flowchart TB
    subgraph N["Núcleo"]
        CORE["SW-CORE<br/>Multicapa: gateways y DHCP relay"]
        RTR["R1<br/>DHCP server y gateway del enlace WAN"]
    end
    subgraph D["Distribución"]
        DIST["SW-DIST<br/>Capa 2"]
    end
    subgraph A["Acceso"]
        A1["SW-ACC1<br/>Capa 2"]
        A2["SW-ACC2<br/>Capa 2"]
    end
    CORE ---|"Port-Channel <br/>2 enlaces físicos"| DIST
    CORE ---|"Puerto enrutado<br/>G0/1 - G0/0"| RTR
    DIST ---|"Port-Channel <br/>2 enlaces físicos<br/>Trunk "| A1
    DIST ---|"Port-Channel <br/>2 enlaces físicos<br/>Trunk "| A2
    A1 ---|"Port-Channel <br/>2 enlaces físicos<br/>Trunk redundante"| A2
    A1 --- P10["PC-VENTAS<br/>VLAN 10"]
    A2 --- P20["PC-RH<br/>VLAN 20"]
    A1 --- P30["PC-SISTEMAS<br/>VLAN 30"]
    A1 --- C1["CÁMARA-CCTV1<br/>VLAN 40"]
    A2 --- C2["CÁMARA-CCTV2<br/>VLAN 40"]
    style N fill:#dbeafe,stroke:#2563eb,stroke-width:2px
    style D fill:#ffedd5,stroke:#ea580c,stroke-width:2px
    style A fill:#dcfce7,stroke:#16a34a,stroke-width:2px
    style P10 fill:#bfdbfe,stroke:#1d4ed8,stroke-width:2px
    style P20 fill:#e9d5ff,stroke:#9333ea,stroke-width:2px
    style P30 fill:#ccfbf1,stroke:#0f766e,stroke-width:2px;
    classDef C40 fill:#fce7f3,stroke:#db2777,stroke-width:2px;
    linkStyle 0,2,3,4 stroke-width:6px;
    class C1,C2 C40;

```

### Conexiones y puertos


Las interfaces físicas de Port-Channel forman un único enlace lógico para STP. Los tres enlaces entre distribución y acceso forman una topología redundante de capa 2; STP deberá evitar el bucle.

## Direccionamiento asignado

Utilice la red `10.20.0.0/16` y las siguientes subredes. Todas usan máscara `255.255.255.0` (`/24`).

| VLAN | Nombre | Área | Subred | Gateway en SW-CORE | PC |
|---:|---|---|---|---|---|
| 10 | VENTAS | Ventas | `10.20.10.0/24` | `10.20.10.1` | DHCP |
| 20 | RH | Recursos Humanos | `10.20.20.0/24` | `10.20.20.1` | DHCP |
| 30 | SISTEMAS | Sistemas | `10.20.30.0/24` | `10.20.30.1` | DHCP |
| 40 | CCTV | Videovigilancia | `10.20.40.0/24` | `10.20.40.1` | DHCP |
| 99 | NATIVA | VLAN nativa de los trunks | `10.20.99.0/24` | No se requiere | No se requiere |

Configure los PC en modo **DHCP**. El servidor DHCP estará en R1 y el servicio será reenviado desde SW-CORE mediante DHCP relay para las cuatro VLAN de usuarios. No se requiere acceso a Internet.

Para el enlace enrutado entre SW-CORE y R1 utilice la subred `10.20.254.0/30`: SW-CORE usará `10.20.254.1/30` y R1 usará `10.20.254.2/30`. La VLAN 99 no necesita SVI ni dispositivos finales; su subred queda reservada para este ejercicio.

## Requisitos de configuración

### 1. VLAN y puertos de acceso

- Cree las VLAN 10, 20, 30, 40 y 99 en los cuatro switches.
- Asigne cada puerto de PC a su VLAN de acuerdo con la tabla de conexiones.
- Configure los puertos conectados a PC como puertos de acceso.

### 2. Troncales sin DTP

- Configure manualmente como troncales todos los enlaces entre switches, incluido Port-Channel 1.
- Utilice 802.1Q, VLAN 99 como VLAN nativa y permita únicamente las VLAN 10, 20, 30, 40 y 99.
- Desactive el envío de tramas DTP en ambos extremos de cada troncal.
- Compruebe que los parámetros de los enlaces coincidan en ambos extremos. Si el modelo requiere seleccionar explícitamente la encapsulación 802.1Q, hágalo antes de activar el trunk.

### 3. Agregación de enlaces

- Agrupe Fa0/21 y Fa0/22 entre SW-CORE y SW-DIST en **Port-Channel 1**.
- Utilice agregación estática, **sin LACP ni PAgP**, en ambos extremos.
- Configure Port-Channel 1 como troncal con los parámetros indicados. Las interfaces miembro deben tener parámetros compatibles.
- Verifique que el canal esté en uso y que ambos enlaces físicos se encuentren integrados.

### 4. Enrutamiento inter-VLAN

- Realice el enrutamiento exclusivamente en **SW-CORE**, mediante una SVI por VLAN de usuarios y las direcciones de gateway asignadas.
- Habilite el enrutamiento IPv4 en el switch multicapa.
- No utilice enrutamiento inter-VLAN legacy ni router-on-a-stick.

### 5. Puerto enrutado hacia R1 y DHCP para todas las VLAN

- Configure en SW-CORE el puerto G0/1 como **puerto enrutado** con `no switchport` y la dirección `10.20.254.1/30`.
- Conecte SW-CORE G0/1 a R1 G0/0. Configure R1 G0/0 con `10.20.254.2/30`.
- No configure este enlace como VLAN, acceso ni troncal. Compruebe que aparezca enrutado en la tabla de rutas de ambos dispositivos.
- Configure en R1 un pool DHCP independiente para cada VLAN:
  - VLAN 10: red `10.20.10.0/24`, gateway `10.20.10.1`, excluya al menos las primeras 10 direcciones.
  - VLAN 20: red `10.20.20.0/24`, gateway `10.20.20.1`, excluya al menos las primeras 10 direcciones.
  - VLAN 30: red `10.20.30.0/24`, gateway `10.20.30.1`, excluya al menos las primeras 10 direcciones.
  - VLAN 40: red `10.20.40.0/24`, gateway `10.20.40.1`, excluya al menos las primeras 10 direcciones.
- Configure en cada SVI de SW-CORE la dirección del servidor DHCP: `ip helper-address 10.20.254.2`. El switch debe reenviar las solicitudes DHCP que llegan desde las VLAN hacia R1.
- Configure en los PC y las dos cámaras el modo DHCP. El resultado esperado es una dirección dinámica del rango de cada pool; no se permite asignar manualmente el gateway ni la dirección IP en los dispositivos finales.
- Configure en R1 las rutas estáticas hacia las cuatro redes de usuarios, mediante el siguiente salto `10.20.254.1`:
  - `10.20.10.0 255.255.255.0 10.20.254.1`
  - `10.20.20.0 255.255.255.0 10.20.254.1`
  - `10.20.30.0 255.255.255.0 10.20.254.1`
  - `10.20.40.0 255.255.255.0 10.20.254.1`
- Verifique en R1 los leases obtenidos y en los PC y cámaras la dirección, máscara, gateway y DNS o `lease` disponible según el modelo admitido por Packet Tracer.

### 6. STP y puentes raíz

Utilice **PVST+** en los cuatro switches y establezca las siguientes prioridades. Los switches de acceso conservarán su prioridad predeterminada.

| VLAN | Puente raíz principal | Prioridad principal | Raíz secundaria | Prioridad secundaria |
|---:|---|---:|---|---:|
| 10 | SW-CORE | 4096 | SW-DIST | 8192 |
| 20 | SW-CORE | 4096 | SW-DIST | 8192 |
| 30 | SW-DIST | 4096 | SW-CORE | 8192 |
| 40 | SW-CORE | 4096 | SW-DIST | 8192 |
| 99 | SW-CORE | 4096 | SW-DIST | 8192 |

Verifique el puente raíz y los roles y estados de los puertos para cada VLAN. La prioridad mostrada en la salida puede incluir el identificador de VLAN. En el enlace redundante entre acceso puede quedar un puerto bloqueado; su ubicación exacta depende de los identificadores y costos de los switches. No modifique las prioridades para forzar un puerto específico.

### 7. PortFast y BPDU Guard

- Habilite PortFast y BPDU Guard en los **cinco puertos de acceso conectados a PC o cámaras**.
- No habilite PortFast en los enlaces entre switches ni en los miembros del EtherChannel.
- Verifique su configuración; no es necesario provocar un estado de error ni conectar un switch adicional.

## Tiempo sugerido

| Fase | Tiempo |
|---|---:|
| Cableado, VLAN y configuración de PC | 15 min |
| Troncales sin DTP y EtherChannel | 15 min |
| SVI y enrutamiento inter-VLAN | 10 min |
| Puerto enrutado, R1 y DHCP | 15 min |
| STP, PortFast y BPDU Guard | 15 min |
| Verificación y entrega | 20 min |
| **Total** | **90 min** |

## Pruebas y evidencias

1. Verifique en los cuatro switches las VLAN, los puertos de acceso y los trunks. Compruebe, en ambos extremos de cada troncal, que DTP no esté enviando tramas.
2. Verifique Port-Channel 1 y confirme que los dos miembros estén agrupados y activos en ambos extremos.
3. Compruebe que las SVI de las VLAN 10, 20, 30 y 40 estén activas y que sus redes aparezcan conectadas en SW-CORE.
4. Verifique el puerto enrutado SW-CORE–R1, las rutas hacia las VLAN y los pools DHCP de R1. Confirme que cada PC y las dos cámaras obtienen dinámicamente una dirección válida de su VLAN.
5. Identifique el puente raíz para las VLAN 10, 20, 30, 40 y 99; registre al menos un puerto no reenviante de la topología redundante y la VLAN a la que corresponde.
6. Verifique PortFast y BPDU Guard en los cinco puertos de acceso de PC y cámaras.
7. Desde cada PC, haga `ping` a su gateway y pruebe los tres pares inter-VLAN originales: Ventas–RH, Ventas–Sistemas y RH–Sistemas. Compruebe además la conectividad con ambas cámaras y el gateway de la VLAN 40. Si un primer paquete se pierde por la resolución ARP o la convergencia, espere y repita la prueba.
8. Guarde la configuración de los switches y el archivo de Packet Tracer.

Puede utilizar, entre otros, `show vlan brief`, `show interfaces trunk`, `show etherchannel summary`, `show ip interface brief`, `show ip route` y `show spanning-tree vlan <vlan>`. Para DTP, PortFast y BPDU Guard, seleccione las salidas de verificación admitidas por el modelo; la configuración y el estado deben ser comprobables.

### Entrega

Entregue por el medio indicado por la persona docente:

- El archivo `.pkt`, con los nombres de dispositivos y la configuración guardada.
- Un documento breve con capturas o transcripciones legibles de las verificaciones, la tabla de resultados de conectividad y DHCP, y la identificación de los puentes raíz.
- Si realizó diagramas u operaciones en papel, fotografías o escaneos legibles de ese trabajo.

## Evaluación: 100 puntos

| Criterio | Puntos | Evidencia esperada |
|---|---:|---|
| VLAN y puertos de acceso | 15 | VLAN creadas en los cuatro switches y cinco dispositivos finales asignados a las VLAN correspondientes |
| Troncales y DTP | 15 | Trunks, VLAN nativa y permitidas correctas; DTP desactivado en ambos extremos |
| EtherChannel estático | 15 | Port-Channel 1 operativo sin LACP/PAgP, con ambos miembros activos |
| Enrutamiento inter-VLAN | 15 | SVI, gateways y enrutamiento IPv4 funcionales en SW-CORE |
| Puerto enrutado y DHCP | 15 | Enlace SW-CORE–R1, pools DHCP, DHCP relay y leases dinámicos en las cuatro VLAN |
| STP | 15 | Raíces y prioridades solicitadas; identificación de roles y estado no reenviante |
| PortFast y BPDU Guard | 10 | Ambos controles en los cinco puertos de PC y cámaras y no PortFast en enlaces entre switches |
| Pruebas, evidencia y archivo | 10 | Pruebas solicitadas, evidencias legibles y archivo `.pkt` guardado |
| **Total** | **100** | |

Se otorgará crédito parcial de acuerdo con lo que se pueda verificar en el archivo y en las evidencias. Una prueba fallida debe reportarse como tal.

## Referencias

- Tecnológico Nacional de México. (s. f.). [Programa de Conmutación y Enrutamiento en Redes de Datos](../Conmutacio%CC%81n%20y%20Enrutamiento%20en%20Redes%20de%20Datos.txt).
- Cisco. (s. f.). *Understand EtherChannel Load Balancing and Redundancy on Catalyst Switches*. https://www.cisco.com/c/en/us/support/docs/lan-switching/etherchannel/12023-4.html
- Cisco. (s. f.). *Troubleshoot Spanning Tree Protocol Failures*. https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol/10556-16.html
