# Práctica 2.8.a: Análisis de encabezados y configuración de un cliente de correo

## Objetivo

Analizar encabezados de mensajes de correo para reconstruir, con las limitaciones correspondientes, su ruta de entrega y mecanismos de autenticación; reconocer los tipos MIME; y configurar un cliente de escritorio con los parámetros autorizados por el proveedor institucional.

**Duración estimada:** 2 horas

## Competencias a desarrollar

- Instala, configura y administra diferentes servicios de red para satisfacer las necesidades específicas de las organizaciones.
- Interpreta encabezados de mensajes relacionados con SMTP, MIME, autenticación y notificaciones de entrega.
- Configura y verifica un cliente de correo con los parámetros de conexión y seguridad documentados por el proveedor.
- Comunica resultados técnicos protegiendo la privacidad de las cuentas y los mensajes.

## Introducción

Un mensaje de correo contiene encabezados y un cuerpo. Los encabezados aportan metadatos sobre el remitente, el destinatario, el formato y el procesamiento del mensaje. Cada servidor que recibe un correo puede agregar un campo `Received`; por lo general, la ruta se reconstruye desde la entrada más antigua (abajo) hasta la más reciente (arriba). Sin embargo, los encabezados anteriores al primer servidor de confianza pueden falsificarse, por lo que no se deben interpretar como prueba absoluta del origen.

Los encabezados `Received-SPF` y `Authentication-Results` pueden mostrar resultados de comprobaciones SPF, DKIM o DMARC. Algunos campos `Received` también registran si una conexión entre servidores utilizó TLS. Estos datos describen comprobaciones o saltos específicos: no demuestran por sí solos que el mensaje sea legítimo ni que todo su recorrido haya estado cifrado.

MIME permite indicar el tipo de contenido (`Content-Type`), codificarlo para su transporte y organizar partes o archivos adjuntos. Para identificar una respuesta se pueden revisar `In-Reply-To` y `References`; para un reenvío ordinario no hay un encabezado universal, y las marcas `Fwd:` o `FW:` del asunto no bastan para confirmarlo. Los campos `Resent-*` se usan en ciertos casos de reenvío o reenvío administrativo, pero no aparecen en todos los mensajes reenviados.

## Equipo de protección e higiene

- Utiliza únicamente tu cuenta institucional y mensajes de prueba sin información sensible.
- No compartas contraseñas, códigos MFA, tokens, cookies ni capturas que los muestren.
- Antes de entregar capturas o extractos, oculta direcciones personales, direcciones IP privadas, identificadores de mensaje y cualquier información institucional que el docente indique mantener confidencial.
- No configures una cuenta falsa para suplantar a otra persona ni intentes evadir la autenticación del proveedor.
- Para probar un destinatario inexistente, utiliza únicamente una dirección de prueba indicada por el docente y perteneciente a un dominio controlado. Si no se proporciona una, usa el dominio reservado `.invalid` solo para observar si el cliente o servidor rechaza la dirección; no uses direcciones inventadas de dominios reales ni repitas envíos.
- Si no está autorizado el uso de clientes de escritorio o cuentas externas, realiza las partes correspondientes como análisis documental y registra la limitación.

## Material y equipo necesario

### Materiales e insumos

- Cuenta institucional de correo con acceso a Outlook en la Web.
- Cuenta de un compañero o compañera para el intercambio de un mensaje de prueba.
- Dirección de destinatario inexistente de prueba, proporcionada por el docente, si se realizará la prueba de notificación de no entrega.

### Equipo de laboratorio

- Computadora con navegador actualizado y conexión a Internet.
- Cliente de correo de escritorio aprobado por la institución, como Outlook para escritorio o Mozilla Thunderbird.

### Herramientas

- Función de detalles o encabezados del mensaje de Outlook en la Web.
- Herramienta de capturas de pantalla con opción para ocultar datos sensibles.
- Ayuda oficial de Outlook o documentación del proveedor de correo institucional.

## Instrucciones

### Parte 1. Inspección de un mensaje en Outlook en la Web

1. Inicia sesión en Outlook en la Web con tu cuenta institucional y abre un mensaje de prueba que no contenga información confidencial.
2. En la barra del mensaje, abre el menú de **tres puntos**. Suele llamarse **Más acciones** o **Más opciones**; la etiqueta puede variar según la versión.
3. Selecciona **Ver** y después **Ver detalles del mensaje** (en algunas versiones puede aparecer como **Ver origen del mensaje** o **Ver detalles**). Se abrirá una ventana o panel con los encabezados y el contenido original del mensaje.
4. Localiza los campos siguientes y registra su valor resumido. No copies el mensaje completo en un documento compartido.

| Campo | Qué observar |
|---|---|
| `Received` | Servidores y marcas de tiempo que aparecen en la ruta. Lee las entradas desde la más antigua (parte inferior) hasta la más reciente (parte superior); separa los servidores de confianza de los datos no verificados. |
| `Received-SPF` | Resultado SPF, por ejemplo `pass`, `fail`, `softfail` o `neutral`, y los datos del remitente evaluado, si aparecen. |
| `Authentication-Results` | Resultados que el proveedor receptor informa para SPF, DKIM y DMARC, si están disponibles. |
| `Message-ID` | Identificador del mensaje. Regístralo anonimizado, no lo publiques completo. |
| `Date` | Fecha declarada por el emisor; compárala con las horas de `Received`, considerando zonas horarias. |
| `In-Reply-To`, `References` | Indicios de que el mensaje pertenece a una conversación o responde a otro mensaje. |
| `Subject` y `Resent-*` | Observa prefijos como `Re:` o `Fwd:` y campos `Resent-*`, pero no los tomes aisladamente como prueba concluyente. |
| `X-Mailer` o `User-Agent` | Si existe, puede sugerir qué aplicación creó el mensaje; estos campos pueden faltar o modificarse y no prueban de forma confiable el origen. |
| `MIME-Version`, `Content-Type` | Identifica el formato del cuerpo y si hay partes `multipart`. Revisa `Content-Disposition` y `Content-Transfer-Encoding` cuando haya adjuntos. |

5. Si el mensaje tiene imágenes o archivos adjuntos, identifica el `Content-Type` correspondiente, por ejemplo `image/jpeg`, `image/png` o `application/pdf`. Si el contenido está dividido en partes, localiza el encabezado MIME de cada parte.
6. Busca si en algún campo `Received` se indica TLS o una versión de protocolo de seguridad. Anota qué salto describe ese campo; no concluyas que todos los saltos estuvieron cifrados.

### Parte 2. Respuesta y reenvío

1. Redacta un mensaje de prueba con asunto identificable, por ejemplo `Prueba de encabezados - equipo 2`, y envíalo a un compañero o compañera. No incluyas datos personales ni archivos reales.
2. La persona que lo reciba debe responder al mensaje. Abre la respuesta y revisa `In-Reply-To`, `References` y el asunto.
3. Reenvía el mensaje original a la misma persona o a tu propia cuenta institucional, según indique el docente. Revisa el asunto, el contenido incluido y si aparecen campos `Resent-*`.
4. Completa esta comparación:

| Tipo de mensaje | Campos o indicios encontrados | ¿Qué permite concluir y qué no? |
|---|---|---|
| Mensaje original | | |
| Respuesta | | |
| Reenvío | | |

### Parte 3. Configuración de un cliente de escritorio

1. Consulta la ayuda de Outlook o la documentación oficial del proveedor institucional para encontrar los nombres de servidor, puertos, cifrado y método de autenticación. No supongas que los valores de una cuenta personal de Outlook.com aplican a la cuenta institucional.
2. Registra los datos antes de configurar el cliente:

| Servicio | Nombre del servidor documentado | Puerto | Cifrado / método de conexión | ¿Habilitado para la cuenta institucional? |
|---|---|---:|---|---|
| SMTP (envío) | | | | |
| IMAP (recepción; recomendado para sincronizar carpetas) | | | | |
| POP3 (recepción; si está permitido) | | | | |

3. Como referencia únicamente para cuentas Microsoft 365 que tengan habilitado el acceso correspondiente, Microsoft documenta normalmente `smtp.office365.com` con puerto 587 y STARTTLS para SMTP, `outlook.office365.com` con puerto 993 y SSL/TLS para IMAP, y `outlook.office365.com` con puerto 995 y SSL/TLS para POP. **Confirma los valores y la disponibilidad con la institución**: el administrador puede deshabilitar POP o IMAP, requerir autenticación moderna (OAuth 2.0) o imponer otros controles.
4. Agrega la cuenta institucional en el cliente de escritorio. Prefiere la detección automática o el inicio de sesión institucional/OAuth si están disponibles. Si el cliente solicita contraseña de forma inesperada, no la introduzcas en un programa no aprobado: detén la configuración y consulta al docente o al área de TI.
5. Si la institución permite el envío desde el cliente, envía un mensaje breve al compañero o compañera de la Parte 2. Comprueba su recepción y responde desde el cliente. Si la cuenta o el protocolo no están habilitados, registra el mensaje de error o la política indicada y no intentes eludirla.

### Parte 4. Dirección de cuenta de prueba y destinatario inexistente

1. Solo si el docente lo autoriza, inicia el asistente de alta de una cuenta de prueba ficticia con un dominio reservado, por ejemplo `usuario@dominio.invalid`. No introduzcas la contraseña de tu cuenta real. Observa si el cliente detecta que el dominio no existe, no encuentra la configuración o rechaza la autenticación; detén el intento cuando el cliente indique el error.
2. Con tu cuenta institucional real, intenta enviar **un solo** mensaje de prueba al destinatario inexistente que indique el docente y que pertenezca a un dominio controlado por la institución. Si no hay una dirección controlada disponible, omite este envío o usa `destinatario@dominio.invalid` únicamente para observar un rechazo inmediato del cliente o servidor.
3. Registra si el rechazo ocurre antes del envío o si recibes más tarde un aviso de no entrega (DSN, *Delivery Status Notification*). La generación y el tiempo de llegada de un DSN dependen de la política del servidor: un rechazo inmediato no siempre produce un mensaje posterior de error.
4. Si recibes un DSN, abre sus detalles y registra, de forma anonimizada, los campos que existan, como `Reporting-MTA`, `Final-Recipient`, `Original-Recipient`, `Action`, `Status`, `Remote-MTA` y `Diagnostic-Code`. No reenvíes el aviso a otras personas.

### Parte 5. Comparación opcional con otro proveedor

Si dispones de una cuenta personal de Gmail u otro proveedor y las políticas institucionales lo permiten, puedes enviar un mensaje de prueba entre cuentas propias. Examina los encabezados en ambas bandejas y compara los campos de autenticación, los saltos `Received` y el formato MIME. No envíes contenido institucional, privado o de terceros a una cuenta personal. Esta parte es opcional; también puede sustituirse por una comparación guiada por el docente.

## Evidencias

Entrega un reporte que incluya:

- Tabla anonimizada de encabezados del mensaje analizado, con la interpretación de `Received`, `Received-SPF` y `Authentication-Results`, si están presentes.
- Comparación entre mensaje original, respuesta y reenvío.
- Identificación de tipos MIME y partes adjuntas cuando existan.
- Tabla de servidores, puertos y seguridad, con la fuente consultada y el resultado de la configuración del cliente.
- Resultado de la prueba de destinatario inexistente o la razón documentada para omitirla; incluye los campos relevantes del DSN solo si se recibió.
- Dos o más capturas legibles del procedimiento, con nombres, direcciones, identificadores y cualquier dato sensible ocultos.
- Respuestas a las preguntas de reflexión.

## Preguntas de reflexión

1. ¿En qué orden se reconstruye la ruta a partir de `Received` y qué límites tiene esa interpretación?
2. ¿Qué indica `Received-SPF`? ¿Qué comprobaciones puede resumir `Authentication-Results`? ¿Por qué un resultado favorable no garantiza por sí solo que el mensaje sea confiable?
3. ¿Pudiste identificar la aplicación que originó el mensaje? ¿Qué valor encontraste en `X-Mailer` o `User-Agent`, si estaba presente, y por qué no es evidencia concluyente?
4. ¿Qué tipos MIME observaste? ¿Qué información aportan `Content-Type` y `Content-Disposition`?
5. ¿Qué campos caracterizaron la respuesta? ¿Qué diferencias observaste en el reenvío y por qué `Fwd:` o `FW:` no bastan para determinarlo?
6. ¿Qué sucedió al intentar usar una cuenta ficticia o un destinatario inexistente? ¿El error fue inmediato o recibiste un DSN? ¿Qué campos permitieron entenderlo?
7. ¿Qué aprendiste sobre la configuración de clientes, los protocolos de correo y la privacidad de los encabezados?

## Instrumento de evaluación

| Criterio | Excelente (3) | Bueno (2) | Aceptable (1) | Insuficiente (0) |
|---|---|---|---|---|
| Análisis de encabezados y ruta | Interpreta correctamente los campos observados, distingue información confiable y limita sus conclusiones. | Interpreta los campos principales con alguna omisión menor. | Identifica algunos campos, pero confunde su función o el orden de la ruta. | No presenta análisis verificable o las interpretaciones son incorrectas. |
| MIME, respuesta y reenvío | Identifica tipos MIME y compara respuesta/reenvío con los indicios pertinentes y sus limitaciones. | Reconoce los principales indicios con explicación parcial. | Presenta identificaciones incompletas o conclusiones no justificadas. | No identifica los elementos solicitados. |
| Cliente, servidores y diagnóstico | Registra fuentes y valores autorizados; verifica la configuración o documenta claramente el bloqueo o error. | Registra la mayoría de los valores y el resultado de la prueba. | Tabla o diagnóstico incompletos. | No documenta consulta, configuración ni resultado. |
| Evidencia, privacidad y reflexión | Evidencia clara, anonimizada y completa; responde con razonamiento técnico. | Evidencia suficiente y protegida, con reflexión adecuada. | Evidencia parcial, poco clara o con omisiones de anonimización corregibles. | No entrega evidencia o expone datos sensibles. |

**Calificación:** suma de (nivel obtenido / 3) × 25 puntos por criterio, para un máximo de 100 puntos.

## Notas

- El formato exacto de los menús de Outlook puede cambiar; busca **Más acciones**, **Ver** y la opción de detalles/origen del mensaje.
- Las direcciones `Received` se agregan en cada salto de recepción y suelen leerse cronológicamente desde abajo hacia arriba. No confíes en datos anteriores al primer servidor que puedas validar.
- `X-Mailer`, `User-Agent`, prefijos del asunto y nombres visibles son indicios, no pruebas de identidad o procedencia.
- IMAP y POP pueden estar deshabilitados por política institucional. Registra esa condición como resultado válido; no intentes habilitarlos ni eludir la política.
- Nunca incluyas encabezados completos sin revisión: pueden revelar información de cuenta, rutas internas, direcciones IP e identificadores.

## Referencias

1. Tecnológico Nacional de México. (2016). *Administración de Redes (SCA-1002): Programa de estudio*. Unidad 2, Servicios de Red.
2. Klensin, J. (2008). *RFC 5321: Simple Mail Transfer Protocol*. IETF. https://www.rfc-editor.org/rfc/rfc5321
3. Resnick, P. (2008). *RFC 5322: Internet Message Format*. IETF. https://www.rfc-editor.org/rfc/rfc5322
4. Freed, N., & Borenstein, N. (1996). *RFC 2045 y RFC 2046: Multipurpose Internet Mail Extensions (MIME)*. IETF. https://www.rfc-editor.org/rfc/rfc2045 y https://www.rfc-editor.org/rfc/rfc2046
5. Moore, K. (1995). *RFC 3464: An Extensible Message Format for Delivery Status Notifications*. IETF. https://www.rfc-editor.org/rfc/rfc3464
6. Microsoft Support. *POP, IMAP, and SMTP settings for Outlook.com*. https://support.microsoft.com/en-us/outlook/pop-imap-and-smtp-settings-for-outlook-com. Las cuentas institucionales pueden usar políticas y valores distintos; seguir la documentación del administrador institucional.
