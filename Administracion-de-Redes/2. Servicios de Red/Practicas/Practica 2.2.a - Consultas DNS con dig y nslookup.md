# Práctica 2.2.a: Consultas DNS con dig y nslookup

## Objetivo
Familiarizarse con el sistema de nombres de dominio mediante consultas con `dig` o `nslookup` a distintos tipos de registro (A, AAAA, MX, SOA, TXT, NS, PTR, CNAME), analizando la jerarquía DNS con `+trace` y distinguiendo consultas recursivas de iterativas.

**Duración estimada:** 2 horas

## Competencias a desarrollar
- Consulta e interpreta registros DNS de dominios reales con herramientas de línea de comandos.
- Analiza el proceso de resolución jerárquica (raíz, TLD, servidores autoritativos).
- Diferencia consultas recursivas e iterativas y explica su efecto en la resolución.
- Documenta evidencias técnicas de forma clara y reproducible.

## Introducción
DNS es una base de datos distribuida y jerárquica. Un cliente (stub resolver) envía normalmente una consulta **recursiva** a un resolvedor, y este realiza consultas **iterativas** a los servidores raíz, TLD y autoritativos hasta obtener la respuesta. Los tipos de registro más comunes son:

| Tipo | Función |
|------|---------|
| A | Dirección IPv4 de un nombre |
| AAAA | Dirección IPv6 de un nombre |
| MX | Servidores de correo del dominio y su prioridad |
| SOA | Inicio de autoridad: servidor primario, contacto, serial y temporizadores |
| TXT | Texto libre (SPF, DKIM, DMARC, verificaciones de dominio) |
| NS | Servidores de nombres autoritativos |
| PTR | Resolución inversa (IP a nombre) |
| CNAME | Alias hacia otro nombre canónico |


## Equipo de protección e higiene
- Realiza únicamente consultas de lectura sobre DNS público; no ejecutes escaneos masivos ni transferencias de zona (`AXFR`) contra dominios ajenos.
- No incluyas en tu reporte datos personales ni información de la red institucional que no sea pública.
- Mantén una postura ergonómica y descansos cada 45 minutos.

## Material y equipo necesario

### Materiales e insumos
- Conexión a Internet con salida UDP/TCP al puerto 53.
- Editor de texto o plantilla de reporte (PDF final).

### Equipo de laboratorio
- Equipo con Linux (Debian/Ubuntu: `sudo apt install dnsutils`), macOS o Windows.
- Alternativa en Windows: `nslookup` (incluido) o `dig` mediante WSL.

### Herramientas
- `dig` (paquete `dnsutils`/`bind-utils`) o `nslookup`.
- Herramienta de captura de pantalla.

## Dominios de estudio
- `tecnm.mx`
- `debate.com`
- `coppel.com`
- `sukarne.com`
- Dos dominios adicionales de tu elección (por ejemplo, una institución de tu comunidad, un medio local o un servicio en línea). Indícalos en el reporte.

## Instrucciones

### Parte 1. Preparación (10 min)
1. Verifica la herramienta y el resolvedor que utiliza tu equipo:
   ```bash
   dig -v
   cat /etc/resolv.conf          # Linux
   nslookup                      # Windows/Linux: muestra "Server" y "Address"
   ```
2. Crea una carpeta de trabajo y registra la fecha y hora de las pruebas.

**Verificación:** ¿Qué servidor DNS usa tu equipo y a quién pertenece?

### Parte 2. Consultas por tipo de registro (50 min)
Para **cada uno de los 4 dominios dados y los 2 elegidos**, realiza las consultas A, AAAA, MX, SOA, TXT y NS. Sintaxis de referencia con `dig`:

```bash
dig tecnm.mx A
dig tecnm.mx AAAA
dig tecnm.mx MX
dig tecnm.mx SOA
dig tecnm.mx TXT
dig tecnm.mx NS
dig +short tecnm.mx NS        # formato compacto
```

Equivalente con `nslookup`:

```bash
nslookup -type=A tecnm.mx
nslookup -type=AAAA tecnm.mx
nslookup -type=MX tecnm.mx
nslookup -type=SOA tecnm.mx
nslookup -type=TXT tecnm.mx
nslookup -type=NS tecnm.mx
```

Completa una tabla por dominio con el resultado obtenido:

| Tipo | Resultado resumido | TTL | Observaciones |
|------|--------------------|-----|---------------|
| A | | | |
| AAAA | | | |
| MX | | | |
| SOA | | | |
| TXT | | | |
| NS | | | |

**Verificación:**
1. ¿Qué dominios no tienen registro AAAA? ¿Qué implica para un cliente solo IPv6?
2. ¿Qué proveedor de correo utiliza cada dominio según sus MX?
3. En el SOA, ¿qué significan `serial`, `refresh`, `retry`, `expire` y el TTL negativo (`minimum`)?
4. ¿Qué servicios o verificaciones se deducen de los registros TXT (SPF, DMARC, verificaciones de dominio)?

### Parte 3. Registros CNAME y PTR (20 min)
1. Consulta CNAME de subdominios típicos. Prueba con `www` de cada dominio y, al menos, otro subdominio por dominio (por ejemplo `correo`, `mail`, `autodiscover`, `webmail`):
   ```bash
   dig www.coppel.com CNAME
   dig www.tecnm.mx CNAME
   nslookup -type=CNAME www.debate.com
   ```
   Si no existe CNAME, anótalo y explica por qué (la respuesta puede ser NOERROR sin datos o NXDOMAIN).
2. Obtén la IP del registro A de un servidor web y realiza la consulta inversa (PTR):
   ```bash
   dig -x <IPv4>
   dig +short -x <IPv4>
   nslookup <IPv4>
   ```
   Realiza al menos 3 consultas PTR, incluidas las IP de un servidor web y de un MX.
3. Compara el nombre PTR con el nombre original consultado.

**Verificación:**
1. ¿Por qué el PTR no siempre coincide con el nombre de la consulta A?
2. ¿Qué zona se consulta en una resolución inversa (`in-addr.arpa`)? Muestra la consulta con `dig -x` y observa la sección QUESTION.
3. ¿Qué importancia tiene el PTR para servidores de correo?

### Parte 4. Seguimiento de la jerarquía con +trace (15 min)
1. Ejecuta el rastreo completo para tres dominios (uno obligatorio: `tecnm.mx`):
   ```bash
   dig +trace tecnm.mx
   dig +trace www.coppel.com A
   dig +trace sukarne.com NS
   ```
2. Identifica en la salida cada nivel: servidores raíz, servidores del TLD (`.mx`, `.com`), servidores autoritativos y la respuesta final.
3. Elabora un diagrama (Mermaid o a mano) con los servidores consultados en cada salto para `tecnm.mx`.

**Verificación:**
1. ¿Cuántos saltos o referencias se necesitaron?
2. ¿Qué diferencia observas en el TLD `.mx` frente a `.com`?
3. ¿Qué servidor entregó la respuesta final y con qué indicador (`aa`)?

### Parte 5. Consultas recursivas e iterativas (25 min)
1. **Consulta recursiva** (por defecto, bandera RD activa) al resolvedor del equipo y a uno público:
   ```bash
   dig tecnm.mx A
   dig @8.8.8.8 tecnm.mx A
   dig @1.1.1.1 tecnm.mx A
   ```
   Observa las banderas en la cabecera: `rd` (recursion desired) y `ra` (recursion available).
2. **Consulta iterativa manual** sin recursión (`+norecurse`), siguiendo las referencias paso a paso:
   ```bash
   # Paso 1: preguntar a un servidor raíz
   dig @a.root-servers.net tecnm.mx A +norecurse
   # Paso 2: preguntar a uno de los servidores del TLD indicados en AUTHORITY
   dig @<servidor_TLD_.mx> tecnm.mx A +norecurse
   # Paso 3: preguntar a uno de los servidores autoritativos recibidos
   dig @<servidor_autoritativo> tecnm.mx A +norecurse
   ```
   En cada paso identifica si la respuesta es una **referencia** (sección AUTHORITY con NS y, a veces, ADDITIONAL con glue) o una **respuesta final** (`aa` en flags y sección ANSWER).
3. Contrasta: envía una consulta con `+norecurse` a un resolvedor público y observa el resultado:
   ```bash
   dig @8.8.8.8 tecnm.mx A +norecurse
   ```
4. Con `nslookup`, alterna entre modos:
   ```
   nslookup
   > set norecurse
   > server <servidor_autoritativo>
   > tecnm.mx
   > set recurse
   > server 8.8.8.8
   > tecnm.mx
   ```
5. Repite la consulta recursiva dos veces seguidas y compara el TTL de la respuesta (efecto de caché).

**Verificación:**
1. ¿Qué devolvió el servidor raíz y por qué no conoce la IP final?
2. ¿Qué indica el bit `ra` y qué ocurre si un servidor autoritativo tiene la recursión deshabilitada?
3. ¿Quién realiza el trabajo en una consulta recursiva y quién en una iterativa?
4. ¿Por qué el TTL disminuye en la segunda consulta recursiva?

### Parte 6. Análisis y reflexión (10 min)
Redacta un análisis breve (máximo 1 página) que responda:
1. ¿Qué dominio tiene la infraestructura DNS más robusta (cantidad y diversidad de NS, IPv6, SPF/DMARC) y por qué?
2. ¿Qué riesgos de seguridad detectas con la información pública obtenida?
3. ¿Cómo explicarías a una persona no técnica la diferencia entre consulta recursiva e iterativa?

## Evidencias
Entrega un reporte en PDF con:
- E1: Capturas o salidas de texto (con fecha y hora visibles) de las consultas A, AAAA, MX, SOA, TXT y NS para los 6 dominios, con tabla resumen por dominio.
- E2: Capturas de consultas CNAME y al menos 3 consultas PTR, con su interpretación.
- E3: Salida completa de `dig +trace` para tres dominios y diagrama de la jerarquía de `tecnm.mx`.
- E4: Capturas de las consultas recursivas y de los 3 pasos iterativos manuales, con las banderas señaladas.
- E5: Respuestas a las preguntas de verificación y análisis final.

Las capturas deben incluir el comando completo ejecutado. Describe cada imagen con un texto o pie de figura para. No se aceptan imágenes sin descripción.

## Notas
- Los registros DNS cambian con el tiempo; tus resultados pueden diferir de los de otras personas. Documenta fecha y resolvedor usado.
- Si un servidor no responde, prueba con otro NS del conjunto o con `dig +tcp`.
- Algunos dominios pueden usar CDN y devolver IP distintas según la ubicación.
- Si la red bloquea consultas directas a servidores raíz o autoritativos, repite la Parte 5 desde una red alternativa y deja constancia.
- Uso de IA: puede apoyar la explicación de conceptos, pero las consultas y evidencias deben ser ejecutadas y capturadas por cada estudiante.

## Instrumento de evaluación: Rúbrica (4 niveles)

| Criterio | Excelente (3) | Bueno (2) | Aceptable (1) | Insuficiente (0) |
|----------|---------------|-----------|---------------|------------------|
| Consultas por tipo de registro | Todos los tipos en los 6 dominios, con tabla completa | Todos los tipos en al menos 5 dominios | Faltan varios tipos o dominios | Consultas incompletas o sin evidencia verificable |
| CNAME y PTR | CNAME y 3 o más PTR interpretados correctamente | PTR/CNAME completos con interpretación parcial | Consultas realizadas sin interpretación | Consultas ausentes o erróneas |
| Análisis con +trace | Identifica todos los niveles y entrega diagrama correcto | Identifica niveles con omisiones menores | Muestra la salida con descripción básica | Salida sin análisis o incorrecta |
| Consultas recursivas e iterativas | Ejecuta ambas, interpreta banderas y explica diferencias con precisión | Ejecuta ambas con explicación adecuada | Ejecuta ambas con explicación básica | Confunde conceptos o no entrega evidencia |
| Evidencias y presentación | Reporte claro, reproducible, comandos y fecha visibles, accesible | Reporte adecuado con detalles menores faltantes | Reporte básico con evidencias poco legibles | Reporte desorganizado o sin evidencias |
| Análisis y reflexión | Conclusiones fundamentadas con riesgos y comparación entre dominios | Conclusiones adecuadas | Conclusiones superficiales | Ausentes o sin relación con la práctica |

## Referencias
1. Mockapetris, P. (1987). *RFC 1034: Domain Names - Concepts and Facilities*. IETF. https://www.rfc-editor.org/rfc/rfc1034
2. Mockapetris, P. (1987). *RFC 1035: Domain Names - Implementation and Specification*. IETF. https://www.rfc-editor.org/rfc/rfc1035
3. Internet Systems Consortium. (2024). *dig - DNS lookup utility, BIND 9 Manual*. https://bind9.readthedocs.io/
4. Liu, C., & Albitz, P. (2006). *DNS and BIND* (5th ed.). O'Reilly Media.
