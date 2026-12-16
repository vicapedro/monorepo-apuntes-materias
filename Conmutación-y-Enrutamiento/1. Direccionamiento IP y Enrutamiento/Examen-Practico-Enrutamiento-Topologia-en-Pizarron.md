# Examen práctico: Diseño y enrutamiento de una red

## Propósito
Interpretar una topología de red, diseñar su direccionamiento IPv4 con VLSM y configurar el enrutamiento para lograr conectividad extremo a extremo en Cisco Packet Tracer.

## Datos de aplicación

- **Modalidad:** equipos de hasta 4 integrantes. El profesor puede ajustar el tamaño según la topología.
- **Duración:** la establecerá el profesor antes de iniciar.
- **Herramienta:** Cisco Packet Tracer.
- **Evaluación:** 100 puntos. La implementación puede realizarse en equipo; la explicación técnica se evalúa individualmente.

## Topología y datos del examen
Al inicio, el profesor dibujará en el pizarrón la topología que deberá implementarse. No se entregará un archivo de topología prediseñado. Antes de empezar, el profesor indicará y dejará visibles:

- Los routers, switches, enlaces y segmentos LAN que forman la topología.
- La cantidad de hosts requerida en cada LAN.
- La dirección de red IPv4 y el prefijo disponibles para el ejercicio.
- El protocolo de enrutamiento que se debe configurar: RIP, EIGRP u OSPF.
- Cualquier requisito específico de interfaces, nombres de dispositivos o rutas estáticas.

Cada equipo transcribirá el diagrama del pizarrón a Packet Tracer. Si el profesor no asigna nombres, se utilizarán etiquetas consistentes (por ejemplo, R1, R2, LAN-A). Para OSPF, el alcance es de una sola área.

## Instrucciones

1. Analicen el diagrama y registren los routers, enlaces punto a punto, LAN y cantidad de hosts por segmento. Soliciten aclaraciones al profesor antes de iniciar la configuración si algún dato del pizarrón es ilegible o incompleto.
2. Elaboren un plan IPv4 con VLSM a partir del bloque proporcionado. Asignen primero las subredes que requieren más hosts y reserven subredes adecuadas para los enlaces entre routers.
3. Implementen en Packet Tracer la topología indicada. Configuren nombres de dispositivos, interfaces, direcciones IP, máscaras y gateways predeterminados. Incluyan al menos una PC por LAN.
4. Configuren en todos los routers el protocolo asignado por el profesor. Anuncien las redes necesarias y verifiquen que las interfaces relevantes estén activas. No agreguen rutas por defecto salvo que el diagrama o el profesor las requieran y puedan justificar su uso.
5. Comprueben la conectividad dentro de cada LAN y entre LAN remotas. Usen `ping`, `tracert`/`traceroute` y los comandos de consulta pertinentes, como `show ip route` y `show ip protocols`.
6. Si una prueba falla, localicen la causa y documenten el diagnóstico y la corrección. No se considerará suficiente repetir comandos sin explicar qué se verificó.
7. Cada integrante responderá individualmente las preguntas de comprensión y defenderá una decisión técnica del diseño. El profesor puede preguntar por el cálculo de una subred, el aprendizaje de rutas o el diagnóstico de una falla.

## Entregables

### 1. Archivo de Packet Tracer
Un archivo `.pkt` por equipo, nombrado `Equipo##_ExamenEnrutamiento.pkt`, que incluya la topología completa, direccionamiento y configuración solicitados.

### 2. Reporte técnico
Un reporte breve en PDF o documento digital que contenga:

- Diagrama legible de la topología transcrita, con nombres de routers, interfaces, enlaces y LAN.
- Tabla de direccionamiento con cada subred, prefijo/máscara, dirección de red, rango utilizable, broadcast y cantidad de hosts requerida.
- Tabla de direcciones asignadas a las interfaces de routers y a las PCs, incluidos sus gateways.
- Evidencia de la configuración del protocolo y de las tablas de enrutamiento de los routers.
- Resultados de pruebas de conectividad entre LAN: al menos una prueba dentro de la misma LAN y pruebas entre cada par de LAN remotas indicado por el profesor. Incluyan `traceroute` para una ruta entre extremos.
- Un diagnóstico documentado de una falla encontrada durante la implementación o, si no hubo fallas, una prueba controlada propuesta por el equipo y el resultado esperado.
- Conclusión técnica breve sobre el funcionamiento del protocolo asignado y una mejora razonada para la red.

La evidencia debe corresponder al archivo `.pkt` entregado. Las capturas de pantalla deben ser legibles y mostrar el comando ejecutado y su resultado.

## Preguntas de comprensión individual
El profesor seleccionará preguntas de acuerdo con el protocolo y el diagrama del examen. Cada estudiante debe poder explicar, sin limitarse a leer el reporte:

- Cómo se determinó el prefijo de una subred a partir de la cantidad de hosts requerida.
- La diferencia entre una ruta conectada, una ruta estática y una ruta aprendida dinámicamente.
- Qué información permite verificar que el protocolo asignado está activo y qué representa una ruta aprendida en la tabla de enrutamiento.
- Cómo aislaría una falla de conectividad entre dos LAN de la topología.
- Qué cambio recomendaría si aumentara la cantidad de hosts o se agregara un nuevo segmento.

## Rúbrica de evaluación

En cada criterio, el nivel alcanzado se califica con el puntaje indicado. El nivel **Insuficiente** corresponde a cero puntos en ese criterio.

| Criterio | Excelente | Bueno | Aceptable | Insuficiente |
|---|---|---|---|---|
| Comprensión del diagrama y fundamentos (20 puntos) | **20:** interpreta todos los segmentos y explica correctamente VLSM, rutas y protocolo asignado. | **16:** interpretación correcta con una imprecisión menor en la explicación. | **12:** identifica los elementos principales, pero presenta varias confusiones o requiere apoyo. | **0:** no identifica segmentos o no logra explicar los conceptos básicos aplicados. |
| Plan de direccionamiento VLSM (20 puntos) | **20:** subredes válidas, sin solapamientos, con capacidad suficiente y asignación correcta a todos los segmentos. | **16:** plan funcional con un error menor que no causa solapamientos ni impide la conectividad. | **12:** plan parcialmente funcional; hay errores de prefijo, capacidad o asignación que requieren corrección. | **0:** el plan presenta solapamientos o errores que impiden direccionar la topología. |
| Configuración de dispositivos y enrutamiento (20 puntos) | **20:** interfaces, gateways y protocolo configurados correctamente en todos los dispositivos pertinentes. | **16:** configuración funcional con un error menor o parámetros subóptimos. | **12:** configuración parcial; faltan rutas o hay errores que limitan la conectividad. | **0:** no se configura el protocolo asignado o la configuración no permite establecer rutas. |
| Verificación y diagnóstico (10 puntos) | **10:** pruebas completas y correctas; identifica causa y corrección de fallas con evidencia. | **8:** pruebas suficientes con una omisión menor; diagnóstico mayormente correcto. | **6:** pruebas limitadas y diagnóstico incompleto o poco sustentado. | **0:** no presenta pruebas verificables ni un diagnóstico pertinente. |
| Sustentación y propuesta de mejora (30 puntos) | **30:** cada integrante justifica decisiones con evidencia, interpreta resultados y propone una mejora viable con argumentos técnicos. | **24:** explicación adecuada y mejora pertinente, con justificación incompleta en algún aspecto. | **18:** explicación general con escasa relación entre evidencia, decisión y mejora propuesta. | **0:** no logra sustentar las decisiones ni propone una mejora relacionada con la topología. |
| **Total** | **100** |  |  |  |

## Distribución de la evaluación por nivel cognitivo

| Nivel cognitivo predominante | Evidencia | Ponderación |
|---|---|---:|
| Comprender | Interpretación del diagrama y preguntas individuales sobre direccionamiento y rutas | 20% |
| Aplicar y analizar | Plan VLSM, configuración del protocolo y verificación/diagnóstico de conectividad | 50% |
| Evaluar y crear | Sustentación de decisiones técnicas y propuesta de mejora | 30% |

## Criterios de aprobación

- **Puntaje mínimo aprobatorio:** el establecido por el profesor o la institución para el curso.
- **Requisito técnico:** el archivo debe abrir correctamente y representar la topología dibujada en el pizarrón.
- La conectividad no se acredita únicamente con capturas: debe poder verificarse en el archivo entregado y explicarse durante la sustentación.
