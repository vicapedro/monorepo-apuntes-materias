# Práctica 2.5.b: Observación del flujo HTTP en una aplicación web

## Objetivo

Instalar y analizar una aplicación web de laboratorio compuesta por un cliente navegador, un servidor frontal, un backend y un servidor de base de datos en equipos separados. Mediante Wireshark, observar las solicitudes y respuestas HTTP, identificar los encabezados relevantes y relacionar las mediciones de red, aplicación y base de datos con el desempeño percibido por las personas usuarias.

**Duración estimada:** 3 horas

## Competencias a desarrollar

- Instala y verifica servicios web en una arquitectura distribuida.
- Explica el recorrido de una petición desde el navegador hasta el backend y la base de datos.
- Interpreta solicitudes, respuestas, métodos, códigos de estado y encabezados HTTP.
- Captura y analiza tráfico de red en un entorno autorizado.
- Relaciona concurrencia, conexiones, tiempos de respuesta y recursos con el desempeño de una aplicación.

## Introducción

Una aplicación web puede ejecutarse en varios componentes. El navegador descarga archivos como HTML, CSS y JavaScript desde un servidor frontal. El JavaScript se ejecuta en el navegador y puede enviar solicitudes HTTP a una API. El servidor frontal puede entregar esas solicitudes a un backend, que ejecuta la lógica de negocio y consulta una base de datos.

En esta práctica el servidor frontal utilizará Nginx para servir los archivos de la aplicación y actuar como proxy inverso. La interfaz utilizará la API nativa `fetch()` del navegador para consultar una API implementada con Flask. El backend consultará PostgreSQL. Cada componente se instalará en una máquina diferente o en una VM separada. Un equipo cliente ejecutará el navegador y otra computadora capturará tráfico con Wireshark.

`fetch()` es una API del navegador para realizar solicitudes HTTP desde JavaScript. Devuelve una promesa y permite procesar la respuesta cuando llega, sin bloquear el hilo principal ni requerir la recarga completa de la página. Este tipo de intercambio suele denominarse AJAX (JavaScript asíncrono y XML), aunque hoy el formato de respuesta comúnmente utilizado es JSON y no XML. AJAX describe un patrón de comunicación, no un protocolo separado de HTTP ni una biblioteca específica. La asincronía describe cómo el programa espera y procesa el resultado; puede utilizarse en distintos tipos de operaciones y no es sinónimo exacto de AJAX.

### Arquitectura de referencia

```mermaid
flowchart LR
    C[Cliente: navegador y DevTools]
    F[Servidor frontal: Nginx y archivos HTML/JS]
    B[Servidor backend: API Flask]
    D[Servidor de base de datos: PostgreSQL]
    W[Computadora de captura: Wireshark]

    C -->|HTTP: página y /api/items| F
    F -->|HTTP: proxy inverso /items| B
    B -->|SQL sobre TCP 5432| D
    C -. tráfico duplicado mediante SPAN/TAP o captura virtual .-> W
    F -. tráfico duplicado mediante SPAN/TAP o captura virtual .-> W
```

La computadora de captura no recibe automáticamente el tráfico unicast que intercambian otros equipos. Para observarlo debe configurarse una función de duplicación de tráfico en el switch (SPAN/port mirroring), utilizar un TAP de red autorizado o capturar en un bridge/interfaz virtual del hipervisor. El modo promiscuo, por sí solo, no hace que un switch reenvíe a la computadora de captura el tráfico dirigido a otros puertos.

## Equipo de protección e higiene

- Realiza la práctica únicamente en una red aislada y autorizada, física o virtual.
- Usa datos ficticios y cuentas creadas solo para el laboratorio. No envíes contraseñas, tokens ni información personal.
- La captura HTTP puede mostrar encabezados y contenido en texto claro. No captures tráfico de personas que no participan en la práctica.
- Limita el port mirroring a los puertos o VLAN necesarios y desactívalo al terminar.
- No expongas Flask ni PostgreSQL a Internet. Permite conexiones únicamente desde las direcciones de los equipos del laboratorio.
- No generes cargas que afecten redes compartidas. Las pruebas de concurrencia deben mantenerse dentro de los límites de esta práctica.
- Si se usa HTTPS, no intentes descifrar tráfico de terceros. En el laboratorio, analiza el establecimiento TLS y documenta que el contenido HTTP queda cifrado sin una configuración controlada de descifrado.

## Material y equipo necesario

- Cuatro máquinas o VM independientes para cliente, servidor frontal, backend y base de datos. Se pueden añadir una quinta máquina para la captura con Wireshark. Los roles de cliente y captura deben ejecutarse en computadoras distintas.
- Sistema operativo Linux compatible con Nginx, Python 3, Flask, SQLAlchemy y PostgreSQL.
- Navegador con herramientas de desarrollador.
- Nginx en el servidor frontal.
- Python 3, Flask, SQLAlchemy y controlador Psycopg en el backend.
- PostgreSQL en el servidor de base de datos.
- Wireshark en la computadora de captura.
- Switch administrable con SPAN/port mirroring, TAP, funciones de captura del hipervisor o un segmento virtual equivalente.
- Red aislada con direccionamiento IP documentado y conectividad controlada entre los equipos.

## Instrucciones

### 1. Preparar el laboratorio y documentar la topología

1. Asignen roles: administración del frontal, backend, base de datos, cliente y captura. Si el equipo tiene menos integrantes, una persona puede atender más de un rol, pero los servidores deben permanecer separados.
2. Dibujen la topología e indiquen IP, nombre, sistema operativo y función de cada equipo. Reserven direcciones estables para los tres servidores.
3. Verifiquen que el tráfico permitido sea únicamente el necesario:
   - Cliente hacia frontal: TCP 80 para HTTP de laboratorio.
   - Frontal hacia backend: el puerto TCP elegido para Flask, por ejemplo 5000.
   - Backend hacia PostgreSQL: TCP 5432.
   - No se debe permitir acceso directo del cliente a PostgreSQL.
4. Comprueben conectividad entre los saltos autorizados y registren las reglas de firewall aplicadas.

**Evidencia E1:** diagrama, tabla de direccionamiento y reglas de conectividad.

### 2. Instalar y configurar la base de datos

En el servidor PostgreSQL, instalen el motor con el gestor de paquetes de su distribución y configúrenlo para escuchar solamente en la interfaz privada del laboratorio. Autoricen en `pg_hba.conf` la conexión del backend y no la de toda la red. Reinicien PostgreSQL después de cambiar su configuración.

Creen una base de datos y una cuenta exclusiva para la aplicación. Usen una contraseña temporal de laboratorio, guárdenla fuera del reporte y no la incluyan en capturas. Creen una tabla pequeña de datos sintéticos, por ejemplo un catálogo:

```sql
CREATE TABLE items (
    id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name varchar(80) NOT NULL,
    category varchar(40) NOT NULL
);

INSERT INTO items (name, category) VALUES
('Router de laboratorio', 'Redes'),
('Cable Ethernet', 'Cableado'),
('Punto de acceso', 'Red inalámbrica');
```

Concedan a la cuenta de aplicación solo los permisos necesarios para consultar esta tabla. Desde el backend, verifiquen que se puede conectar; desde el cliente, confirmen que PostgreSQL no acepta conexiones directas.

**Evidencia E2:** consulta de los datos de prueba y resultado de la prueba de acceso permitido/denegado. Oculten contraseñas y datos sensibles.

### 3. Crear el backend y conectarlo a PostgreSQL

En el servidor backend, instalen Python 3 y creen un entorno virtual. Instalen Flask, SQLAlchemy y Psycopg 3. Configuren la cadena de conexión mediante una variable de entorno, no directamente en el código fuente. La cadena debe apuntar a la IP privada de PostgreSQL, la base de datos de laboratorio y la cuenta de aplicación.

Implementen una API de solo lectura en `GET /items`. Debe ejecutar una consulta parametrizada o una consulta fija de lectura a la tabla `items` y devolver los resultados en formato JSON. Utilicen SQLAlchemy con un pool acotado, por ejemplo `pool_size=5` y `max_overflow=5`, y nombren las conexiones con `application_name=lab-backend` para poder identificarlas en PostgreSQL. El tamaño elegido es un parámetro experimental, no una recomendación universal.

Verifiquen localmente en el backend que la ruta responde JSON y que un error de base de datos produce una respuesta de error controlada, sin revelar la cadena de conexión. Después, hagan que Flask escuche solo en la interfaz privada del laboratorio.

**Evidencia E3:** respuesta JSON del backend, fragmento de configuración del pool sin credenciales y puertos de escucha.

### 4. Configurar Nginx como servidor frontal y proxy inverso

En una máquina distinta, instalen Nginx. Coloquen en su directorio web una página HTML sencilla y el archivo JavaScript de la aplicación. No se requiere una biblioteca externa para hacer la solicitud.

Configuren Nginx para:

- Servir la página y los archivos estáticos al navegador.
- Enviar las rutas que comiencen por `/api/` al backend mediante `proxy_pass`.
- Añadir encabezados de proxy útiles, como `Host`, `X-Real-IP` y un identificador de solicitud `X-Request-ID`.
- No publicar el puerto del backend directamente al cliente.

Ejemplo orientativo de bloque para el sitio Nginx; sustituyan `BACKEND_IP` por la IP real y comprueben la semántica de la barra final en `proxy_pass` para que `/api/items` llegue a la ruta `/items` del backend:

```nginx
location /api/ {
    proxy_pass http://BACKEND_IP:5000/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Request-ID $request_id;
}
```

Validen la configuración de Nginx y recárguenla. Desde el navegador cliente, abran la página usando la IP o nombre del servidor frontal y comprueben que no pueden alcanzar directamente el backend ni la base de datos.

**Evidencia E4:** configuración relevante de Nginx, página cargada y verificación de que el navegador solo necesita acceder al frontal.

### 5. Implementar la solicitud asíncrona con Fetch API

Incluyan en la página un botón para consultar el catálogo y un área donde se mostrarán los resultados. El código de interfaz se ejecuta en el navegador. La petición debe dirigirse a una ruta del mismo origen, `/api/items`; Nginx la reenviará al backend. La operación usa HTTP y se procesa de forma asíncrona mediante promesas.

Ejemplo de referencia para la función de consulta con `fetch()` y `async`/`await`:

```javascript
const boton = document.querySelector('#consultar');
const resultado = document.querySelector('#resultado');

boton.addEventListener('click', async () => {
  try {
    const response = await fetch('/api/items', {
      method: 'GET',
      headers: {
        'Accept': 'application/json',
        'X-Lab-Request': 'consulta-catalogo'
      }
    });

    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }

    const items = await response.json();
    resultado.textContent = JSON.stringify(items);
    console.log('HTTP', response.status);
  } catch (error) {
    resultado.textContent = 'No se pudo completar la consulta.';
    console.error(error);
  }
});
```

No insertes valores recibidos del servidor con `innerHTML` en esta práctica: usa `textContent` para evitar interpretar datos como marcado ejecutable. La página debe seguir respondiendo mientras espera el resultado. Comparen el estado de la página y la interfaz durante la solicitud y después de recibir la respuesta. Observen que `fetch()` no rechaza su promesa solo porque el servidor responda con un código HTTP de error, como 404 o 500; por eso el ejemplo comprueba `response.ok`.

**Evidencia E5:** interfaz funcional y vista Network del navegador mostrando la solicitud `/api/items`, el estado HTTP y la respuesta JSON. Expliquen qué parte del código usa la API `fetch()` y dónde se ejecuta.

### 6. Configurar el punto de captura con Wireshark

1. Instalen Wireshark en una computadora distinta del cliente. Seleccionen la interfaz conectada al puerto de monitorización o al segmento de captura.
2. Con un switch administrable, configuren una sesión SPAN/port mirroring que replique los puertos o VLAN donde pasan los dos flujos de interés: cliente-frontal y frontal-backend. Configuren el puerto de destino como puerto de monitorización y conecten allí la computadora de captura. No asignen al puerto de destino un uso normal de red mientras esté en modo monitor.
3. Si el switch solo permite una fuente por sesión, realicen dos capturas o utilicen la opción de capturar una VLAN/varios puertos que ofrezca el equipo. Documenten exactamente qué enlaces se replicaron.
4. En un entorno virtual, utilicen la función de captura del hipervisor o conecten las VM a un bridge/segmento virtual observable. El modo promiscuo de la NIC puede ser necesario, pero solo será suficiente si el hipervisor entrega a esa interfaz las tramas de los otros nodos.
5. Si no se dispone de SPAN, TAP ni captura virtual, capturen en interfaces de los servidores o utilicen una topología de laboratorio que ofrezca visibilidad equivalente. Indiquen esta limitación: una captura en el cliente no demuestra por sí sola qué tráfico ocurrió entre frontal y backend.
6. Inicien una captura y ejecuten pocas solicitudes de prueba antes de añadir carga.

Filtros de visualización útiles:

```text
http
ip.addr == IP_CLIENTE && ip.addr == IP_FRONT
ip.addr == IP_FRONT && ip.addr == IP_BACKEND
http || tcp.port == 5000
```

Si Wireshark no reconoce automáticamente HTTP en el puerto 5000, seleccionen un paquete del flujo y utilicen **Analyze > Decode As** para interpretar ese puerto como HTTP. Pueden utilizar **Follow > TCP Stream** para reconstruir el intercambio de una conexión. No compartan capturas que incluyan credenciales o información personal.

**Evidencia E6:** captura anotada que muestre por separado al menos una solicitud cliente-frontal y una solicitud frontal-backend. Incluyan el método para obtener visibilidad del tráfico.

### 7. Analizar la petición, la respuesta y sus encabezados

Realicen una consulta desde el navegador y localicen el flujo correspondiente en Wireshark. Comparen la solicitud y respuesta vistas en Wireshark con la pestaña Network de las herramientas de desarrollador.

Identifiquen, cuando estén presentes:

- **Solicitud del navegador al frontal:** método (`GET`), URI o ruta, versión HTTP, `Host`, `Accept`, `User-Agent`, `Referer` si se envía, `Connection` y el encabezado de prueba `X-Lab-Request`.
- **Respuesta del frontal al navegador:** código de estado, por ejemplo `200 OK`, y encabezados como `Content-Type`, `Content-Length`, `Date`, `Server`, `Cache-Control` o `Connection`, según la configuración efectiva.
- **Solicitud del frontal al backend:** ruta reenviada, encabezados `Host`, `X-Real-IP` y `X-Request-ID`. Comprueben si el identificador se conserva en ambos tramos y expliquen qué información agrega el proxy.
- **Respuesta del backend al frontal:** código de estado, tipo de contenido JSON y tamaño de respuesta.
- **Cuerpo del mensaje:** observen el JSON de prueba y confirmen que solo contiene datos ficticios.

Los encabezados pueden cambiar entre el tramo navegador-frontal y el tramo frontal-backend porque Nginx termina una conexión HTTP y crea otra como proxy. Distingan encabezados de extremo a extremo de los que describen una conexión particular. Registren el código HTTP observado y expliquen si un `200` confirma únicamente el transporte HTTP exitoso o también la corrección funcional de la aplicación.

Para cada elemento, clasifiquen dónde se ejecuta:

| Elemento | Lugar de ejecución o procesamiento |
|---|---|
| HTML, CSS y JavaScript | Se descargan del frontal; HTML/CSS se interpretan y JavaScript se ejecuta en el navegador. |
| Fetch API y función de interfaz | API nativa y código JavaScript ejecutados en el navegador. |
| Nginx | Servidor frontal: entrega archivos estáticos y reenvía solicitudes de API. |
| Ruta `/items`, lógica de la API | Backend Flask. |
| Consulta SQL y almacenamiento | PostgreSQL; el backend envía la consulta y procesa el resultado. |
| TCP/IP y HTTP | TCP/IP transporta los segmentos entre nodos; HTTP define el intercambio de solicitudes y respuestas de aplicación. |

Contesten: ¿qué código puede inspeccionarse en el navegador? ¿Qué código reside en el frontal? ¿Qué lógica se ejecuta solo en el backend? ¿Qué información revela una captura y qué información no puede demostrar?

**Evidencia E7:** tabla de encabezados con tramo, dirección, nombre, valor observado y función. Redacten u oculten IP o datos que no deban difundirse.

### 8. Observar conexiones a la base de datos

En PostgreSQL, consulten las sesiones de la base de datos filtrando por `application_name` y base de datos. Una consulta orientativa es:

```sql
SELECT application_name, state, count(*) AS conexiones
FROM pg_stat_activity
WHERE datname = current_database()
  AND application_name = 'lab-backend'
GROUP BY application_name, state
ORDER BY state;
```

Comparen el resultado cuando no hay solicitudes, después de una solicitud y durante las pruebas concurrentes. Registren el tamaño del pool configurado en SQLAlchemy y el máximo teórico por proceso (`pool_size + max_overflow`). La cantidad observada puede ser menor que ese máximo porque las conexiones suelen crearse bajo demanda y reutilizarse; no se abre necesariamente una conexión nueva por cada petición HTTP. Si el backend tiene varios procesos de trabajo, cada proceso puede mantener su propio pool y el total potencial puede multiplicarse.

No confundan conexiones HTTP cliente-frontal, conexiones HTTP frontal-backend y conexiones PostgreSQL backend-base de datos: son sesiones distintas, con extremos y propósitos diferentes.

**Evidencia E8:** tabla de mediciones de sesiones PostgreSQL por estado y carga, con configuración del pool.

### 9. Añadir usuarios de forma controlada y relacionar resultados con desempeño

Usen `ab` (*ApacheBench*), `hey` u otra herramienta aprobada para enviar solicitudes a la API del frontal. Si no está disponible, pueden abrir varias sesiones de navegador de manera coordinada y registrar la limitación de ese método. No excedan los límites indicados por la persona docente.

Ejemplo con ApacheBench para 100 solicitudes y concurrencia 1, seguido de concurrencia 5 y 10:

```bash
ab -n 100 -c 1  http://IP_FRONT/api/items
ab -n 100 -c 5  http://IP_FRONT/api/items
ab -n 100 -c 10 http://IP_FRONT/api/items
```

Registren para cada condición:

- Solicitudes totales y respuestas fallidas.
- Tiempo por solicitud o latencia media, y percentiles si la herramienta los informa.
- Solicitudes por segundo y volumen de respuesta.
- CPU y memoria aproximadas en frontal y backend.
- Conexiones PostgreSQL activas o inactivas del usuario de aplicación.
- Cambios observados en Wireshark: número de flujos, reutilización de conexiones, tamaños, tiempos entre paquetes y retransmisiones, si las hubiera.

No interpreten una única ejecución como resultado definitivo: repitan cada condición y comparen tendencias. El desempeño también depende de la máquina generadora de carga, caché, configuración, estado de la red y consulta ejecutada. No cambien varios parámetros a la vez sin anotarlo.

| Concurrencia | Fallos | Latencia media | Percentil 95 (si disponible) | Solicitudes/s | CPU frontal/backend | Sesiones PostgreSQL |
|---:|---:|---:|---:|---:|---|---:|
| 1 | | | | | | |
| 5 | | | | | | |
| 10 | | | | | | |
 
Analicen cómo contribuye cada elemento al desempeño:

- **Cliente/navegador:** ejecución de JavaScript, renderizado, caché y número de solicitudes.
- **Red:** latencia, ancho de banda, pérdida y retransmisiones entre cada par de equipos.
- **Nginx:** entrega de estáticos, terminación de conexiones y cola de solicitudes al backend.
- **Backend:** número de procesos/hilos, tiempo de lógica, espera del pool y serialización de la respuesta.
- **Base de datos:** tiempo de consulta, índices, carga, conexiones disponibles y bloqueos.
- **Carga concurrente:** puede incrementar uso de CPU, colas y sesiones; más conexiones no garantizan más rendimiento y pueden saturar PostgreSQL.

Propongan una hipótesis basada en sus mediciones sobre cuál componente limita primero el escenario probado. Indiquen qué evidencia adicional necesitarían para confirmarla.

**Evidencia E9:** tabla comparativa de carga y breve análisis de cuello de botella con datos observados.

### 10. Cerrar y limpiar el entorno

1. Detengan las herramientas de carga y la captura de Wireshark.
2. Deshabiliten la sesión SPAN o port mirroring y restauren las reglas de firewall temporales.
3. Detengan los servicios de prueba si no son necesarios y eliminen datos o credenciales temporales según las indicaciones docentes.
4. Revisen el archivo de captura antes de entregarlo. Eliminen paquetes ajenos a la práctica y oculten información sensible.

## Evidencias y reporte

El reporte incluirá:

1. Portada con integrantes y roles.
2. Objetivo, topología, direcciones IP y descripción de los componentes separados.
3. Configuración esencial del frontal, backend y base de datos, ocultando credenciales.
4. Evidencia del funcionamiento de la aplicación y de `fetch()` sin recarga completa.
5. Capturas anotadas de ambos tramos HTTP, con encabezados y códigos de estado identificados.
6. Explicación de dónde se ejecuta cada parte del código y del recorrido de los datos.
7. Mediciones de conexiones PostgreSQL y resultados de concurrencia.
8. Análisis de contribución al desempeño de cliente, red, frontal, backend y base de datos.
9. Respuestas a las preguntas de análisis y reflexión sobre límites de las mediciones.

## Preguntas de análisis

1. ¿Qué ocurre desde que se presiona el botón hasta que aparece el resultado? Describan cada salto y el papel de cada componente.
2. ¿Qué significa que la solicitud con `fetch()` sea asíncrona? ¿Qué puede seguir ocurriendo en la interfaz mientras llega la respuesta y qué papel cumplen las promesas?
3. ¿AJAX y petición asíncrona significan exactamente lo mismo? Expliquen la relación entre ambos conceptos y por qué `fetch()` puede utilizarse para implementar el patrón AJAX.
4. ¿Qué encabezados observaron entre cliente y frontal? ¿Cuáles aparecieron entre frontal y backend? ¿Por qué pueden diferir?
5. ¿Qué código se ejecutó en el navegador, en Nginx y en Flask? ¿Qué parte no se envió al navegador?
6. ¿Cuántas conexiones PostgreSQL se observaron con una y con varias solicitudes concurrentes? ¿Coincidieron con el tamaño máximo configurado del pool? Expliquen por qué sí o por qué no.
7. ¿Aumentar usuarios produjo una respuesta más lenta, más conexiones o errores? ¿Qué evidencia concreta apoya su conclusión?
8. ¿Qué elemento parece limitar el desempeño en las condiciones ensayadas? ¿Qué medirían a continuación para confirmarlo?
9. ¿Qué diferencias esperarían en Wireshark si el navegador accediera por HTTPS? ¿Qué metadatos seguirían siendo visibles y qué contenido quedaría cifrado?
10. ¿Por qué la captura desde una computadora conectada a un switch común puede no mostrar conversaciones unicast entre otros puertos?

## Criterios de evaluación

| Criterio | Ponderación |
|---|---:|
| Arquitectura separada, topología y controles de seguridad | 15 % |
| Aplicación funcional: Fetch API, frontal, API y consulta a PostgreSQL | 20 % |
| Configuración de captura y evidencia de los dos tramos de tráfico | 20 % |
| Interpretación de encabezados, códigos HTTP y ejecución por componente | 15 % |
| Medición de conexiones, concurrencia y análisis de desempeño basado en evidencia | 20 % |
| Claridad del reporte, trabajo colaborativo y limpieza del laboratorio | 10 % |

## Notas

- `fetch()` es una API nativa del navegador para solicitudes HTTP. En esta práctica permite observar el patrón AJAX: intercambiar datos de manera asíncrona sin recargar toda la página.
- Wireshark solo muestra el tráfico que llega a la interfaz donde captura. Se requiere un punto de observación configurado correctamente para ver los dos enlaces.
- En esta práctica se utiliza HTTP sin cifrar únicamente dentro de una red aislada para poder observar encabezados y cuerpo. En producción se debe utilizar HTTPS. Sin descifrado TLS configurado y autorizado, Wireshark no muestra el contenido HTTP protegido.
- El frontend entrega los archivos de interfaz; el código JavaScript se ejecuta en el navegador. El backend ejecuta la lógica de API y consulta la base de datos. La base de datos no ejecuta el JavaScript del navegador.
- Si no hay switch administrable, pueden utilizar la captura virtual del hipervisor o realizar capturas en las interfaces adecuadas de los servidores. Deben documentar qué segmentos fueron observables y cuáles no.
