# Rúbrica común de los proyectos integradores

Esta rúbrica se aplica tanto al proyecto **La Vaca Lola** como al proyecto
**ISP**. Se evalúa el logro de los resultados definidos para el escenario
seleccionado; por ello, los servicios y la escala de la infraestructura deben
ser pertinentes al contexto y a los recursos disponibles, no necesariamente
idénticos entre equipos. Además, esta versión incorpora el nuevo criterio de
15 puntos para evaluar la [actividad 4.3 de reconocimiento, ataque controlado y
mitigación](./Actividad%204.3%20-%20Reconocimiento%20ataque%20y%20mitigacion.md)
en la red de laboratorio.

## Escala y cálculo

| Nivel | Desempeño | Valor |
|---|---|---:|
| Excelente | Cumple de forma completa, coherente y verificable; justifica sus decisiones y demuestra dominio del criterio. | 3 |
| Bueno | Cumple el criterio en sus aspectos esenciales, con omisiones menores que no impiden verificar el resultado. | 2 |
| Aceptable | Presenta avances parciales; hay omisiones o inconsistencias que limitan la operación o su verificación. | 1 |
| Insuficiente | El resultado es incompleto, incorrecto o no aporta evidencia suficiente para demostrar el criterio. | 0 |

**Puntaje por criterio:** (nivel obtenido / 3) × ponderación. La calificación
final se obtiene sumando los puntajes de todos los criterios. Esta versión contiene
115 puntos antes de la normalización; Moodle realizará el ajuste de calificación
definido por la persona docente. Si el nivel 0 corresponde a una ausencia de evidencia, se registra
como insuficiente.

## Criterios de evaluación

| Criterio | Ponderación | Excelente (3) | Bueno (2) | Aceptable (1) | Insuficiente (0) |
|---|---:|---|---|---|---|
| Arquitectura, configuración y servicios de red | 20% | La topología, segmentación, direccionamiento y configuraciones son coherentes con el escenario; implementa y valida los servicios pertinentes de las unidades, como DNS, web y archivos. | La solución es funcional y adecuada, con omisiones menores en documentación, configuración o pruebas de servicios. | Hay componentes o servicios incompletos, poco justificados o con pruebas parciales. | La arquitectura no es funcional o no presenta evidencia de configuración y servicios. |
| Aplicación integrada de FCAPS | 25% | Demuestra las cinco funciones mediante procedimientos y evidencias relacionadas: fallas, cambios y respaldos, medición de consumo, desempeño y seguridad; integra al menos un caso operativo. | Cubre las cinco funciones, aunque la integración o la evidencia de alguna de ellas es limitada. | Solo demuestra parcialmente las funciones; faltan evidencias o hay poca relación entre ellas. | No demuestra de forma verificable las funciones FCAPS requeridas. |
| NOC y observabilidad | 20% | El NOC presenta vistas claras y útiles del estado de red, topología, servicios, métricas y alertas; los datos permiten detectar y analizar eventos del escenario. | El NOC es utilizable y muestra el estado y algunas métricas o alertas relevantes, con aspectos de cobertura por mejorar. | El NOC es parcial o sus vistas no permiten interpretar con claridad el estado operativo. | No presenta NOC o no hay evidencia funcional de monitoreo y observabilidad. |
| Gestión de tickets e incidentes | 10% | Registra, prioriza, asigna y documenta incidentes con diagnóstico, acciones, evidencias, tiempos y cierre; el seguimiento es trazable. | Registra y resuelve incidentes con seguimiento suficiente, aunque falta algún dato o etapa menor. | Los registros son incompletos y dificultan reconstruir el diagnóstico o seguimiento. | No presenta un proceso ni registros verificables de tickets o incidentes. |
| Documentación técnica y evidencias | 15% | Entrega documentación clara y consistente, inventario, diagramas, configuraciones relevantes, registros y evidencias reproducibles que respaldan los resultados. | La documentación permite comprender y verificar la solución, con algunas omisiones menores. | La documentación o las evidencias son parciales, desorganizadas o difíciles de relacionar con los resultados. | No entrega documentación suficiente ni evidencias verificables. |
| Reconocimiento, ataque controlado y mitigación | 15 puntos | Delimita y verifica el aislamiento y alcance autorizado; reconoce activos y servicios; demuestra una prueba acotada; aplica una mitigación razonada; repite la prueba, compara el antes y después y documenta una operación legítima de control, limitaciones y recuperación. | Ejecuta los elementos esenciales de la actividad y obtiene una mitigación verificable, con omisiones menores en alcance, comparación, documentación o recuperación. | Presenta avance parcial: el reconocimiento o ataque es incompleto, la mitigación solo es parcial o la evidencia antes/después no permite confirmar el resultado. | No cuenta con autorización o aislamiento verificable, excede el alcance, no ejecuta una prueba segura, no mitiga ni documenta el resultado. | 
| Demostración, comunicación y colaboración | 10% | El equipo realiza una demostración ordenada, explica decisiones y resultados con precisión y evidencia la participación y responsabilidades de sus integrantes. | La demostración comunica la solución y participan los integrantes, con problemas menores de claridad o coordinación. | La demostración es incompleta o la participación y explicación de responsabilidades son desiguales. | No logra explicar ni demostrar la solución, o no se evidencia la contribución del equipo. |
| **Total** | **115 puntos** |  |  |  |  |

## Evidencias sugeridas

- Diagramas de arquitectura, topología, direccionamiento y segmentación.
- Capturas o reportes de servicios y pruebas de conectividad.
- Inventario, respaldos y registro de cambios de configuración.
- Vistas del NOC, métricas, umbrales, alertas y bitácoras.
- Registro de tickets e incidentes con diagnóstico, solución y tiempos.
- Evidencia de controles y pruebas de seguridad dentro del entorno académico.
- Bitácora de reconocimiento, ataque controlado y mitigación de la actividad 4.3, con alcance autorizado, aislamiento, evidencia antes/después, operación legítima y recuperación.
- Informe final y demostración funcional del escenario.

Los indicadores de alcance A-F se valoran mediante la calidad y autonomía
demostradas en los productos, el desempeño y las evidencias del proyecto, de
acuerdo con la correspondencia institucional para cada tipo de evidencia.
