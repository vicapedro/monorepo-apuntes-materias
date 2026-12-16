# Actividad 1: Comprensión de DHCPv4 mediante programación de un sniffer y un servidor

## Datos generales

| Campo | Información |
|---|---|
| **Asignatura** | Administración de Redes |
| **Unidad** | 2. Servicios de Red (2.1 DHCP) |
| **Metodología** | Aprendizaje Basado en Retos (ABR) con trabajo autónomo |
| **Modalidad** | Presencial con trabajo extraclase; entrega en Moodle |
| **Duración estimada** | 6 horas: Parte 1 (2 h) y Parte 2 (4 h), distribuidas en sesiones de 60 minutos y trabajo autónomo |
| **Organización** | Individual (se permite discutir el diseño en parejas; el código es individual) |
| **Tipo de evidencia** | Producto (código y reporte) y desempeño (demostración) |

## Objetivo

Comprender el funcionamiento del protocolo DHCPv4 mediante la programación de un sniffer que decodifique sus mensajes y de un servidor simple que responda según lo establecido en la RFC 2131.

## Competencia a desarrollar

Instala, configura y administra diferentes servicios de red para satisfacer las necesidades específicas de las organizaciones (competencia específica de la Unidad 2 del programa oficial).

Se integran saberes de Redes de Computadoras, Conmutación y Enrutamiento, Lenguajes de Interfaz, Software de Sistema y Estructura de Datos.

## Resultados de aprendizaje observables

Al finalizar, la persona estudiante:

1. Decodifica los campos de un datagrama DHCP a partir de bytes en orden de red.
2. Explica la secuencia de mensajes de una concesión y su renovación.
3. Contrasta la salida de su herramienta con un analizador profesional y justifica las diferencias.
4. Implementa un servidor que mantiene un registro de concesiones con su ciclo de vida.
5. Documenta decisiones de diseño y pruebas con evidencia verificable.

## Referencias

- Droms, R. (1997). *RFC 2131: Dynamic Host Configuration Protocol*. IETF. https://www.rfc-editor.org/info/rfc2131/
- Alexander, S., & Droms, R. (1997). *RFC 2132: DHCP Options and BOOTP Vendor Extensions*. IETF. https://www.rfc-editor.org/info/rfc2132/
- Documentación oficial del lenguaje y de la biblioteca de sockets que elijan.
- Apunte de la unidad: [2.1-DHCP.md](2.1-DHCP.md).

## Condiciones de trabajo y seguridad

- **Lenguaje libre:** utilicen el lenguaje que dominen. Pueden usar la biblioteca estándar de sockets; no se permite utilizar bibliotecas o código que ya implementen el protocolo DHCP, ni copiar un servidor existente.
- **Privilegios:** el puerto 67 es un puerto privilegiado. Ejecutar el programa requiere permisos de administrador, o bien una capacidad específica concedida por el sistema operativo. Utilicen el mínimo de privilegios necesario y solo mientras ejecuten la prueba.
- **Servicios existentes:** si la máquina ya ejecuta un servicio que usa el puerto 67, no lo detengan en una red institucional. Trabajen en una máquina virtual o en otra computadora.
- **Parte 1:** puede hacerse en cualquier red en la que tengan autorización para capturar tráfico.
- **Parte 2:** debe ejecutarse **únicamente en una red aislada** (red interna de VirtualBox/VMware, GNS3/PNetLab o un switch sin conexión a la red institucional). Un servidor DHCP no autorizado puede dejar sin conectividad a otras personas.
- **Privacidad:** las direcciones MAC y los nombres de equipo identifican dispositivos. No publiquen capturas de redes ajenas ni incluyan datos de otras personas en los entregables; ofusquen los valores si es necesario.
- **Respaldo:** trabajen en una máquina virtual o creen una instantánea antes de la Parte 2.

## Parte 1: Sniffer de DHCP

### Reto

Programar una herramienta que escuche en el puerto 67 e imprima cada campo de los datagramas DHCP que reciba, en un formato legible.

### Requisitos

1. Reciban el datagrama completo y decodifiquen **todos los campos de la cabecera fija** definidos en la RFC 2131, indicando su nombre y valor interpretado (no solo bytes crudos).
2. Recuerden que los valores multibyte se transmiten en orden de red (*big endian*). La arquitectura de su computadora puede utilizar otro orden; verifiquen que las conversiones sean correctas en su plataforma y lenguaje.
3. Decodifiquen la sección de opciones, al menos las que utilizará el servidor de la Parte 2 y el tipo de mensaje DHCP. Las opciones no reconocidas deben mostrarse de forma identificable sin interrumpir el programa.
4. Validen lo que reciben: el programa no debe fallar ante un datagrama truncado o mal formado.
5. Impriman la hora de recepción y la dirección de origen de cada paquete.

### Prueba

1. Ejecuten el sniffer con los permisos necesarios.
2. Generen tráfico DHCP: reinicien la interfaz de otra máquina o soliciten una renovación desde un cliente. Registren al menos una secuencia completa de mensajes.
3. Analicen los paquetes conforme van llegando. Identifiquen qué mensajes ven y cuáles no ven y expliquen por qué.

### Comparación con Wireshark

1. Ejecuten Wireshark mientras capturan los mismos eventos y establezcan el filtro de visualización `udp.port == 67`.
2. Comparen su salida con la de Wireshark para uno o más paquetes.
3. Describan las diferencias encontradas: campos, interpretación de valores, opciones, paquetes visibles, información adicional y comportamiento ante paquetes inválidos. Expliquen a qué se debe cada diferencia.

## Parte 2: Servidor DHCP simple (solo en red aislada)

### Reto

Programar un servidor DHCPv4 que otorgue concesiones a clientes reales o virtuales de una red aislada.

### Alcance funcional

El servidor solo debe proporcionar estos parámetros:

- Máscara de subred.
- Dirección IP.
- Tiempo de concesión (*lease time*).
- Router.
- Nombre de dominio.
- Servidor de nombres de dominio (DNS).

### Requisitos

1. **Configuración:** definan un mecanismo para configurar el servicio (parámetros de línea de comandos o archivo de configuración). Los valores codificados dentro del programa son la opción menos recomendable; si los usan, justifiquen la decisión. Como mínimo deben ser configurables el rango de direcciones, los parámetros anteriores y la interfaz de escucha.
2. **Registro de concesiones (*bindings*):** elijan y justifiquen la estructura de datos (lista, tabla hash con la MAC como clave, arreglo u otra). Cada registro debe incluir, al menos, identificación del cliente, dirección asignada, hora de la concesión y estado (activo o inactivo).
3. **Ciclo de vida de una concesión:**
   - Al recibir un mensaje del cliente, busquen en el registro; si corresponde, agreguen una nueva concesión y anoten la hora.
   - Verifiquen si alguna concesión expiró y márquenla como inactiva.
   - Si una concesión permanece inactiva más de 5 minutos, elimínenla del registro.
   - Si una concesión inactiva se renueva, actualicen su tiempo y márquenla como activa.
4. **Protocolo:** envíen las respuestas adecuadas según los mensajes recibidos y la RFC 2131. Justifiquen en su reporte cómo decidieron la dirección de destino de cada respuesta y qué mensajes del cliente atienden.
5. **Robustez:** no deben asignar la misma dirección a dos clientes distintos ni entregar direcciones fuera del rango configurado. Definan qué ocurre cuando el rango se agota.
6. **Bitácora:** registren en pantalla o archivo los mensajes recibidos, las respuestas enviadas y los cambios de estado del registro.

### Prueba

1. Preparen una red aislada con el servidor y, al menos, dos clientes (máquinas virtuales, contenedores o nodos de simulador).
2. Comprueben que los clientes obtienen y renuevan una dirección, y que los parámetros recibidos coinciden con la configuración.
3. Capturen el intercambio con Wireshark y verifiquen que sus mensajes son interpretados correctamente.
4. Diseñen y ejecuten pruebas de la expiración y eliminación de concesiones. Utilicen tiempos de concesión cortos para poder observarlas.
5. Documenten al menos una prueba de comportamiento límite (por ejemplo, rango agotado o paquete inválido).

## Plan de trabajo sugerido

| Fase | Tiempo | Producto parcial |
|---|---|---|
| Lectura de la RFC 2131 y diseño del programa | 1 h | Diagrama de mensajes y esquema de datos |
| Sniffer y captura | 1 h | Código y salida de una secuencia de mensajes |
| Comparación con Wireshark | Incluida en la fase anterior | Tabla de diferencias |
| Servidor: configuración y registro de concesiones | 1.5 h | Código y pruebas unitarias o manuales |
| Servidor: protocolo y pruebas en red aislada | 2 h | Capturas y bitácora |
| Reflexión y entrega | 0.5 h | Reporte final |

## Entregables

1. **Código fuente** del sniffer y del servidor, con instrucciones para compilar o ejecutar y para configurar el servicio.
2. **Reporte técnico** (PDF) con:
   - Decisiones de diseño, incluida la estructura de datos elegida y su justificación.
   - Tabla de campos del datagrama con su interpretación.
   - Análisis de la secuencia de mensajes observada.
   - Tabla comparativa entre el sniffer y Wireshark.
   - Evidencias de pruebas (capturas, salidas y bitácoras) con datos sensibles ofuscados.
   - Dificultades encontradas, cómo las resolvieron y limitaciones conocidas.
3. **Demostración** breve (en clase o video corto) del servidor atendiendo a un cliente en la red aislada.
4. **Declaración de uso de herramientas:** si utilizaron asistencia de IA, indiquen para qué y en qué parte. Deben poder explicar y modificar cualquier fragmento entregado.

## Preguntas de análisis

1. ¿Por qué el cliente DHCP usa mensajes de difusión antes de tener dirección IP?
2. ¿Qué pasaría si dos servidores DHCP responden a la misma solicitud? ¿Cómo lo maneja el cliente?
3. ¿Qué diferencia hay entre expiración de una concesión y su eliminación del registro en su implementación? ¿Qué ventajas tiene conservar un registro inactivo durante un tiempo?
4. ¿Qué riesgos de seguridad tiene su servidor y qué mitigaciones existen en una red real (por ejemplo, DHCP snooping)?
5. ¿Qué limitaciones tiene su implementación respecto de un servidor DHCP de producción?

## Evaluación

**Tipo de evidencia:** producto y desempeño. **Instrumento:** rúbrica de 4 niveles. Los indicadores A-F aplican a esta evidencia según la correspondencia del TecNM; su ponderación se establece en la matriz de evidencias de la unidad.

| Criterio | Excelente (3) | Bueno (2) | Aceptable (1) | Insuficiente (0) |
|---|---|---|---|---|
| Decodificación en el sniffer | Decodifica todos los campos y opciones requeridos, con conversión correcta del orden de bytes y tolerancia a paquetes inválidos | Decodifica los campos y opciones requeridos con errores menores o sin manejar todos los casos inválidos | Decodifica parte de los campos; hay errores de interpretación | Intento incompleto o con errores graves en la interpretación |
| Análisis y comparación con Wireshark | Explica las diferencias con fundamento en la RFC y propone mejoras | Identifica las diferencias y las explica de manera adecuada | Menciona diferencias sin explicarlas | Comparación ausente o sin relación con la evidencia |
| Registro de concesiones y ciclo de vida | Implementa todas las reglas de estado y justifica la estructura de datos | Implementa las reglas con fallos menores | Implementa parte de las reglas | Implementación incorrecta o sin evidencia |
| Cumplimiento del protocolo | Los clientes obtienen y renuevan una dirección; las respuestas se ajustan a la RFC | Funciona con desviaciones menores | Funciona solo en escenarios limitados | No logra atender a un cliente |
| Configuración y robustez | Configuración flexible; maneja rango agotado y entradas inválidas | Configuración adecuada; maneja la mayoría de los casos | Configuración fija o manejo limitado de errores | Sin mecanismo de configuración o falla ante entradas inválidas |
| Pruebas y evidencias | Pruebas diseñadas, reproducibles y con evidencias completas | Pruebas y evidencias adecuadas | Pruebas básicas con evidencias parciales | Sin pruebas o evidencia irrelevante |
| Seguridad y ética | Respeta la red aislada, ofusca datos y declara el uso de herramientas | Cumple con omisiones menores | Cumple parcialmente | Incumple las condiciones de seguridad |
| Reflexión y calidad del reporte | Análisis profundo, claro y bien organizado | Reflexión adecuada y bien estructurada | Reflexión básica | Reflexión superficial o sin relación con el aprendizaje |

## Lineamientos de entrega en Moodle

- Actividad de tipo **Tarea** con archivo comprimido (código, reporte y bitácoras) y enlace opcional al video.
- Fecha de apertura y cierre definidas por el docente; permitir un reenvío antes de la demostración.
- Retroalimentación mediante la rúbrica de Moodle.

## Notas para el diseño inclusivo (DUA)

- Pueden entregar el reporte como documento, presentación o video con transcripción.
- Si no se dispone de un equipo con privilegios, pueden trabajar en una máquina virtual con instantáneas.
- Pueden elegir el lenguaje y el entorno con el que se sientan más cómodos; la evaluación se centra en comprender el protocolo y en la calidad de la solución.
