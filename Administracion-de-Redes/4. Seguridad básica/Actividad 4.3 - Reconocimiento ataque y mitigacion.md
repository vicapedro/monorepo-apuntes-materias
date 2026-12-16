# Tarea en equipos: reconocimiento, ataque y mitigación en una red de laboratorio

## Propósito

Identificar activos y servicios en la red del proyecto integrador, demostrar una vulnerabilidad seleccionada, aplicar medidas de mitigación y repetir la prueba para comprobar su efecto. La actividad integra reconocimiento, análisis de riesgos, protección de servicios y comunicación de resultados.

## Competencia de la unidad

**Aplica mecanismos de seguridad para proporcionar niveles de confiabilidad en una red.**

## Organización

- **Modalidad:** trabajo en equipo y demostración presencial ante el grupo.
- **Proyecto:** red de **La Vaca Lola** o del **ISP**, implementada en PNetLab con máquinas virtuales.
- **Preparación sugerida:** 2 a 3 horas por equipo, fuera del tiempo de exposición. La persona docente ajustará el tiempo según el escenario y los recursos.
- **Demostración sugerida:** 25 minutos por equipo.
- **Metodología:** aprendizaje basado en problemas, con demostración y análisis de resultados.
- **Evaluación:** guía de observación con retroalimentación docente. La persona docente definirá si la actividad tiene ponderación dentro del curso.

### Roles sugeridos

Distribuyan y roten responsabilidades para que todas las personas puedan explicar el trabajo:

- **Coordinación y alcance:** confirma la autorización y los límites.
- **Reconocimiento:** identifica los activos y servicios autorizados.
- **Demostración:** ejecuta la prueba en el objetivo de laboratorio.
- **Mitigación y verificación:** aplica el control y comprueba su efecto.
- **Documentación y comunicación:** registra resultados y explica decisiones al grupo.

Una persona puede asumir más de un rol si el equipo es pequeño.

## Advertencia: seguridad, autorización y privacidad

**Esta tarea solo puede ejecutarse en un entorno educativo aislado y expresamente autorizado.** Una máquina virtual no es automáticamente segura: debe verificarse que sus interfaces, enlaces y rutas no conecten el escenario vulnerable con Internet, la red institucional, otros equipos o redes de terceros.

Antes de comenzar, acuerden con la persona docente el objetivo, las direcciones de laboratorio, el horario, las técnicas permitidas, el límite de intentos y el criterio de suspensión. Utilicen únicamente cuentas, aplicaciones, documentos y datos ficticios creados para la tarea.

- No exploren ni ataquen redes públicas, institucionales, domésticas, de clientes o de otros equipos sin autorización expresa.
- No publiquen servicios vulnerables ni conecten el laboratorio vulnerable a redes compartidas. Si se necesitan descargas, prepárenlas antes y desconecten cualquier enlace externo durante la demostración.
- No utilicen malware, campañas de denegación de servicio, ataques automatizados masivos ni pruebas fuera del alcance aprobado.
- No expongan contraseñas reales, datos personales, capturas de tráfico ajeno o información de clientes. La captura de tráfico se limita a equipos y cuentas ficticias autorizadas.
- Mantengan una instantánea o respaldo y una vía de recuperación antes de modificar el entorno.
- Detengan la prueba y avisen a la persona docente si aparece un equipo desconocido, una conexión externa, tráfico ajeno, pérdida de control o un resultado fuera del alcance.

Realizar estas acciones sin autorización puede interrumpir servicios, comprometer datos, afectar a otras personas y generar consecuencias académicas, administrativas o legales.

## 1. Selección del ataque

Cada equipo seleccionará **una** opción. La persona docente confirmará que el objetivo y el método son adecuados para el laboratorio.

1. Inyección SQL en una aplicación web.
2. Secuestro de sesión y protección de cookies.
3. Cross-Site Scripting (XSS) y validación de entradas.
4. Ataque a credenciales débiles en un servicio SSH.
5. Suplantación ARP y protección de la red local.
6. Acceso no autorizado a archivos compartidos.
7. Manipulación de identificadores en aplicaciones web (IDOR).
8. Transferencia de zona DNS no autorizada.
9. Interceptación de credenciales en servicios sin cifrado.
10. Explotación de servicios innecesarios o mal configurados.

La opción 10 debe concretarse en un servicio, una debilidad y un resultado observable antes de solicitar aprobación. Para SSH, acuerden un número pequeño y explícito de intentos con una cuenta ficticia. Para sesiones, ARP o tráfico sin cifrar, utilicen exclusivamente equipos y datos del escenario aprobado.

## 2. Preparación previa

1. Seleccionen un segmento representativo de **La Vaca Lola** o del **ISP**. Indiquen qué servicio cumple en el proyecto; no es necesario reproducir la red completa.
2. Preparen en PNetLab un equipo de reconocimiento, un objetivo deliberadamente vulnerable y al menos **dos servicios adicionales identificables**, de forma que el reconocimiento permita comparar opciones. Los servicios adicionales pueden estar en el mismo servidor o en otros nodos; todos deben pertenecer al alcance autorizado.
3. Para ataques web, utilicen una aplicación educativa o una aplicación propia de prueba con datos ficticios. Para las demás opciones, preparen un servicio de laboratorio acorde con el ataque elegido.
4. Dibujen la topología y registren los activos permitidos, el servicio objetivo, la vulnerabilidad prevista, las técnicas, los límites y los criterios para detener la prueba. Soliciten la aprobación de la persona docente antes de ejecutarla.
5. Comprueben el aislamiento del laboratorio y documenten el estado inicial. Guarden una instantánea y preparen la mitigación y su reversión.
6. Definan una **operación legítima de control**: una acción autorizada que debe seguir funcionando después del cambio, como acceder con una cuenta válida, consultar un registro DNS permitido o abrir un archivo autorizado.
7. Ensayen la secuencia completa. Si la mitigación tarda más de lo disponible en clase, tengan preparados el parche o la configuración para aplicarlos durante la demostración, y expliquen el cambio efectuado.

## 3. Demostración ante el grupo

Los tiempos son orientativos y suman 25 minutos por equipo.

### Paso 1. Mostrar el escenario en PNetLab — 3 minutos

Presenten la topología, el proyecto elegido, los nodos y sus funciones. Señalen el equipo de reconocimiento, el objetivo y los servicios adicionales. Expliquen cómo se mantiene aislado el laboratorio y cuáles son los límites aprobados.

### Paso 2. Reconocer la red — 4 minutos

Utilicen una herramienta para identificar los activos y servicios **solo dentro de los objetivos autorizados**. Expliquen qué se buscó y qué resultados se obtuvieron.

Alternativas:

| Herramienta | Uso en la actividad | Consideración |
|---|---|---|
| **Nmap** | Identificar equipos y servicios dentro del alcance aprobado | Limitar objetivos, puertos y opciones a lo autorizado |
| **Zenmap**, si está disponible | Ejecutar y visualizar resultados de Nmap mediante una interfaz gráfica | Usa el motor de Nmap; requiere los mismos límites |
| **Netdiscover** | Identificar equipos mediante ARP en la red local | Su alcance se limita al segmento local; no identifica por sí solo todos los servicios |
| **Wireshark** | Observar tráfico generado por los nodos de prueba | Complementa el reconocimiento; una captura pasiva no descubre necesariamente todos los activos ni puertos |

Pueden usar otra herramienta previa aprobación docente. Registren los servicios encontrados sin extender el reconocimiento a redes o dispositivos ajenos.

### Paso 3. Seleccionar el objetivo — 2 minutos

Entre los activos identificados, seleccionen el que corresponda a la opción asignada. Expliquen:

- Qué activo y servicio eligieron y cuál es su función en el proyecto.
- Qué evidencia del reconocimiento justifica la selección.
- Qué amenaza, vulnerabilidad e impacto esperan demostrar.
- Por qué los otros servicios no serán objeto del ataque.

### Paso 4. Realizar el ataque controlado — 3 minutos

Ejecuten una prueba acotada contra el objetivo y los datos ficticios aprobados. Expliquen qué condición se busca comprobar, sin ampliar el alcance ni repetir intentos innecesarios.

### Paso 5. Mostrar el resultado inicial — 2 minutos

Presenten la evidencia observable: respuesta del servicio, acceso permitido indebidamente, registro o captura de laboratorio, según corresponda. Indiquen qué ocurrió y por qué representa un riesgo. Si la prueba inicial no muestra la vulnerabilidad, no afirmen que tuvo éxito: deténganse, documenten el resultado y soliciten orientación docente.

### Paso 6. Aplicar la mitigación — 4 minutos

Expliquen y apliquen un control pertinente para la causa identificada. Según el caso, puede ser un parche, un cambio de configuración, autorización por recurso, código seguro, protección de sesiones, cifrado, segmentación o una regla de firewall. Registren el cambio y su posible efecto en el servicio.

Un firewall puede reducir la exposición, pero no sustituye necesariamente la corrección de un defecto en el código o la configuración. Justifiquen el alcance y las limitaciones de la solución.

### Paso 7. Reintentar y verificar — 5 minutos

1. Repitan la **misma prueba**, desde el mismo origen, contra el mismo objetivo y con los mismos datos, salvo los cambios necesarios para la mitigación. Comparen el resultado con la evidencia inicial.
2. Ejecuten la operación legítima de control definida en la preparación. Comprueben que el servicio autorizado sigue funcionando.
3. Expliquen si el intento fue bloqueado, si la operación legítima funcionó y qué limitaciones permanecen. Si cualquiera de las pruebas falla, registren el resultado y propongan una corrección: no lo presenten como una mitigación exitosa.

Que un intento concreto falle **no demuestra ausencia de todas las vulnerabilidades**. La conclusión debe limitarse a lo probado.

### Paso 8. Celebrar y cerrar — 2 minutos

Reconozcan el trabajo del equipo y compartan un aprendizaje. Si la mitigación no funcionó, celebren la identificación honesta del problema y expliquen el siguiente paso. Finalmente, restauren o apaguen el escenario conforme a las indicaciones docentes.

## Evidencia del equipo

Presenten ante el grupo y conserven en el expediente del proyecto integrador una bitácora breve, sin secretos ni datos reales:

1. Proyecto, topología, alcance autorizado y roles.
2. Activos y servicios reconocidos, incluidos los adicionales.
3. Justificación de la selección del objetivo y del riesgo.
4. Prueba y resultado inicial, con evidencia visual o registros pertinentes.
5. Mitigación aplicada y razón de su elección.
6. Resultado del reintento y de la operación legítima de control.
7. Limitaciones, conclusiones, responsable de seguimiento y procedimiento de recuperación.

La persona docente indicará el medio de entrega si requiere recopilar la bitácora. No incluyan credenciales, tokens ni tráfico de personas ajenas.

## Evaluación y retroalimentación

La persona docente utilizará la [guía de observación de la tarea](./A4.3-Guia-Observacion-Reconocimiento-Ataque-Mitigacion.md) para valorar el desempeño y proporcionar retroalimentación. La demostración, la bitácora y las respuestas del equipo permiten valorar los indicadores A–F en la medida en que se observen.

## Referencias

- Tecnológico Nacional de México. (2016). [Programa de Administración de redes, SCA-1002](../Administracion%20de%20Redes.txt).
- Nmap Project. (s. f.). *Nmap Reference Guide*. https://nmap.org/book/man.html
- OWASP Foundation. (s. f.). *Web Security Testing Guide*. https://owasp.org/www-project-web-security-testing-guide/
