# Software para gestión de redes

El software de gestión de redes permite observar el estado de la infraestructura,
administrar dispositivos y configuraciones, analizar el tráfico y responder a
incidentes. Esta clasificación se relaciona con FCAPS y con los temas de
configuración, fallas, contabilidad, desempeño y seguridad del programa oficial
de Administración de Redes.

Los ejemplos son representativos, no una lista exhaustiva. La disponibilidad de
funciones, el modelo de licencia y las ediciones pueden cambiar; conviene
verificar las condiciones vigentes antes de instalar o seleccionar una
herramienta.

## Software de código abierto

| Categoría | Función en la administración de redes | Ejemplos |
|---|---|---|
| Monitoreo y gestión de fallas (NMS) | Supervisa disponibilidad, alertas y métricas de dispositivos y servicios. | Zabbix, LibreNMS, Icinga, Nagios Core |
| Gestión de configuración y automatización | Mantiene inventarios, respaldos de configuraciones y automatiza cambios. | Ansible Community, Oxidized, RANCID |
| Desempeño, telemetría y visualización | Recopila métricas y facilita el análisis de tendencias y capacidad. | Prometheus y Grafana OSS |
| Análisis de tráfico y contabilidad | Examina flujos y uso de ancho de banda para apoyar la planificación de capacidad. | pmacct, ntopng Community |
| Inventario e IPAM | Documenta equipos, direcciones IP, subredes y conexiones. | NetBox, phpIPAM |
| Registros y seguridad | Centraliza eventos para búsqueda, auditoría y detección de actividad sospechosa. | Wazuh, Security Onion |

## Software en la nube / SaaS

| Categoría | Función en la administración de redes | Ejemplos |
|---|---|---|
| Monitoreo y disponibilidad remota | Verifica estado de endpoints, servicios web, latencia y alertas desde internet. | UptimeRobot, StatusCake, Better Uptime |
| Monitoreo de infraestructura en tiempo real | Recolecta métricas de CPU, memoria, red y servicios en un servicio gestionado. | Netdata Cloud, Datadog, New Relic |
| Observabilidad y trazas | Analiza rendimiento, errores, trazas y eventos distribuidos. | Datadog, Splunk Cloud, Grafana Cloud |
| Seguridad operativa y SIEM | Centraliza alertas, registro de eventos y seguridad en entorno nativo de nube o híbrido. | Datadog Security Monitoring, Splunk Cloud, Elastic Security |
| Gestión de red inteligente y SDN | Proporciona automatización y visión del estado del campus, edge o WAN desde servicio administrado. | Meraki Dashboard, Aruba Central, Juniper Mist |

Estas soluciones suelen incluir planes gratuitos, freemium o comerciales. Su utilidad depende de si la infraestructura es local, híbrida o en nube, así como de la cantidad de dispositivos, alertas y métricas que se requieren manejar.

## Software propietario

| Categoría | Función en la administración de redes | Ejemplos |
|---|---|---|
| Monitoreo y gestión de fallas (NMS) | Supervisa infraestructura y servicios, genera alertas e informes. | PRTG Network Monitor, SolarWinds Network Performance Monitor, ManageEngine OpManager |
| Gestión de configuración | Controla cambios, respaldos y cumplimiento de configuraciones de red. | SolarWinds Network Configuration Manager, ManageEngine Network Configuration Manager, Cisco Catalyst Center |
| Análisis de desempeño y tráfico | Analiza flujos, utilización y comportamiento del tráfico para identificar problemas y tendencias. | SolarWinds NetFlow Traffic Analyzer, ManageEngine NetFlow Analyzer |
| Inventario e IPAM | Administra activos, direcciones IP y espacios de direccionamiento. | Infoblox NIOS, SolarWinds IPAM, ManageEngine OpUtils |
| Registros y seguridad | Consolida eventos, facilita auditorías y apoya la investigación de incidentes. | Splunk Enterprise, FortiAnalyzer, ManageEngine EventLog Analyzer |
| Gestión de servicios de TI (ITSM/ITOM) | Organiza solicitudes, incidentes, problemas y cambios vinculados con la operación de red. | ServiceNow ITSM/ITOM, ManageEngine ServiceDesk Plus |

## Criterios para elegir una herramienta en el curso

- Relacionar su función con una o más áreas de FCAPS y con la evidencia que se
  desea obtener.
- Comprobar qué protocolos e interfaces soporta, por ejemplo SNMP, syslog,
  NetFlow/IPFIX o API, según el objetivo de la práctica.
- Considerar requisitos de instalación, recursos, permisos, soporte y
  restricciones de licencia.
- Distinguir entre código abierto, software propietario gratuito y servicios
  comerciales. Algunas soluciones ofrecen ediciones comunitarias y comerciales;
  ntopng y PRTG, por ejemplo, tienen modalidades con alcances y licencias
  distintos.
- En las prácticas, emplear una herramienta por objetivo (por ejemplo,
  monitoreo de fallas o análisis de tráfico) y justificar qué métricas o eventos
  permiten evaluar.

## Referencias

1. Tecnológico Nacional de México. (2016). *Administración de Redes (SCA-1002):
   Programa de estudio*. Temas 1 y 3.
2. Zabbix. *Zabbix documentation*. https://www.zabbix.com/documentation/
3. Ansible. *Ansible documentation*. https://docs.ansible.com/
4. NetBox Labs. *NetBox documentation*. https://docs.netbox.dev/
5. Cisco. *Cisco Catalyst Center*. https://www.cisco.com/site/us/en/products/networking/catalyst-center/index.html
