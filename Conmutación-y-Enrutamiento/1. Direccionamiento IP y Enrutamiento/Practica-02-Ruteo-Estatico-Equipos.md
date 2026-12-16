# Practica 02: Enrutamiento Estatico en Equipos (Laboratorio por Racks)

## Objetivo
Configurar y verificar los distintos tipos de rutas estaticas (directamente conectada, siguiente salto, completamente especificada y flotante) en una red de laboratorio compartida, trabajando en equipo, comunicando acuerdos de direccionamiento y documentando el proceso con evidencia.

**Duracion estimada:** 1 hora (60 minutos). La lectura completa de las instrucciones y la propuesta de direccionamiento se recomienda hacerlas antes de la sesion; el tiempo es limitado, por lo que deben distribuir las tareas entre integrantes.

Objetivos de aprendizaje:
- Practicar los diferentes tipos de rutas estaticas.
- Trabajar de forma colaborativa.
- Desarrollar habilidades de comunicacion tecnica.
- Documentar el trabajo realizado.

## Competencias a desarrollar
- Configura enrutamiento estatico IPv4 en routers fisicos para lograr conectividad entre redes remotas.
- Interpreta la tabla de enrutamiento y distingue el tipo de cada ruta.
- Implementa rutas de respaldo mediante distancia administrativa (ruta estatica flotante).
- Colabora y se comunica con otros equipos para acordar un plan de direccionamiento.
- Documenta configuraciones y resultados con evidencia verificable.

## Introduccion
Cada equipo opera un rack con un router, un switch y 2 PC. Los 6 routers del laboratorio estan interconectados mediante enlaces seriales y Ethernet, formando una red compartida. Cada router lleva el nombre de un pueblo originario del norte y noroeste de Mexico:

| Rack | Nombre del router (hostname) | Pueblo originario |
|------|------------------------------|-------------------|
| 1 | Raramuri | Rarámuri (Chihuahua) |
| 2 | Yoeme | Yoeme o yaqui (Sonora) |
| 3 | Yoreme | Yoreme o mayo (Sonora y Sinaloa) |
| 4 | Comcaac | Comcaac o seri (Sonora) |
| 5 | Cucapa | Cucapá (Baja California y Sonora) |
| 6 | Guarijio | Guarijío o makurawe (Sonora y Chihuahua) |

Configuren el nombre con `hostname <nombre>`. Esta practica **no utiliza ruta por defecto**: todas las redes remotas se alcanzan con rutas estaticas especificas. Ningun equipo puede alcanzar las LAN de los demas sin rutas correctas, por lo que el exito de la practica depende de la coordinacion entre equipos: un error de direccionamiento en un rack afecta a sus vecinos.

Tipos de ruta estatica a practicar:

| Tipo | Sintaxis | Cuando se usa |
|------|----------|---------------|
| Directamente conectada | `ip route <red> <mascara> <interfaz-salida>` | Enlaces punto a punto (seriales) |
| Siguiente salto | `ip route <red> <mascara> <ip-siguiente-salto>` | Enlaces multiacceso o cualquier enlace con vecino conocido |
| Completamente especificada | `ip route <red> <mascara> <interfaz-salida> <ip-siguiente-salto>` | Enlaces Ethernet, evita recursividad y ARP innecesario |
| Flotante | Cualquiera de las anteriores con distancia administrativa mayor, p. ej. `... 130` | Respaldo ante falla de la ruta principal (AD por defecto de ruta estatica = 1) |

## Indicaciones generales
1. **Lean completamente estas instrucciones antes de tocar los equipos.** Anoten dudas y resuelvanlas con el docente antes de comenzar.
2. **Definan el direccionamiento antes de configurar.** Usen el pizarron como documentacion compartida entre todos los equipos del laboratorio (rack, vecinos, redes, IP de cada interfaz).
3. Reparto de roles sugerido dentro del equipo: coordinacion de comunicacion con otros equipos, configuracion, evidencia y verificacion. Todas las personas del equipo deben poder explicar lo realizado.
4. Guarden la configuracion (`copy running-config startup-config`) al terminar.

## Equipo de proteccion e higiene
- Mantener orden en el area de trabajo y en el cableado; no jalar cables ni dejarlos en el paso.
- Evitar alimentos y bebidas cerca de los equipos.
- No desconectar ni mover cables seriales o Ethernet de otros racks.
- Verificar que el equipo este apagado o sin trafico antes de reconectar cables, si es necesario.
- Cerrar sesion de consola y guardar configuraciones al terminar.

## Material y equipo necesario
### Materiales e insumos
- Pizarron y marcadores (documentacion compartida de direccionamiento).
- Formato digital o libreta para registrar comandos y resultados.
- Camara o capturador de pantalla para evidencia.

### Equipo de laboratorio (por rack)
- 1 router con 2 interfaces seriales y 2 interfaces Ethernet (una para la LAN local y otra para enlazar con el router de otro rack).
- 1 switch.
- 2 PC con cable de consola y adaptador USB-serial.
- Cables seriales (DTE/DCE), cables Ethernet (directo/cruzado segun el caso).

### Herramientas
- Terminal de consola (PuTTY, minicom o similar).
- Comandos: `show ip interface brief`, `show ip route`, `show running-config`, `ping`, `traceroute`.

## Instrucciones

### Fase 1. Planeacion (sin configurar)
1. Lean completamente la practica.
2. Identifiquen su numero de rack (**R**).
3. Averigüen con que rack esta conectado cada uno de los 3 enlaces de su router (2 seriales y 1 Ethernet hacia otro router; la otra Ethernet es la LAN): revisen etiquetas de cable y comuniquense con los equipos vecinos. Registren en el pizarron:

   | Mi rack | Interfaz local | Rack vecino | Interfaz del vecino | Tipo de enlace |
   |---------|----------------|-------------|---------------------|----------------|
   | R | | | | Serial / Ethernet |

4. Definan el direccionamiento:
   - **LAN local:** `192.168.R.0/24`.
   - **Enlace entre routers vecinos:** `192.168.T.0/24`, donde **T** se forma con el numero de ambos racks, **poniendo primero el menor**. Ejemplo: Rack 5 conectado a Rack 1 -> T = 15, red `192.168.15.0/24`; el Rack 1 usa `192.168.15.1` y el Rack 5 usa `192.168.15.5` (la IP del router en el enlace es el numero de su rack).
5. Completen en el pizarron la tabla general de redes del laboratorio (todas las LAN y todos los enlaces) y copienla a su documentacion.

### Fase 2. Red local
6. Configuren la IP del router (`192.168.R.1`), de las 2 PC (`192.168.R.10` y `.11`, mascara `255.255.255.0`, gateway `192.168.R.1`). Activen la interfaz con `no shutdown`.
7. Prueben conectividad: PC a PC, PC a gateway. **Tomen evidencia.**

*Pregunta de verificacion:* ¿Que codigos de ruta aparecen en `show ip route` en este momento y por que?

### Fase 3. Enlaces con routers vecinos
8. Configuren cada enlace (2 seriales y 1 Ethernet) con la red `192.168.T.0/24` correspondiente, usando como IP la de su numero de rack. En los seriales, acuerden con el vecino quien es DCE y configuren `clock rate` (ej. `clock rate 64000`) solo en el extremo DCE.
9. Prueben conectividad con el router vecino (`ping`) en cada enlace. **Tomen evidencia.**
10. Ejecuten `show ip route` y **tomen evidencia** de la tabla de ruteo.

*Pregunta de verificacion:* ¿Que redes aparecen y cuales faltan para alcanzar las LAN de racks no vecinos?

### Fase 4. Rutas estaticas
11. Para **cada red remota** del laboratorio, configuren una ruta estatica. Deben utilizar, al menos una vez cada una:
    - una ruta **directamente conectada** (interfaz de salida; solo en enlaces seriales),
    - una ruta de **siguiente salto** (IP del vecino),
    - una ruta **completamente especificada** (interfaz de salida + IP del vecino).
12. Verifiquen `show ip route` e identifiquen en la salida el codigo `S` y como se muestra cada tipo de ruta. **Tomen evidencia.**
13. Verifiquen conectividad hacia las PC de las redes remotas con `ping` y `traceroute`. **Tomen evidencia.**

*Pregunta de verificacion:* ¿Que diferencia observan en la tabla entre la ruta por interfaz de salida y la de siguiente salto?

### Fase 5. Rutas estaticas flotantes
14. Para **al menos 2 redes remotas**, configuren una ruta estatica flotante por un camino alterno (otro vecino/enlace) con distancia administrativa mayor que la ruta principal, por ejemplo:

    `ip route 192.168.X.0 255.255.255.0 <ip-vecino-alterno> 130`

15. Verifiquen con `show ip route` que **no** aparecen en la tabla (estan en respaldo) y con `show running-config | include ip route` que estan configuradas. **Tomen evidencia.**
16. Desde una PC de su rack, lancen un **ping continuo** hacia una PC de una red remota que tenga ruta flotante (Windows: `ping -t <ip>`; Linux: `ping <ip>`). **Tomen evidencia.**
17. En el router, ejecuten `shutdown` en la interfaz de salida de la ruta principal hacia esa red remota.
18. Observen y respondan (con evidencia):
    - ¿Se instala la ruta flotante en la tabla de ruteo?
    - ¿Se interrumpe la conexion (ping)? ¿Cuantos paquetes se perdieron?
    - ¿Que pasa con el ping de retorno si el rack remoto no tiene su propia ruta alterna? Coordinen con ese equipo.
19. Restablezcan la interfaz con `no shutdown`, verifiquen que la ruta principal regresa a la tabla y documenten.

## Evidencia esperada
Documento en PDF (un reporte por equipo) con capturas de pantalla o fotografias **legibles**. **Cada imagen debe llevar una descripcion de lo que se hizo y cual fue el resultado.**

- Tabla de direccionamiento del laboratorio (foto del pizarron) y tabla de vecinos.
- Conectividad en la LAN local (Fase 2).
- Conectividad con routers vecinos (Fase 3) y tabla de ruteo inicial.
- Configuracion y tabla de ruteo con los tres tipos de ruta estatica; pruebas de conectividad (Fase 4).
- Rutas flotantes: configuracion, tabla sin ellas, ping continuo, tabla tras `shutdown` y resultado del ping (Fase 5).
- Respuestas a las preguntas de verificacion.
- Reflexion final por equipo (5 a 8 lineas): problemas de comunicacion o de configuracion encontrados y como se resolvieron.

## Notas
- Si un ping falla, verifiquen en orden: estado de interfaz, IP/mascara, clock rate (seriales), ruta en ambos sentidos. **La ruta de regreso tambien es necesaria.**
- No se permite `ip route 0.0.0.0 0.0.0.0` (ruta por defecto) en esta practica.
- Los enlaces dependen de otros equipos: comuniquen cambios de IP antes de hacerlos y actualicen el pizarron.
- No modifiquen la configuracion de los routers de otros racks.
- Valores sugeridos de AD para flotantes: 5 a 254 (mayor que la ruta principal; 130 queda por encima de OSPF/RIP para futuras practicas).

## Instrumento de evaluacion: Rubrica

Evidencia por producto (reporte del equipo) y desempeno colaborativo. Escala: Excelente (3), Bueno (2), Aceptable (1), Insuficiente (0).

| Criterio | Excelente (3) | Bueno (2) | Aceptable (1) | Insuficiente (0) |
|----------|---------------|-----------|---------------|------------------|
| Planeacion y direccionamiento | Plan completo y correcto, definido en el pizarron antes de configurar, sin conflictos | Plan correcto con ajustes menores | Plan incompleto, con correcciones durante la configuracion | Plan ausente o con errores que impiden la conectividad |
| Rutas estaticas (3 tipos) | Los tres tipos configurados correctamente hacia todas las redes remotas, con conectividad total | Los tres tipos configurados, conectividad en la mayoria de redes | Solo algunos tipos o conectividad parcial | Configuracion incorrecta o sin conectividad |
| Rutas flotantes | Al menos 2 correctas, comportamiento ante falla explicado y sustentado | 2 correctas, explicacion parcial | 1 ruta correcta o sin explicacion del comportamiento | No configuradas o incorrectas |
| Colaboracion y comunicacion | Coordinacion proactiva con otros equipos; roles claros y rotados | Buena coordinacion, roles definidos | Comunicacion limitada o roles poco claros | Sin coordinacion; afecta el trabajo de otros equipos |
| Documentacion y evidencia | Todas las evidencias legibles, con descripcion y resultado en cada imagen | Evidencias completas, algunas descripciones superficiales | Evidencias faltantes o descripciones minimas | Evidencias ilegibles, sin descripcion o ausentes |
| Reflexion y analisis | Responde todas las preguntas con analisis tecnico preciso | Respuestas correctas con poco detalle | Respuestas basicas o parcialmente incorrectas | Sin respuestas o sin relacion con lo observado |

**Puntaje maximo:** 18 puntos (6 criterios x 3). Calificacion = (puntos obtenidos / 18) x 100.

## Referencias
1. Cisco Systems. (2024). *IP Routing Configuration Guide: Static Routing*. https://www.cisco.com/c/en/us/support/routers/index.html
2. Odom, W. (2020). *CCNA 200-301 Official Cert Guide, Volume 1*. Cisco Press.
3. Dooley, K. (2018). *CCNA Routing and Switching Complete Study Guide*. Sybex.
