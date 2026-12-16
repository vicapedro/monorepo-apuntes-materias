# Práctica 4.6: Fundamentos de Wazuh e integración con el proyecto integrador

## Objetivo

Conocer los componentes fundamentales de Wazuh y utilizar un agente para recopilar eventos de seguridad de un activo del proyecto integrador, generar una alerta controlada y analizarla desde el panel de monitoreo. La práctica permitirá relacionar la detección de eventos con la gestión de seguridad de **La Vaca Lola** o del **ISP**.

**Duración estimada:** 3 horas

## Competencias a desarrollar

- Aplica mecanismos de seguridad para proporcionar niveles de confiabilidad en una red.
- Integra monitoreo, registros y alertas en una arquitectura de red.
- Analiza evidencias para distinguir un evento normal de una condición que requiere atención.
- Documenta decisiones técnicas, limitaciones y acciones de respuesta.

## Introducción

Wazuh es una plataforma de seguridad de código abierto que permite recopilar y analizar eventos mediante un servidor de gestión y agentes instalados en los sistemas que se desean observar. Su arquitectura puede incluir:

- **Wazuh agent:** componente instalado en un endpoint o servidor para recopilar información local.
- **Wazuh server o manager:** recibe los datos, aplica reglas y genera alertas.
- **Wazuh indexer:** almacena y permite consultar los eventos procesados.
- **Wazuh dashboard:** interfaz web para visualizar alertas, inventario y resultados de monitoreo.

En un proyecto de administración de redes, Wazuh puede complementar el monitoreo de disponibilidad y desempeño. No reemplaza un sistema de gestión de red, un firewall, un procedimiento de respuesta a incidentes ni una política de seguridad. Su función en esta práctica es aportar visibilidad sobre eventos de los endpoints y servicios.

El equipo trabajará con un escenario aislado y datos ficticios. La alerta se generará mediante una acción segura en un archivo de prueba o mediante un evento preparado por la persona docente. No se ejecutará malware ni se realizarán ataques.

## Equipo de protección e higiene

- Trabaja únicamente con máquinas virtuales, simuladores o equipos propios autorizados.
- Utiliza nombres de usuario, direcciones IP y archivos de prueba, nunca datos reales.
- No instales agentes en computadoras institucionales, de clientes o de terceras personas sin autorización explícita.
- No expongas el dashboard a Internet. Utiliza una red de laboratorio aislada o acceso local controlado.
- No ejecutes malware, exploits, ataques de fuerza bruta ni escaneos contra redes externas.
- Conserva una instantánea o respaldo antes de instalar componentes.
- Protege las credenciales del dashboard y no las incluyas en capturas o reportes.
- Si una instalación consume demasiados recursos o afecta otros servicios, detén el procedimiento y utiliza el escenario preparado por la persona docente.

## Material y equipo necesario

### Opción recomendada: laboratorio virtual

- Una máquina virtual para Wazuh all-in-one, con recursos definidos según la documentación oficial vigente.
- Una máquina virtual Linux para instalar el agente.
- Red interna o red host-only entre las máquinas.
- Acceso de administración a las máquinas del laboratorio.
- Navegador web para acceder al dashboard.
- Instantáneas de las máquinas virtuales.

Como referencia para el despliegue rápido en un solo equipo, la documentación oficial vigente indica para 1 a 25 agentes aproximadamente 4 vCPU, 8 GiB de RAM y 50 GB de almacenamiento para 90 días de alertas indexadas. Estos valores son orientativos; el consumo real depende de los módulos habilitados, la frecuencia de eventos y el tiempo de retención. Si el equipo no dispone de estos recursos, debe utilizar la alternativa preparada por la persona docente y documentar la limitación.

### Alternativas

- Un nodo Linux en VirtualBox, VMware, GNS3 o PNetLab.
- Un agente instalado en un servidor de pruebas del proyecto, siempre que sea propio y esté autorizado.
- Un escenario preparado por la persona docente con el manager, dashboard y datos de ejemplo.
- Demostración guiada del dashboard si el equipo no dispone de recursos para instalar el stack completo.

### Herramientas de apoyo

- Wazuh con la versión indicada en la documentación oficial consultada.
- Cliente SSH o consola local.
- Herramientas del sistema para revisar logs y estado de servicios.
- Diagrama de la topología del proyecto integrador.
- Hoja de registro o plantilla de bitácora.

## Arquitectura mínima de la práctica

```mermaid
flowchart LR
    P[Proyecto integrador]
    P --> A[Activo de prueba<br/>Servidor o endpoint]
    A --> AG[Wazuh agent]
    AG -->|Eventos autorizados| WS[Wazuh server]
    WS --> WI[Wazuh indexer]
    WI --> WD[Wazuh dashboard]
    WS --> NOC[NOC del proyecto]
```

El equipo debe identificar el segmento y el activo que observará. No es necesario instalar agentes en todos los dispositivos del proyecto.

## Instrucciones

### 1. Seleccionar el escenario del proyecto

Elige una de las siguientes rutas:

#### Ruta A: La Vaca Lola

Integra Wazuh en un servidor de una planta, del corporativo o de un servicio central. Ejemplos:

- Servidor de archivos o aplicación administrativa.
- Servidor DNS, DHCP o web de la red corporativa.
- Endpoint de administración de una planta de laboratorio.

El análisis debe explicar cómo una alerta podría ser recibida por el NOC y relacionada con la seguridad de una planta, una región o el corporativo. No se deben conectar equipos de producción reales.

#### Ruta B: ISP

Integra Wazuh en un servidor del NOC, de servicios o de gestión. Ejemplos:

- Servidor de autenticación o administración.
- Servidor DNS, DHCP o web.
- Equipo de soporte que atiende la infraestructura del ISP.

El análisis debe explicar cómo una alerta podría relacionarse con un cliente, un segmento de acceso, un enlace o un servicio del ISP. No se deben instalar agentes en equipos de clientes reales.

### 2. Documentar la línea base

Antes de instalar o configurar, registra en una tabla:

| Elemento | Descripción |
|---|---|
| Proyecto elegido | La Vaca Lola o ISP |
| Zona o segmento | Corporativo, planta, NOC, servicios u otro |
| Activo de prueba | Nombre ficticio y función |
| Sistema operativo | Distribución y versión |
| Dirección de laboratorio | Dirección privada o nombre interno |
| Servicio observado | SSH, web, DNS, archivos u otro |
| Riesgo relacionado | Amenaza y vulnerabilidad que se desean observar |
| Responsable | Rol del equipo encargado de atender la alerta |

No incluyas direcciones públicas, credenciales ni datos de clientes.

### 3. Preparar la infraestructura de laboratorio

1. Crea una red aislada entre el manager y el agente.
2. Instala Wazuh mediante el procedimiento oficial vigente o inicia la máquina virtual preparada.
3. Verifica que el dashboard sea accesible únicamente desde la red de laboratorio.
4. Comprueba que los servicios principales de Wazuh estén activos.
5. Crea o utiliza una cuenta de laboratorio con permisos limitados.
6. Registra la versión de Wazuh y la fecha de consulta de la documentación.

Si el hardware disponible no permite ejecutar el stack completo, utiliza una demostración preparada y documenta qué componentes fueron simulados.

### 4. Registrar el activo con un agente

1. Desde el dashboard o el procedimiento oficial, genera la información de registro del agente.
2. Instala el agente en la máquina virtual o endpoint de prueba.
3. Configura únicamente la comunicación necesaria con el Wazuh server.
4. Inicia el agente y confirma que aparece como conectado.
5. Identifica el agente por un nombre ficticio, por ejemplo `lola-servidor-web-lab` o `isp-noc-linux-lab`.
6. Comprueba que el agente reporte información básica del sistema.

No reutilices claves de registro entre equipos ni publiques la clave asignada al agente.

### 5. Configurar una fuente de información segura

Selecciona al menos una capacidad básica:

- Recolección de eventos del sistema.
- Monitoreo de un archivo de prueba.
- Inventario del sistema.
- Revisión de configuración o vulnerabilidades, si el entorno y la versión lo permiten.

Para el monitoreo de integridad, utiliza un archivo de laboratorio que no contenga información personal ni credenciales. Documenta qué cambio debería generar una alerta y qué resultado esperas observar.

### 6. Generar un evento controlado

Elige una de estas opciones:

#### Opción A: modificación de un archivo de prueba

1. Crea un archivo ficticio de configuración, sin secretos.
2. Inclúyelo en la ruta o configuración de monitoreo de integridad.
3. Espera la primera sincronización o línea base.
4. Modifica una línea no sensible del archivo.
5. Consulta el dashboard y localiza la alerta correspondiente.
6. Registra hora, agente, archivo de prueba, regla o nivel de alerta y resultado.

#### Opción B: evento de autenticación controlado

1. Utiliza una cuenta de laboratorio.
2. Realiza, como máximo, los intentos fallidos permitidos por el escenario preparado.
3. Detén inmediatamente los intentos.
4. Revisa si el evento fue recopilado y qué información muestra.
5. No intentes adivinar contraseñas ni uses cuentas reales.

#### Opción C: evento preparado

Utiliza una alerta o conjunto de logs proporcionado por la persona docente. Explica qué activo, amenaza, vulnerabilidad e impacto representa.

### 7. Analizar la alerta

Para la alerta seleccionada, registra:

- Fecha y hora del evento.
- Agente y activo involucrado.
- Fuente o tipo de evento.
- Regla, nivel o clasificación mostrada por Wazuh.
- Propiedad CIA relacionada.
- Amenaza y vulnerabilidad.
- Posible impacto.
- Evidencia que permite distinguir un evento normal de uno sospechoso.
- Acción inicial que debería realizar el NOC.

No se debe afirmar que existe un incidente confirmado únicamente porque Wazuh generó una alerta. La alerta requiere validación, contexto y correlación con otros datos.

### 8. Integrar la alerta al proyecto

Actualiza el diseño del proyecto con una propuesta de operación:

| Elemento | Decisión del equipo |
|---|---|
| Activo monitoreado | |
| Alertas prioritarias | |
| Persona o rol que recibe la alerta | |
| Tiempo objetivo de revisión | |
| Acción de contención permitida | |
| Evidencia que se conservará | |
| Relación con firewall, logs, tickets o monitoreo existente | |
| Limitación de Wazuh en este escenario | |

Para **La Vaca Lola**, relaciona la alerta con el NOC, la región o la planta seleccionada. Para el **ISP**, relaciónala con el NOC, el servidor de servicios o el segmento de acceso seleccionado.

### 9. Simular una respuesta inicial

Sin ejecutar acciones destructivas, redacta o representa el flujo de atención:

1. Recepción y clasificación de la alerta.
2. Validación con el responsable del activo.
3. Contención reversible, si fuera necesaria.
4. Recolección y conservación de evidencia.
5. Escalamiento mediante ticket.
6. Recuperación o cierre justificado.
7. Acción preventiva para reducir la repetición.

La respuesta debe indicar qué acción requiere autorización y qué acción puede realizar el NOC de acuerdo con la política del proyecto.

### 10. Cerrar el laboratorio

1. Guarda una instantánea o respaldo de la configuración académica.
2. Revierte cambios temporales si la persona docente lo solicita.
3. Desconecta el agente o apaga las máquinas de laboratorio si no se utilizarán nuevamente.
4. Elimina datos de prueba que contengan información innecesaria.
5. Verifica que no queden credenciales expuestas en capturas, comandos o archivos compartidos.

## Evidencias esperadas

La evidencia se integra al expediente del proyecto integrador:

1. Diagrama actualizado con Wazuh server, agente y dashboard.
2. Tabla de línea base del activo monitoreado.
3. Registro de instalación o escenario preparado.
4. Confirmación del agente conectado, sin mostrar claves.
5. Evidencia de una alerta controlada.
6. Análisis de la alerta y relación con CIA.
7. Flujo de atención y escalamiento para el NOC.
8. Limitaciones, decisiones y propuesta de mejora.

Las capturas deben ocultar nombres reales, direcciones públicas, credenciales, tokens y cualquier dato de clientes. Si el proyecto se entrega mediante un documento, las evidencias deben incorporarse al apartado de seguridad y monitoreo, no como un archivo aislado sin contexto.

## Criterios de evaluación sugeridos

Lista de cotejo:

- [ ] Identifica correctamente los componentes de Wazuh.
- [ ] Integra el agente en un activo autorizado y aislado.
- [ ] Documenta la línea base sin exponer información sensible.
- [ ] Genera o interpreta un evento controlado.
- [ ] Relaciona la alerta con una amenaza, vulnerabilidad e impacto.
- [ ] Distingue alerta, evento e incidente.
- [ ] Define un flujo de atención y escalamiento.
- [ ] Vincula Wazuh con el NOC y las funciones de seguridad del proyecto.
- [ ] Incluye limitaciones y una acción preventiva.
- [ ] Revierte o cierra correctamente el laboratorio.

## Preguntas de reflexión y verificación

1. ¿Qué función cumple cada componente de Wazuh en el flujo de un evento?
2. ¿Qué diferencia existe entre recopilar un log y demostrar que ocurrió un incidente?
3. ¿Qué propiedad o propiedades CIA se relacionan con la alerta generada?
4. ¿Qué dato adicional necesitaría el NOC para decidir si debe escalar la alerta?
5. ¿Qué riesgo se introduce si el dashboard se publica directamente en Internet?
6. ¿Qué controles de Wazuh complementan, pero no sustituyen, al firewall y al sistema de tickets?
7. ¿Qué recursos de cómputo, almacenamiento y personal requiere mantener esta solución?
8. ¿Cómo cambiaría la prioridad de la alerta entre una planta de La Vaca Lola y un servidor de autenticación del ISP?

## Notas

- La instalación debe seguir la documentación oficial de Wazuh correspondiente a la versión utilizada; las pantallas, nombres de paquetes y requisitos pueden cambiar.
- La práctica puede realizarse con una máquina virtual todo-en-uno y un agente adicional, o con una demostración preparada.
- Wazuh debe observar sistemas autorizados y eventos sintéticos o de laboratorio.
- La plataforma no constituye por sí misma una respuesta automática. Las acciones de bloqueo, aislamiento o cambio de configuración requieren una política y autorización.
- El resultado debe incorporarse al proyecto elegido: [La Vaca Lola](../../1.%20Funciones%20de%20la%20administración%20de%20redes/Actividades/Proyecto_Integrador_La_Vaca_Lola_FCAPS.md) o [ISP](../../1.%20Funciones%20de%20la%20administración%20de%20redes/Actividades/Proyecto_Integrador_ISP_FCAPS.md).

## Referencias

1. Wazuh. (s. f.). *Wazuh documentation: Quickstart*. https://documentation.wazuh.com/current/quickstart.html
2. Wazuh. (s. f.). *Wazuh documentation: User manual*. https://documentation.wazuh.com/current/user-manual/index.html
3. National Institute of Standards and Technology. (2012). *Computer Security Incident Handling Guide (SP 800-61 Rev. 2)*. https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final
4. National Institute of Standards and Technology. (2018). *Framework for Improving Critical Infrastructure Cybersecurity, Version 1.1*. https://www.nist.gov/cyberframework
