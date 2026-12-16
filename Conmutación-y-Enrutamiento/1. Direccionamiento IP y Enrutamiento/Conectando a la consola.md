# Conectando a la consola


## Propósito

Esta guía explica cómo establecer una conexión local de consola para acceder a la interfaz de línea de comandos de un router, switch u otro dispositivo de red. La consola es una conexión de administración **fuera de banda**: normalmente permite configurar el equipo sin que este tenga una dirección IP funcional ni conectividad de red.

## Conceptos básicos

### Puerto serial y adaptador

Una comunicación serial transmite bits en secuencia por un canal. Muchos equipos de red ofrecen un puerto de consola serial, aunque el conector físico cambia según el fabricante y el modelo. En una computadora actual puede ser necesario un adaptador USB a serial, que el sistema operativo presenta como un puerto lógico, por ejemplo `COM4` o `/dev/ttyUSB0`.

### Cable de consola

El cable conecta el puerto de la computadora (o el adaptador USB a serial) con el puerto rotulado **Console** del equipo de red. Puede terminar en RJ-45, USB, USB-C u otro conector. La forma del conector no garantiza que sea Ethernet ni que el cable sea compatible: el cableado, la asignación de pines y los niveles eléctricos varían entre modelos.

Utilicen el cable especificado por el fabricante. No conecten un puerto serial RS-232 a un puerto de consola TTL, ni empleen un cable Ethernet común en un puerto de consola RJ-45, a menos que la documentación del dispositivo lo indique. Los niveles eléctricos incorrectos pueden impedir la comunicación o dañar el equipo.

### Emulador de terminal

Un **emulador de terminal serial** es un programa que abre el puerto lógico del adaptador y envía o recibe caracteres según parámetros seriales definidos. PuTTY, `screen`, `picocom` y `minicom` pueden utilizarse según el sistema operativo y la instalación. Kitty es un emulador de terminal de texto, pero no es por sí mismo una herramienta de acceso serial. HyperTerminal es una herramienta heredada y no se recomienda como opción predeterminada en sistemas actuales.

## Requisitos

- Router o switch con acceso autorizado al puerto de consola.
- Cable de consola compatible con el modelo del equipo.
- Adaptador USB a serial, si la computadora no dispone de puerto serial integrado.
- Controlador del adaptador instalado, cuando el sistema operativo lo requiera.
- Emulador de terminal serial.
- Parámetros seriales indicados por el fabricante o por la persona docente.

## Seguridad y buenas prácticas

- Verifiquen la etiqueta **Console** y el manual del equipo antes de conectar el cable.
- No conecten ni desconecten cables en puertos cuya función no conozcan.
- No compartan contraseñas ni capturas que muestren credenciales o configuraciones sensibles.
- No ejecuten el emulador con privilegios elevados como primera solución a un problema de permisos.
- No finalicen procesos de manera forzada para liberar el puerto. Primero identifiquen qué programa lo está usando y ciérrenlo de manera normal.
- Al terminar, cierren la sesión serial y desconecten el cable si así lo indica el procedimiento del laboratorio.

## Parámetros seriales

Para que ambos extremos interpreten los datos igual, configuren:

| Parámetro | Descripción | Valor frecuente en equipos Cisco; confirmar en el manual |
|---|---|---|
| Velocidad | Bits por segundo (baud rate) | 9600 |
| Bits de datos | Bits que forman cada carácter | 8 |
| Paridad | Mecanismo básico de comprobación | Ninguna (N) |
| Bits de parada | Señalización del final de cada carácter | 1 |
| Control de flujo | Regulación de transmisión | Ninguno |

La configuración `9600 8N1` es frecuente, pero no universal. Algunos equipos utilizan otra velocidad, como 115200 baudios. Consulten la etiqueta, el manual o las instrucciones del laboratorio; si la velocidad no coincide, puede no aparecer texto o este puede resultar ilegible.

## Procedimiento

### 1. Conectar el cable

1. Identifiquen el puerto **Console** del router o switch y el conector correspondiente de la computadora o del adaptador.
2. Conecten el cable compatible. Si utilizan un adaptador USB a serial, conéctenlo también a la computadora.
3. Esperen a que el sistema operativo detecte el adaptador. Si no aparece, revisen el controlador y prueben otro puerto USB autorizado.

### 2. Identificar el puerto serial

El puerto debe identificarse después de conectar el adaptador. Si hay varios, comparen la lista antes y después de conectarlo y verifiquen el modelo del adaptador.

#### Windows

1. Abran **Administrador de dispositivos**.
2. Desplieguen **Puertos (COM y LPT)**.
3. Anoten el puerto que corresponde al adaptador, por ejemplo `USB Serial Port (COM4)`. El número puede variar; no supongan que siempre será `COM1`.
4. Si la categoría no aparece, revisen **Otros dispositivos** y el controlador del adaptador.

#### Linux

Consulten los nombres persistentes, si están disponibles:

```bash
ls -l /dev/serial/by-id/
```

También pueden revisar los puertos habituales:

```bash
ls /dev/ttyUSB* /dev/ttyACM* 2>/dev/null
```

Los adaptadores suelen aparecer como `/dev/ttyUSB0` o `/dev/ttyACM0`, pero el nombre puede cambiar. Para ver el evento al conectar el adaptador:

```bash
sudo dmesg --follow
```

Interrumpan la visualización con `Ctrl+C` después de identificarlo. Este comando requiere permisos administrativos solo para leer ciertos registros; no inicia el emulador como administrador.

#### macOS

Consulten los dispositivos seriales disponibles:

```bash
ls /dev/cu.*
```

Los adaptadores pueden aparecer como `/dev/cu.usbserial-...` o `/dev/cu.usbmodem...`. Para una conexión iniciada desde la computadora, normalmente se utiliza el dispositivo `/dev/cu.*` correspondiente al adaptador. El nombre exacto depende del fabricante y del controlador.

### 3. Abrir la sesión serial

Seleccionen una herramienta disponible y configuren el dispositivo identificado y los parámetros seriales del equipo.

#### PuTTY en Windows

1. Abran PuTTY y seleccionen el tipo de conexión **Serial**.
2. En **Serial line**, escriban el puerto identificado, por ejemplo `COM4`.
3. En **Speed**, escriban la velocidad indicada por el fabricante, por ejemplo `9600`.
4. En **Connection > Serial**, configuren `Data bits: 8`, `Stop bits: 1`, `Parity: None` y `Flow control: None`, salvo que el manual indique otros valores.
5. Presionen **Open**. Si aparece una terminal vacía, presionen `Enter` una vez para solicitar el prompt.

#### `screen` en Linux o macOS

Si `screen` está instalado, indiquen tanto el dispositivo como la velocidad. Sustituyan el ejemplo por el puerto real:

```bash
screen /dev/ttyUSB0 9600
```

En macOS, utilicen el nombre real `/dev/cu.*` del adaptador, por ejemplo:

```bash
screen /dev/cu.usbserial-XXXX 9600
```

`screen` suele usar 8 bits, sin paridad y un bit de parada. Confirmen también que el control de flujo esté desactivado o que coincida con los requisitos del equipo. Para cerrar una sesión de `screen`, presionen `Ctrl+A` y luego la tecla de barra inversa; confirmen con `y` cuando lo solicite. No utilicen `screen -r` para iniciar una conexión nueva: esa opción intenta volver a una sesión existente.

#### `picocom` en Linux (alternativa)

Si está instalado, puede iniciarse indicando dispositivo y velocidad:

```bash
picocom --baud 9600 /dev/ttyUSB0
```

Para salir de `picocom`, presionen `Ctrl+A` y después `Ctrl+X`.

### 4. Verificar el acceso

1. Presionen `Enter` una vez y observen si aparece un prompt, un mensaje de inicio o una solicitud de autenticación.
2. Si aparece texto legible, la conexión serial funciona. Inicien sesión únicamente con las credenciales autorizadas por la persona docente.
3. Si la pantalla queda vacía, esperen unos segundos y presionen `Enter` una vez más. Una pantalla vacía no confirma por sí sola que exista conexión.
4. Si el texto es ilegible, desconecten la sesión y verifiquen la velocidad, paridad, bits de datos y bits de parada antes de intentar de nuevo.
5. No realicen cambios de configuración hasta confirmar el equipo y contar con autorización para la práctica.

## Diagnóstico de problemas

| Síntoma | Causas posibles | Comprobación y acción segura |
|---|---|---|
| No aparece ningún puerto nuevo | Adaptador desconectado, controlador ausente, cable defectuoso o adaptador incompatible | Reconecten el adaptador, revisen el Administrador de dispositivos o los nombres `/dev`, y consulten el controlador del fabricante. |
| La herramienta indica que no puede abrir el puerto | Puerto equivocado, sesión usada por otro programa o permisos insuficientes | Confirmen el dispositivo y cierren PuTTY, `screen`, `picocom` u otra herramienta que pudiera tenerlo abierto. En Linux revisen permisos y grupos; soliciten apoyo antes de cambiar permisos. |
| La terminal abre, pero no aparece texto | Equipo apagado, cable en puerto equivocado, velocidad incorrecta o falta de actividad del equipo | Confirmen alimentación y puerto Console, revisen parámetros con el manual y presionen `Enter` una vez. |
| Aparecen caracteres ilegibles | Velocidad o formato serial incorrectos | Comparen baud rate, bits, paridad, parada y control de flujo con el manual. |
| El sistema no permite acceder al dispositivo en Linux | La cuenta no pertenece al grupo que administra puertos seriales | Revisen `ls -l /dev/ttyUSB0` e `id -nG`. El grupo depende de la distribución (por ejemplo, `dialout` o `uucp`); pidan a la persona administradora que ajuste la membresía y vuelvan a iniciar sesión. No otorguen permisos generales a todos los usuarios ni ejecuten toda la aplicación con privilegios elevados. |
| `screen` informa de una sesión existente | Hay una sesión de `screen` anterior o un proceso mantiene abierto el puerto | Revisen `screen -ls`. Si reconocen una sesión propia, recupérenla con `screen -r` o ciérrenla desde esa sesión. Si no reconocen el proceso, consulten a la persona docente; no lo finalicen a la fuerza. |

En Linux o macOS, el comando siguiente puede ayudar a identificar un programa que mantiene abierto un dispositivo; sustituyan el nombre por el puerto correcto:

```bash
lsof /dev/ttyUSB0
```

Si no muestra resultados o no está instalado, no significa necesariamente que el puerto esté libre. Soliciten apoyo antes de finalizar procesos. Eviten terminarlos de forma forzada, especialmente si no conocen el usuario, el comando o el propósito del proceso.

## Cierre de la sesión

1. Guarden la configuración solo si la práctica lo solicita y las instrucciones autorizan hacerlo.
2. Cierren la conexión desde el emulador con su opción de salida. En `screen`, utilicen la secuencia indicada en el procedimiento; en `picocom`, `Ctrl+A` y `Ctrl+X`; en PuTTY, cierren la ventana de sesión.
3. Confirmen que la herramienta ya no mantiene abierto el puerto antes de desconectar el cable.
4. Registren cualquier cambio efectuado en la bitácora de la práctica.

## Evidencia y preguntas de verificación

Incluyan en el reporte una captura de la sesión sin mostrar contraseñas, el sistema operativo, el modelo del adaptador, el nombre del puerto y los parámetros seriales utilizados. Respondan:

1. ¿Qué diferencia hay entre el puerto físico de consola y el nombre lógico que muestra el sistema operativo?
2. ¿Por qué una conexión de consola se considera fuera de banda?
3. ¿Qué síntomas produciría una velocidad serial incorrecta? ¿En qué se diferencian de un puerto o cable equivocado?
4. ¿Por qué un conector RJ-45 no implica que el puerto de consola sea Ethernet?
5. ¿Qué proceso debe seguirse si el puerto está ocupado o la cuenta no tiene permisos?

## Notas

- Esta guía cubre consolas seriales. Algunos equipos modernos tienen consola USB-C o USB-B que puede presentarse como puerto serial, mientras que otros requieren una aplicación o controlador específico; sigan la documentación del fabricante.
- Los nombres de puertos y las herramientas cambian según el sistema operativo, la distribución y el adaptador. Utilicen el dispositivo que realmente detectó su computadora.
- La velocidad de 9600 baudios y el formato 8N1 son ejemplos frecuentes, no valores universales.
- La consola no es una conexión de datos Ethernet y normalmente no requiere configurar una dirección IP en la computadora.

