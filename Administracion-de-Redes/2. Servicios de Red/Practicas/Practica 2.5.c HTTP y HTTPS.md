# Práctica 2.5.c: HTTP y HTTPS con netcat y OpenSSL

## Objetivo

Construir manualmente peticiones HTTP/1.1, enviarlas con netcat (HTTP) y con `openssl s_client` (HTTPS) a un servidor web de laboratorio, y analizar con Wireshark la diferencia entre el tráfico en texto claro y el tráfico cifrado con TLS. Se solicitarán un archivo HTML y una imagen JPG, y en HTTPS se seguirá una referencia contenida en la página recuperada.

**Duración estimada:** 2 horas

## Competencias a desarrollar

- Redacta peticiones HTTP/1.1 válidas (línea de petición, encabezados y línea en blanco final).
- Utiliza netcat y OpenSSL como clientes de diagnóstico para protocolos de aplicación.
- Interpreta líneas de estado, encabezados (`Content-Type`, `Content-Length`) y cuerpo de una respuesta, tanto de texto como binaria.
- Captura y analiza tráfico con Wireshark, y distingue lo visible y lo cifrado en HTTP y HTTPS.
- Identifica recursos referenciados en un HTML y los solicita con una nueva petición.

## Introducción

HTTP es un protocolo de texto sobre TCP: el cliente abre una conexión (puerto 80), envía una petición y el servidor responde. Un navegador automatiza este proceso, pero con netcat se puede escribir la petición a mano y ver exactamente qué se intercambia.

Una petición HTTP/1.1 mínima tiene esta forma (cada línea termina en CRLF, `\r\n`, y la petición termina con una línea vacía):

```text
GET /index.html HTTP/1.1
Host: servidor.lab
Connection: close

```

HTTPS es HTTP dentro de una sesión TLS (puerto 443). `netcat` no habla TLS, por lo que se usa `openssl s_client`, que establece la sesión cifrada y permite escribir la misma petición HTTP sobre ella. Para el JPG la respuesta es binaria; por ello se separa el encabezado del cuerpo antes de abrir la imagen.

```mermaid
flowchart LR
    C[Cliente: netcat / openssl s_client]
    S[Servidor web: HTTP 80 y HTTPS 443]
    W[Wireshark en el cliente o en el servidor]
    C -->|peticion.txt| S
    S -->|respuesta HTTP| C
    C -. captura .-> W
```

## Equipo de protección e higiene

- Realiza la práctica en una red aislada o con equipos propios; no pruebes servidores ajenos.
- Usa solo contenido ficticio. No envíes credenciales ni cookies reales.
- El HTTP sin cifrar muestra todo en Wireshark; es solo para laboratorio.
- El certificado del servidor HTTPS será autofirmado y solo sirve para pruebas. No lo reutilices en producción.
- Detén los servidores y elimina certificados y llaves de laboratorio al terminar.

## Material y equipo necesario

### Materiales e insumos

- Archivo `index.html` que haga referencia a la imagen y, al menos, a un recurso adicional (por ejemplo `estilo.css`).
- Imagen `foto.jpg` de tamaño pequeño (menor a 200 KB) y sin datos personales.
- Certificado y llave autofirmados para HTTPS (se generan en la práctica).

### Equipo de laboratorio

- Dos equipos o VM Linux (servidor y cliente); puede usarse uno solo con `localhost`, documentando la limitación.
- Servidor web: `apache2`, o alternativamente Node.js o Python 3.
- Wireshark (o `tshark`) con permisos de captura.

### Herramientas

- `netcat` (`nc`, variante openbsd o ncat), `openssl`, `curl` y `file`.
- Editor de texto y utilidades `xxd`, `head`, `tail`.

## Instrucciones

### Parte A. Preparar el servidor web HTTP

1. Creen el directorio de contenido, el HTML y descarguen o copien un JPG.

```bash
mkdir -p ~/web && cd ~/web
cat > index.html <<'EOF'
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <title>Practica HTTP</title>
  <link rel="stylesheet" href="/estilo.css">
</head>
<body>
  <h1>Practica 2.5.c</h1>
  <img src="/foto.jpg" alt="Imagen de prueba">
</body>
</html>
EOF
echo 'body { font-family: sans-serif; }' > estilo.css
cp /ruta/a/su/imagen.jpg foto.jpg
file foto.jpg
```

2. Inicien el servidor HTTP con **una** de estas opciones:

| Opción | Comandos |
|---|---|
| Apache2 | `sudo apt install apache2`; copiar los archivos a `/var/www/html/`; `sudo systemctl start apache2` |
| Python 3 | `cd ~/web && sudo python3 -m http.server 80` |
| Node.js | `cd ~/web && sudo npx http-server -p 80` |

3. Verifiquen con `curl -I http://IP_SERVIDOR/index.html` y anoten la IP del servidor.

**Evidencia E1:** captura de la respuesta de `curl -I` y del contenido del directorio web.

### Parte B. Captura con Wireshark

1. Abran Wireshark en la interfaz que comunica con el servidor.
2. Apliquen el filtro de captura `tcp port 80` e inicien la captura.
3. Después de cada petición, usen `Follow > TCP Stream` para ver la conversación.

### Parte C. Petición HTTP con netcat

1. Creen el archivo `peticion.txt` con la petición para el HTML. Usen CRLF y la línea vacía final:

```bash
printf 'GET /index.html HTTP/1.1\r\nHost: IP_SERVIDOR\r\nConnection: close\r\n\r\n' > peticion.txt
cat -A peticion.txt
```

`cat -A` debe mostrar `^M$` al final de cada línea. Expliquen por qué la línea vacía final es indispensable.

2. Envíen la petición con netcat y guarden la respuesta:

```bash
nc IP_SERVIDOR 80 < peticion.txt > respuesta_html.txt
cat respuesta_html.txt
```

Si `nc` no termina, agreguen `-q 2` (netcat-openbsd) o `-w 3`.

3. Identifiquen la línea de estado, los encabezados `Content-Type` y `Content-Length`, y el inicio del cuerpo.

4. Repitan para el JPG, modificando `peticion.txt`:

```bash
printf 'GET /foto.jpg HTTP/1.1\r\nHost: IP_SERVIDOR\r\nConnection: close\r\n\r\n' > peticion.txt
nc -q 2 IP_SERVIDOR 80 < peticion.txt > respuesta_jpg.bin
head -c 400 respuesta_jpg.bin | strings | head
```

5. Separen encabezado y cuerpo. El cuerpo comienza después de la primera secuencia `\r\n\r\n`:

```bash
python3 - <<'EOF'
d = open('respuesta_jpg.bin','rb').read()
h, b = d.split(b'\r\n\r\n', 1)
print(h.decode())
open('foto_descargada.jpg','wb').write(b)
EOF
file foto_descargada.jpg
cmp foto_descargada.jpg ~/web/foto.jpg && echo "Archivos idénticos"
```

6. Comparen el tamaño del cuerpo con `Content-Length`.

**Evidencia E2:** `peticion.txt` (ambas versiones), `respuesta_html.txt`, encabezados del JPG y resultado de `cmp`.

**Evidencia E3:** captura de Wireshark con `Follow TCP Stream` de cada petición, y marcado del handshake TCP (SYN, SYN-ACK, ACK) y del cierre de la conexión.

### Parte D. Servidor HTTPS

1. Generen un certificado autofirmado y sirvan el mismo contenido por HTTPS.

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 7 \
  -keyout lab.key -out lab.crt -subj "/CN=IP_O_NOMBRE_SERVIDOR" \
  -addext "subjectAltName=IP:IP_SERVIDOR"
```

2. Inicien el servidor HTTPS con **una** de estas opciones:

| Opción | Procedimiento |
|---|---|
| Apache2 | `sudo a2enmod ssl`; crear un VirtualHost en el puerto 443 con `SSLEngine on`, `SSLCertificateFile` y `SSLCertificateKeyFile` apuntando a `lab.crt` y `lab.key` (o `sudo a2ensite default-ssl`); `sudo systemctl reload apache2` |
| Node.js | `https.createServer({key, cert}, handler)` con `fs.readFileSync` de los archivos, sirviendo `~/web` en el puerto 443 |
| Python 3 | `http.server` con `ssl.SSLContext` y `wrap_socket` sobre el socket del servidor, puerto 443 |

3. Verifiquen: `curl -k -I https://IP_SERVIDOR/`.

### Parte E. Petición HTTPS con netcat y OpenSSL

1. Inicien una nueva captura con filtro `tcp port 443`.
2. Creen `peticion.txt` para la URI `/`:

```bash
printf 'GET / HTTP/1.1\r\nHost: IP_SERVIDOR\r\nConnection: close\r\n\r\n' > peticion.txt
```

3. Envíen la petición mediante `openssl s_client`. Esta herramienta sustituye a netcat para la parte TLS; `-quiet` oculta la información de sesión y `-ign_eof` mantiene la conexión hasta recibir la respuesta:

```bash
openssl s_client -connect IP_SERVIDOR:443 -quiet -ign_eof < peticion.txt > respuesta_https.txt
cat respuesta_https.txt
```

Para ver los detalles de TLS (versión, cifrado, certificado), ejecuten sin `-quiet` y registren la salida:

```bash
openssl s_client -connect IP_SERVIDOR:443 -servername IP_SERVIDOR < peticion.txt
```

4. Opcional, para usar netcat con HTTPS: netcat no habla TLS, así que se crea un túnel TLS local y netcat se conecta a él (en la captura el tráfico entre netcat y el túnel local irá en claro).

```bash
# Terminal 1 (requiere socat)
socat TCP-LISTEN:8443,reuseaddr,fork OPENSSL:IP_SERVIDOR:443,verify=0 &
# Terminal 2
nc -q 2 127.0.0.1 8443 < peticion.txt
```

Esta alternativa es opcional; el método obligatorio es `openssl s_client`.

5. Revisen el HTML recibido e identifiquen una referencia a otro recurso (`<img src>` o `<link href>`). Anótenla.
6. Creen una segunda petición con esa ruta y envíenla igual que en el paso 3. Si el recurso es la imagen, extraigan el cuerpo como en la Parte C, paso 5, y verifiquen con `cmp`.

```bash
printf 'GET /foto.jpg HTTP/1.1\r\nHost: IP_SERVIDOR\r\nConnection: close\r\n\r\n' > peticion.txt
openssl s_client -connect IP_SERVIDOR:443 -quiet -ign_eof < peticion.txt > respuesta_https.bin
```

**Evidencia E4:** `peticion.txt`, respuestas HTTPS, referencia identificada y verificación del archivo descargado.

**Evidencia E5:** captura de Wireshark del tráfico en el puerto 443: Client Hello, Server Hello, certificado y paquetes *Application Data*. Intenten `Follow TCP Stream` y documenten qué se observa.

### Parte F. Comparación y limpieza

1. Completen la tabla comparativa.

| Aspecto | HTTP (puerto 80) | HTTPS (puerto 443) |
|---|---|---|
| ¿Se lee la petición en Wireshark? | | |
| ¿Se leen los encabezados de respuesta? | | |
| ¿Qué se observa del handshake? | | |
| Metadatos visibles (IP, puerto, SNI, tamaños) | | |
| Herramienta cliente utilizada | | |

2. Detengan los servidores, eliminen `lab.key` y `lab.crt`, y guarden las capturas en formato `.pcapng`.

## Preguntas de reflexión

1. ¿Por qué `Host:` es obligatorio en HTTP/1.1 y qué pasa si se omite?
2. ¿Qué función cumple `Connection: close` en estas pruebas? ¿Qué ocurriría con HTTP/1.1 sin ese encabezado?
3. ¿Cómo se determina dónde termina el encabezado y empieza el cuerpo? ¿Qué pasaría al abrir `respuesta_jpg.bin` como imagen sin separarlo?
4. ¿Qué información de HTTPS sigue visible en Wireshark y cuál queda protegida?
5. ¿Por qué netcat solo no sirve para HTTPS y qué aporta `openssl s_client`?
6. ¿Qué advertencia emitiría un navegador con el certificado autofirmado y qué riesgo representa aceptarla en producción?

## Criterios de evaluación

| Criterio | Excelente (3) | Bueno (2) | Aceptable (1) | Insuficiente (0) |
|---|---|---|---|---|
| Servidor y contenido | HTTP y HTTPS funcionales con HTML, JPG y referencias | Ambos funcionan con detalles menores | Solo uno funciona completamente | Intento sin servidor funcional |
| Peticiones manuales | Peticiones correctas y justificadas para HTML y JPG en HTTP y HTTPS | Peticiones correctas con justificación parcial | Peticiones con errores corregidos con ayuda | Peticiones inválidas o sin evidencia |
| Análisis de respuesta | Identifica estado, encabezados, cuerpo y verifica integridad del JPG | Identifica la mayoría de elementos | Identificación básica | Análisis incorrecto o ausente |
| Captura Wireshark | Capturas completas y anotadas de HTTP y TLS | Capturas adecuadas | Capturas básicas | Capturas irrelevantes o incompletas |
| Comparación y reflexión | Análisis profundo de HTTP frente a HTTPS | Análisis adecuado | Análisis básico | Superficial o sin relación |

## Notas

- Las líneas de una petición HTTP deben terminar en `\r\n`; algunos servidores toleran `\n`, pero no es lo correcto.
- Con `Connection: close` el servidor cierra la conexión al terminar, por lo que netcat finaliza sin intervención.
- Si el servidor Python o Node usa el puerto 80 o 443, se requieren privilegios; como alternativa usen 8080 y 8443 y ajusten los filtros de captura.
- Wireshark no descifra TLS sin una configuración autorizada (por ejemplo `SSLKEYLOGFILE` en un cliente propio). No es necesario en esta práctica.
- Referencias: Fielding, R. et al. (2022). *RFC 9112: HTTP/1.1*. IETF. https://www.rfc-editor.org/rfc/rfc9112; Rescorla, E. (2018). *RFC 8446: TLS 1.3*. IETF; OpenSSL Project. *openssl-s_client(1)*. https://docs.openssl.org/master/man1/openssl-s_client/
