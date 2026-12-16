# Ejemplo: identificación y priorización de riesgos y amenazas

## Propósito

Este ejemplo muestra cómo analizar riesgos de seguridad en una red pequeña, asignar una prioridad y seleccionar controles preventivos, detectivos y correctivos. Los datos son ficticios y el análisis se realiza sin ejecutar ataques ni escaneos contra redes externas.

## 1. Contexto y alcance

La organización ficticia **Centro de Capacitación Horizonte** cuenta con:

- Una conexión a Internet.
- Un router con funciones de firewall.
- Un switch administrable.
- Un servidor Linux que ofrece una aplicación web interna y almacenamiento de documentos.
- Ocho computadoras del personal.
- Una red inalámbrica para visitantes.
- Dos personas responsables de la administración de la red.

El análisis cubre el router, el switch, el servidor, las cuentas administrativas, los documentos institucionales y la disponibilidad de los servicios durante el horario de atención.

### Topología simplificada

```mermaid
flowchart LR
    I[Internet] --> R[Router y firewall]
    R --> S[Switch administrable]
    S --> SV[Servidor Linux]
    S --> PC[Computadoras del personal]
    R --> W[Red inalámbrica de visitantes]
```

## 2. Identificación de activos

| ID | Activo | Propiedad relevante | Consecuencia de pérdida o compromiso |
|---|---|---|---|
| A1 | Servidor Linux | Disponibilidad e integridad | Interrupción de la aplicación y pérdida de documentos |
| A2 | Documentos institucionales | Confidencialidad e integridad | Divulgación o modificación no autorizada |
| A3 | Router y reglas de firewall | Disponibilidad y confidencialidad | Exposición de servicios o interrupción de la conexión |
| A4 | Cuentas administrativas | Confidencialidad e integridad | Cambios no autorizados en servidores y dispositivos |
| A5 | Respaldos | Disponibilidad e integridad | Imposibilidad de recuperar información después de un incidente |
| A6 | Red inalámbrica de visitantes | Segmentación y disponibilidad | Acceso indebido a recursos internos o consumo excesivo |

## 3. Identificación de amenazas y vulnerabilidades

En cada caso se distingue la amenaza de la debilidad que podría permitirla.

| ID | Amenaza | Vulnerabilidad relacionada | Activo afectado |
|---|---|---|---|
| R1 | Uso de una contraseña administrativa débil o reutilizada | No existe autenticación multifactor ni revisión periódica de credenciales | A4, A1, A3 |
| R2 | Exposición de un servicio innecesario a Internet | Regla de firewall demasiado amplia y falta de inventario de servicios | A1, A3 |
| R3 | Modificación accidental o maliciosa de documentos | Permisos excesivos y ausencia de verificación de integridad | A2 |
| R4 | Pérdida de información por falla del disco o ransomware | Respaldos sin prueba de restauración y sin copia aislada | A1, A2, A5 |
| R5 | Acceso de visitantes a recursos internos | Segmentación inalámbrica incorrecta | A6, A1, A2 |
| R6 | Interrupción por pérdida de energía | Servidor y dispositivos de red sin protección eléctrica suficiente | A1, A3, A5 |

## 4. Escala de valoración

Se utiliza una escala de 1 a 5:

- **Probabilidad:** 1 = improbable; 5 = muy probable.
- **Impacto:** 1 = menor; 5 = crítico para la operación o la información.
- **Riesgo:** `Probabilidad × Impacto`.

| Puntaje | Nivel | Interpretación |
|---:|---|---|
| 1–4 | Bajo | Mantener controles básicos y revisar periódicamente |
| 5–9 | Medio | Planificar una mejora y asignar responsable |
| 10–16 | Alto | Atender con prioridad y establecer fecha de tratamiento |
| 17–25 | Crítico | Actuar de inmediato o suspender la exposición |

## 5. Matriz de riesgos iniciales

| ID | Amenaza y vulnerabilidad | Probabilidad | Impacto | Riesgo inicial | Nivel | Justificación breve |
|---|---|---:|---:|---:|---|---|
| R1 | Credencial administrativa débil o reutilizada | 4 | 5 | 20 | Crítico | Una cuenta comprometida permitiría modificar varios activos |
| R2 | Servicio innecesario expuesto a Internet | 3 | 5 | 15 | Alto | Puede facilitar acceso no autorizado al servidor |
| R3 | Modificación no autorizada de documentos | 3 | 4 | 12 | Alto | Afectaría la integridad y la confianza en la información |
| R4 | Pérdida de información y respaldos no recuperables | 3 | 5 | 15 | Alto | La recuperación no está comprobada |
| R5 | Visitantes con acceso a la red interna | 3 | 4 | 12 | Alto | Un dispositivo no administrado podría alcanzar recursos internos |
| R6 | Pérdida de energía | 2 | 4 | 8 | Medio | La interrupción es posible, aunque no frecuente |

### Interpretación

El riesgo R1 se atiende primero porque combina una probabilidad alta con un impacto crítico y puede comprometer otros controles. R2 y R4 tienen el mismo puntaje, pero la decisión de prioridad debe considerar la exposición actual, la facilidad de corrección y las obligaciones de recuperación. El puntaje orienta la decisión; no la sustituye.

## 6. Plan de tratamiento

| ID | Tratamiento | Control preventivo | Control detectivo | Control correctivo | Responsable | Evidencia |
|---|---|---|---|---|---|---|
| R1 | Mitigar | Cuenta individual, contraseña robusta, mínimo privilegio y segundo factor cuando sea posible | Revisión de cuentas y registros de autenticación | Revocar credencial, rotar secretos y revisar cambios | Responsable de sistemas | Lista de cuentas, configuración y registro de revisión |
| R2 | Mitigar o evitar | Cerrar el servicio innecesario y restringir reglas por origen, destino y puerto | Inventario periódico de puertos y revisión de logs | Revertir la regla y actualizar el inventario | Responsable de red | Respaldo de reglas y prueba autorizada |
| R3 | Mitigar | Permisos por grupos y separación entre lectura y escritura | Hash de archivos críticos y auditoría de cambios | Restaurar versión válida y retirar permisos indebidos | Responsable de sistemas | Permisos, huellas y registro de restauración |
| R4 | Mitigar | Copias con retención y una copia aislada o fuera de línea | Alertas de tareas de respaldo y revisión de capacidad | Restauración probada y procedimiento de continuidad | Responsable de continuidad | Reporte de restauración y bitácora |
| R5 | Mitigar | VLAN o red inalámbrica separada y reglas que impidan el acceso interno | Pruebas desde una red de visitante y revisión de asociaciones | Deshabilitar temporalmente el SSID o corregir la segmentación | Responsable de red | Diagrama, reglas y resultados de pruebas |
| R6 | Mitigar | UPS, apagado controlado y mantenimiento eléctrico | Monitoreo de energía y revisión de eventos | Restaurar servicios desde un estado consistente | Administración de infraestructura | Registro de prueba y procedimiento de recuperación |

## 7. Verificación autorizada de un control

Para validar R5 se realiza una prueba no invasiva en el laboratorio:

1. Conectar un equipo de prueba a la red de visitantes.
2. Comprobar que obtiene una dirección del segmento de visitantes.
3. Intentar acceder únicamente a un servicio de prueba autorizado de la red interna.
4. Confirmar que la conexión es rechazada.
5. Confirmar que el acceso permitido a Internet continúa funcionando.
6. Registrar fecha, equipo, regla evaluada y resultado.

No se deben realizar intentos de acceso a datos reales, ataques de fuerza bruta ni escaneos de redes externas. La prueba debe comprobar el control, no explotar la vulnerabilidad.

## 8. Riesgo residual

Después de aplicar los controles, el equipo revalora los riesgos:

| ID | Cambio principal | Probabilidad residual | Impacto residual | Riesgo residual | Nivel |
|---|---|---:|---:|---:|---|
| R1 | Cuenta individual, mínimo privilegio y revisión de accesos | 2 | 5 | 10 | Alto |
| R2 | Servicio cerrado y reglas restringidas | 1 | 5 | 5 | Medio |
| R3 | Permisos por grupo, auditoría y huellas | 2 | 4 | 8 | Medio |
| R4 | Respaldo aislado y restauración trimestral | 2 | 5 | 10 | Alto |
| R5 | Segmentación y prueba periódica de aislamiento | 1 | 4 | 4 | Bajo |
| R6 | UPS y procedimiento de apagado controlado | 1 | 4 | 4 | Bajo |

R1 y R4 permanecen altos porque un compromiso de cuenta privilegiada o una pérdida de información todavía tendría consecuencias importantes. La organización debe decidir si aplica controles adicionales, acepta temporalmente el riesgo con autorización formal o modifica el alcance del servicio.

## 9. Decisión y seguimiento

La decisión inicial es:

1. Atender R1 y R2 durante la primera semana.
2. Probar la restauración de respaldos de R4 antes de declarar que el riesgo está controlado.
3. Validar R5 después de cada cambio de configuración inalámbrica.
4. Revisar la matriz mensualmente y después de cualquier incidente o cambio relevante.
5. Registrar la persona responsable, la fecha compromiso y la evidencia de cierre.

## Conclusión

El análisis permitió pasar de una lista general de amenazas a decisiones concretas. La relación entre activo, amenaza, vulnerabilidad, impacto y control hace posible justificar prioridades. Además, la comparación entre riesgo inicial y residual muestra que la seguridad es un proceso continuo: los controles reducen el riesgo, pero no lo eliminan por completo.

## Preguntas para discusión

1. ¿Por qué R1 tiene prioridad sobre R6 aunque ambos afecten la operación?
2. ¿Qué evidencia demostraría que el respaldo de R4 realmente puede recuperarse?
3. ¿Qué riesgo adicional aparecería si se aplicara una regla de firewall demasiado restrictiva?
4. ¿Cuándo sería razonable aceptar un riesgo residual y quién debería autorizarlo?
