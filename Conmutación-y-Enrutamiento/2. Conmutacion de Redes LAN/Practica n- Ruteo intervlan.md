# Práctica: Enrutamiento inter-VLAN para Corrales y Empaque

## Objetivo

Implementar en equipo la red de Vaquita Feliz utilizando **router-on-a-stick**
para el enrutamiento entre las VLAN de Corrales, interfaces VLAN en un switch
de capa 3 para las VLAN de Empaque y un puerto enrutado para conectar ambos
dispositivos. Comprobar la comunicación dentro de cada zona y entre ellas.

**Duración estimada:** 4 horas, en cuatro sesiones de 60 minutos.

## Competencias a desarrollar

**Competencia específica de la unidad:** Aplica las diferentes tecnologías y
metodologías de conmutación para el diseño de una red conmutada.

- Configura VLAN, puertos de acceso y un enlace troncal 802.1Q.
- Implementa router-on-a-stick con una subinterfaz y gateway por VLAN.
- Configura interfaces VLAN (SVI), enrutamiento IP y un puerto enrutado en un
  switch de capa 3.
- Establece y verifica rutas estáticas de ida y vuelta entre las dos zonas.
- Colabora en el diagnóstico y documenta evidencias de conectividad.

## Introducción

Vaquita Feliz requiere segmentar los dispositivos de **Corrales** y
**Empaque**. En Corrales, un switch de capa 2 transporta las VLAN 10, 20 y 30
por un trunk hacia el router. En Empaque, un switch de capa 3 enruta las
VLAN 40, 50 y 60 mediante sus SVI. El router y el switch L3 se conectan por
una red de tránsito IPv4, usando un **puerto enrutado** del switch.

Los dispositivos de cámaras, sensores, terminales y PLC del diagrama son
representaciones del escenario. En el laboratorio se pueden sustituir por
PC de prueba; no es necesario conectar dispositivos productivos ni
industriales reales.

### Topología del escenario

```mermaid

flowchart LR
    subgraph "Vaquita Feliz"
    direction LR
        Router["Router"]
        subgraph "Corrales"
            SW_CORRALES[Switch L2 Corrales]
            subgraph CCTV["VLAN 10 CCTV"]
                CAMARAS["Cámaras IP"]
                DVR["Grabadora de Video"]
                Vigilancia["PC de Monitoreo"]
            end
            subgraph GANADO["VLAN 20 Ganado"]
                Sensores["Lectores RFID"]
                Antenas["Antenas RFID"]
            end
            subgraph IOT["VLAN 30 IoT"]
                Alimentador["Controladores de Alimento"]
                Nivel["Sensores de nivel de alimento"]
            end
        end

        subgraph "Empaque"
            SW_EMPAQUE[Switch L3 Empaque]
            subgraph PROD["VLAN 40 Produccion"]
                PC_Prod["PCs del piso de produccion"]
                Terminales["Terminales de captura"]
            end
            subgraph OT["VLAN 50 OT"]
                Termo["Sensores de Temperatura"]
                PLC["PLCs de Cámaras de congelacion"]
            end
            subgraph Calidad["VLAN 60 Calidad"]
                Lab_Calidad["Laboratorio de Calidad"]
                Traza["Equipos de Trazabilidad"]
            end
        end
    end

SW_CORRALES --- CAMARAS
SW_CORRALES --- DVR
SW_CORRALES --- Vigilancia
SW_CORRALES --- Sensores
SW_CORRALES --- Antenas
SW_CORRALES --- Alimentador
SW_CORRALES --- Nivel

SW_EMPAQUE --- PC_Prod
SW_EMPAQUE --- Terminales
SW_EMPAQUE --- Termo
SW_EMPAQUE --- PLC
SW_EMPAQUE --- Lab_Calidad
SW_EMPAQUE --- Traza

Router ---|"Trunk 802.1Q: subinterfaces"| SW_CORRALES
Router ---|"Enlace de capa 3: puerto enrutado"| SW_EMPAQUE

classDef VLAN10 fill:#ff9999
classDef VLAN20 fill:#99ccff
classDef VLAN30 fill:#ccffcc
classDef VLAN40 fill:#fff705
classDef VLAN50 fill:#05B8FF
classDef VLAN60 fill:#FF0537

class CCTV VLAN10
class GANADO VLAN20
class IOT VLAN30
class PROD VLAN40
class OT VLAN50
class Calidad VLAN60
```

## Equipo de protección e higiene

- Utilicen únicamente equipos y puertos autorizados para el laboratorio.
- No conecten el escenario a la red institucional o a una red productiva.
- Mantengan los cables ordenados, fuera de las zonas de paso y lejos de líquidos.
- No fuerzen conectores; reporten cables o equipos dañados al docente.
- No borren configuraciones ni guarden cambios como permanentes sin autorización.

## Material y equipo necesario

### Materiales e insumos

- Cables Ethernet compatibles y etiquetas para identificar enlaces.
- Cuaderno o plantilla digital para registrar el número de rack y las pruebas.

### Equipo de laboratorio

Por equipo:

- Un router Cisco con dos interfaces Ethernet: una para el trunk y otra para el
  enlace de tránsito.
- Un switch de capa 2 para Corrales.
- Un switch de capa 3 para Empaque que admita SVI, `ip routing` y
  `no switchport`.
- Dos PC con interfaces Ethernet. Si hay más PC, pueden dejarlas conectadas a
  distintas VLAN; con dos PC se trasladarán y reconfigurarán para las pruebas.

### Herramientas

- Acceso a consola y cliente de terminal.
- `ping`, `tracert` en Windows o `traceroute` en Linux.
- Cámara y herramienta de captura de pantalla.

## Instrucciones

### 1. Organización y plan de direccionamiento

1. Formen equipos y anoten el número de rack asignado como **R**. El docente
   debe asignar valores únicos entre 0 y 255. En cada expresión `10.R.x.y`,
   sustituyan **R por ese número**, sin escribir literalmente la letra.
2. Utilicen el bloque privado `10.R.0.0/16`. Cada VLAN utilizará una subred
   `/24`; el enlace entre el router y el switch L3 usará una subred `/30`
   distinta.
3. Cada estudiante debe participar en configuración, verificación o
   documentación. Registren los roles y roten al menos una vez.

| Zona | VLAN | Uso | Subred | Gateway | Puerto de PC sugerido |
|---|---:|---|---|---|---|
| Corrales | 10 | CCTV | `10.R.10.0/24` | `10.R.10.1` | SW-CORR `Fa0/1` |
| Corrales | 20 | Ganado | `10.R.20.0/24` | `10.R.20.1` | SW-CORR `Fa0/7` |
| Corrales | 30 | IoT | `10.R.30.0/24` | `10.R.30.1` | SW-CORR `Fa0/13` |
| Empaque | 40 | Producción | `10.R.40.0/24` | `10.R.40.1` | SW-EMP `Fa0/1` |
| Empaque | 50 | OT | `10.R.50.0/24` | `10.R.50.1` | SW-EMP `Fa0/7` |
| Empaque | 60 | Calidad | `10.R.60.0/24` | `10.R.60.1` | SW-EMP `Fa0/13` |

| Enlace de tránsito | Dirección | Máscara |
|---|---|---|
| Red | `10.R.254.0/30` | `255.255.255.252` |
| Router `G0/1` | `10.R.254.1/30` | `255.255.255.252` |
| SW-EMP, puerto enrutado `G0/2` | `10.R.254.2/30` | `255.255.255.252` |

Por ejemplo, para el rack **4**, la VLAN 10 es `10.4.10.0/24`, su gateway
es `10.4.10.1` y el enlace de tránsito es `10.4.254.0/30`. Las PC usarán la
dirección `.10` de la VLAN que ocupen, máscara `255.255.255.0` y el gateway
de la tabla. Si dos PC comparten una VLAN, usen `.10` y `.11` para evitar
direcciones duplicadas.

### 2. Cableado y comprobación inicial

Con los equipos apagados o siguiendo el procedimiento del laboratorio,
conecten:

| Origen | Destino | Función |
|---|---|---|
| Router `G0/0` | SW-CORR `G0/1` | Trunk 802.1Q para VLAN 10, 20 y 30 |
| Router `G0/1` | SW-EMP `G0/2` | Enlace de capa 3, red de tránsito `/30` |
| PC de Corrales | Puerto de acceso de SW-CORR | Prueba de la VLAN elegida |
| PC de Empaque | Puerto de acceso de SW-EMP | Prueba de la VLAN elegida |

Los nombres de las interfaces son ejemplos: confirmen los nombres reales con
`show ip interface brief` en el router y `show interfaces status` en los
switches. Si el equipo utiliza, por ejemplo, `GigabitEthernet0/0/0`, adapten
**todos** los comandos y registren la equivalencia. Verifiquen que el switch
L3 soporte los comandos requeridos; si no los admite, soliciten otro equipo o
una alternativa autorizada al docente.

### 3. Configurar el switch L2 de Corrales

En SW-CORR, creen las VLAN y asignen los puertos de acceso:

```cisco
enable
configure terminal
hostname SW-CORR
vlan 10
 name CCTV
vlan 20
 name GANADO
vlan 30
 name IOT
exit
interface range FastEthernet0/1-6
 switchport mode access
 switchport access vlan 10
 no shutdown
exit
interface range FastEthernet0/7-12
 switchport mode access
 switchport access vlan 20
 no shutdown
exit
interface range FastEthernet0/13-18
 switchport mode access
 switchport access vlan 30
 no shutdown
exit
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shutdown
end
```

Si el modelo requiere elegir encapsulación antes de configurar el trunk,
utilicen `switchport trunk encapsulation dot1q` en esa interfaz. Algunos
modelos solo admiten 802.1Q y no ofrecen ese comando.

Verifiquen `show vlan brief` y `show interfaces trunk`; el puerto hacia el
router debe estar en modo trunk y permitir las tres VLAN.

### 4. Configurar router-on-a-stick y tránsito

En el router, sustituyan **R** por el número de rack y configuren las
subinterfaces del enlace a Corrales. La interfaz física `G0/0` no lleva una
dirección IP propia:

```cisco
enable
configure terminal
hostname R-VAQUITA
interface GigabitEthernet0/0
 no ip address
 no shutdown
exit
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 10.R.10.1 255.255.255.0
exit
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 10.R.20.1 255.255.255.0
exit
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 10.R.30.1 255.255.255.0
exit
interface GigabitEthernet0/1
 ip address 10.R.254.1 255.255.255.252
 no shutdown
exit
```

Agreguen rutas estáticas hacia Empaque por la dirección del switch L3:

```cisco
ip route 10.R.40.0 255.255.255.0 10.R.254.2
ip route 10.R.50.0 255.255.255.0 10.R.254.2
ip route 10.R.60.0 255.255.255.0 10.R.254.2
end
```

Comprueben `show ip interface brief`, `show ip route` y
`show running-config`. Las redes de Corrales deben aparecer como conectadas
cuando el trunk esté activo; las redes de Empaque deben aparecer como rutas
estáticas cuando el siguiente salto sea alcanzable.

### 5. Configurar el switch L3 de Empaque

En SW-EMP, habiliten el enrutamiento, creen VLAN y asignen puertos:

```cisco
enable
configure terminal
hostname SW-EMP
ip routing
vlan 40
 name PRODUCCION
vlan 50
 name OT
vlan 60
 name CALIDAD
exit
interface range FastEthernet0/1-6
 switchport mode access
 switchport access vlan 40
 no shutdown
exit
interface range FastEthernet0/7-12
 switchport mode access
 switchport access vlan 50
 no shutdown
exit
interface range FastEthernet0/13-18
 switchport mode access
 switchport access vlan 60
 no shutdown
exit
```

Configuren una SVI por VLAN y el **puerto enrutado**, sustituyendo R:

```cisco
interface Vlan40
 ip address 10.R.40.1 255.255.255.0
 no shutdown
exit
interface Vlan50
 ip address 10.R.50.1 255.255.255.0
 no shutdown
exit
interface Vlan60
 ip address 10.R.60.1 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/2
 no switchport
 ip address 10.R.254.2 255.255.255.252
 no shutdown
exit
ip route 10.R.10.0 255.255.255.0 10.R.254.1
ip route 10.R.20.0 255.255.255.0 10.R.254.1
ip route 10.R.30.0 255.255.255.0 10.R.254.1
end
```

**Importante:** una SVI puede permanecer `down` aunque tenga `no shutdown` si
su VLAN no tiene al menos un puerto activo en estado de forwarding. Con solo
dos PC, conecten una PC a la VLAN de Empaque que estén probando; al moverla,
verifiquen de nuevo el estado de la SVI. Esto no afecta la verificación entre
dos VLAN de Empaque siempre que haya una PC activa en cada una.

Verifiquen `show vlan brief`, `show ip interface brief`, `show ip route` y
`show interfaces GigabitEthernet0/2 switchport`. El último comando debe
indicar que el puerto no opera como switchport; la red de tránsito debe estar
conectada y las tres rutas hacia Corrales deben aparecer como estáticas.
Hagan ping entre `10.R.254.1` y `10.R.254.2` desde los dispositivos.

### 6. Pruebas de enrutamiento y evidencias

Para cada par de VLAN de la tabla, conecten una PC al puerto de la primera
VLAN y la otra al de la segunda. Configuren la IPv4 `.10`, máscara `/24` y
gateway correspondiente en **cada PC**. Esperen que el enlace esté activo y
prueben primero los gateways locales. Luego hagan `ping` entre PC en ambos
sentidos. Sustituyan R por el número de rack.

| Grupo de pruebas | Pares de VLAN que deben comprobar |
|---|---|
| Entre VLAN de Corrales | 10–20, 10–30 y 20–30 |
| Entre VLAN de Empaque | 40–50, 40–60 y 50–60 |
| Entre Corrales y Empaque | 10–40, 10–50, 10–60; 20–40, 20–50, 20–60; 30–40, 30–50 y 30–60 |

En cada cambio de puerto, **actualicen la dirección IP y gateway** de la PC
que cambió de VLAN. Anoten el par, las IP de origen y destino, el resultado y
la solución si hubo fallas. Los pings iniciales pueden perderse mientras se
resuelve ARP; repitan la prueba y registren el resultado posterior. Si una PC
bloquea ICMP, ajusten únicamente la regla autorizada por el docente.

Realicen al menos un `tracert` o `traceroute` desde una PC de Corrales hacia
una de Empaque y otro en sentido inverso. En el reporte indiquen qué gateway,
router y switch L3 intervienen; la presentación de saltos puede variar según
la herramienta y el dispositivo.

Para una falla controlada, con autorización docente, retiren temporalmente
**una** ruta estática hacia una VLAN de destino, repitan la prueba y
documenten la falla. Restablezcan exactamente la ruta y demuestren la
recuperación. No modifiquen otras redes ni desactiven equipos compartidos.

### 7. Entregables y reflexión

Entreguen un reporte PDF por equipo, mediante la tarea de Moodle o el medio
indicado por el docente, con:

1. Número de rack, integrantes, roles y tabla de direccionamiento con valores
   reales, sin la letra R.
2. Diagrama de la topología implementada e identificación de interfaces.
3. Fotografías del rack, enlaces y etiquetas de los equipos; no incluyan
   credenciales ni datos ajenos.
4. Capturas legibles de VLAN, trunk, SVI, puerto enrutado y tablas de rutas:
   `show vlan brief`, `show interfaces trunk`, `show ip interface brief`,
   `show ip route` y la comprobación de switchport indicada en la sección 5.
5. La matriz completa de los 15 pares con resultados de ping en ambos sentidos;
   incluyan capturas o transcripciones identificables que respalden cada par,
   con IP de origen y destino. Agreguen evidencia de las dos trazas y de la
   falla controlada y su recuperación.
6. Una reflexión individual breve y respuestas a estas preguntas:
   - ¿Qué dispositivo enruta entre VLAN de Corrales y cuál entre VLAN de Empaque?
   - ¿Por qué un puerto enrutado no pertenece a una VLAN de acceso?
   - ¿Qué sucede si solo existe la ruta de ida entre las zonas?
   - ¿Por qué una SVI puede estar inactiva aunque esté configurada?
   - ¿Qué diferencias observaron entre las rutas conectadas y las estáticas?

### 8. Rúbrica de evaluación

Cada criterio se califica con Excelente (3), Bueno (2), Aceptable (1) o
Insuficiente (0). Puntaje = **nivel / 3 × ponderación**; la suma máxima es
100 puntos.

| Criterio | Ponderación | Excelente (3) | Bueno (2) | Aceptable (1) | Insuficiente (0) |
|---|---:|---|---|---|---|
| VLAN y direccionamiento | 20% | Seis VLAN, puertos y direcciones correctos; tabla completa por rack. | Configuración funcional con una omisión documental menor. | Hay errores corregibles o falta parte de la tabla. | No se demuestra la segmentación o el direccionamiento. |
| Router-on-a-stick | 20% | Trunk y tres subinterfaces correctos; verifica comunicación de los tres pares de Corrales. | Funciona y se verifican los pares, con una omisión menor. | Funciona parcialmente o faltan pruebas de pares. | No se demuestra el ruteo entre VLAN de Corrales. |
| Switch L3 y puerto enrutado | 20% | SVI, `ip routing`, tránsito y puerto enrutado correctos; verifica los tres pares de Empaque. | Funciona con evidencia de los pares y una omisión menor. | Configuración o pruebas parciales. | No se demuestra ruteo L3 ni puerto enrutado funcional. |
| Rutas y comunicación entre zonas | 20% | Rutas de ida y vuelta correctas y nueve pares entre zonas comprobados en ambos sentidos. | Las rutas funcionan y falta evidencia menor en un par. | Conectividad parcial o varias pruebas faltantes. | No se demuestra comunicación entre zonas. |
| Evidencia, diagnóstico y reflexión | 20% | Matriz completa, capturas, fotografías, trazas, falla y recuperación; reflexión clara de cada integrante. | Evidencia verificable con una omisión menor y reflexión adecuada. | Evidencia incompleta o explicación limitada. | Evidencia insuficiente para verificar el trabajo. |
| **Total** | **100%** | | | | |

## Notas

- Si el trunk no levanta, revisen el cable, estado físico, VLAN permitidas y
  encapsulación 802.1Q. El enlace a SW-EMP es de capa 3, **no** un trunk.
- Si falla una comunicación entre zonas, revisen gateways, `ip routing`,
  conectividad del tránsito y rutas estáticas en **ambos** dispositivos.
- Para un `ping` fallido, comprueben que las PC usen subred, máscara y gateway
  correctos, que las SVI pertinentes estén activas y que ICMP esté permitido.
- Si alguna prueba no funciona, documenten el resultado real y el diagnóstico;
  no presenten capturas de otro rack como evidencia propia.
- Al finalizar, sigan las indicaciones del docente para dejar el rack en
  condiciones seguras. No ejecuten borrados de configuración sin autorización.

## Referencias

1. Tecnológico Nacional de México. *Conmutación y Enrutamiento en Redes de
   Datos*. Programa de estudio, unidades 1 y 2.
2. Cisco. *Configure Inter-VLAN Routing with Catalyst Switches*.
   https://www.cisco.com/c/en/us/support/docs/lan-switching/inter-vlan-routing/41260-189.html
   Consulten también la documentación del modelo y versión del laboratorio.
