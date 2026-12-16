# Gestión de paquetes en Linux

## Propósito

Un sistema de gestión de paquetes permite instalar, actualizar, consultar y retirar software de forma controlada. El gestor resuelve dependencias, verifica metadatos y, cuando se utilizan repositorios firmados, comprueba la autenticidad e integridad de los paquetes. Para la administración de un servidor, conviene instalar software desde los repositorios de la distribución y mantener un registro de los cambios.

## Conceptos fundamentales

### Paquete

Un paquete es una unidad distribuible de software. Puede contener ejecutables, bibliotecas, archivos de configuración, documentación y metadatos, como nombre, versión, arquitectura, dependencias y scripts que se ejecutan durante la instalación o eliminación. Los scripts de mantenimiento pueden modificar el sistema; por eso se debe instalar software únicamente de fuentes confiables.

Los formatos más habituales incluyen:

| Familia o distribución | Formato habitual | Herramienta de bajo nivel | Gestor de alto nivel común |
|---|---|---|---|
| Debian, Ubuntu y derivadas | `.deb` | `dpkg` | `apt` |
| Fedora, RHEL y derivadas | `.rpm` | `rpm` | `dnf` |
| openSUSE y SUSE Linux Enterprise | `.rpm` | `rpm` | `zypper` |

El formato `.rpm` no es exclusivo de Red Hat: lo usan varias distribuciones. Tampoco se debe asumir que un paquete de una distribución funciona en otra solo porque comparta formato. Puede requerir versiones, rutas, bibliotecas o configuraciones diferentes.

### Gestor de alto y bajo nivel

Las herramientas de alto nivel, como `apt`, `dnf` y `zypper`, consultan repositorios y resuelven dependencias entre paquetes. Las herramientas de bajo nivel, como `dpkg` y `rpm`, trabajan directamente con paquetes locales y la base de datos instalada, pero no resuelven por sí solas todas las dependencias desde repositorios.

Por ejemplo, `apt install` puede descargar e instalar un paquete y sus dependencias; `dpkg -i archivo.deb` instala un archivo local, pero puede dejar dependencias sin satisfacer. En ese caso se utiliza el gestor de alto nivel para resolverlas.

### Repositorio e índices

Un repositorio es una fuente local o remota de paquetes y metadatos, normalmente organizada por distribución, versión, arquitectura y componente. Los índices describen qué versiones están disponibles y qué dependencias tienen. El comando que actualiza esos índices no necesariamente actualiza los programas ya instalados.

Las fuentes deben corresponder a la distribución y versión en uso. Mezclar repositorios de versiones distintas puede causar incompatibilidades, reemplazos inesperados o un sistema difícil de actualizar.

### Fuentes de APT

APT lee su configuración de repositorios desde `/etc/apt/sources.list` y desde archivos bajo `/etc/apt/sources.list.d/`. Se encuentran dos formatos:

- Formato de una línea, normalmente en archivos `.list`.
- Formato deb822, en archivos `.sources`, con campos como `Types`, `URIs`, `Suites`, `Components` y `Signed-By`.

Debian 13 promueve el formato deb822; no se debe interpretar el cambio como que todas las configuraciones antiguas dejaron de funcionar automáticamente. Antes de agregar una fuente externa, se debe comprobar que el proveedor la soporte para la versión instalada y seguir sus instrucciones vigentes. La opción `Signed-By` permite asociar una fuente con un llavero concreto en vez de confiar globalmente en una clave.

### Dependencias y conflictos

Una dependencia es otro paquete, biblioteca o capacidad que un programa necesita. Las dependencias pueden ser obligatorias, recomendadas u opcionales. El gestor intenta seleccionar versiones compatibles y coordinar su instalación.

Un conflicto aparece cuando dos paquetes no pueden instalarse juntos o cuando sus requisitos de versiones no se pueden satisfacer simultáneamente. No todo fallo es un «infierno de DLL»: puede deberse a repositorios mezclados, índices desactualizados, paquetes retenidos o una instalación interrumpida. La resolución automática suele bastar cuando las fuentes están bien configuradas; si propone eliminar componentes importantes, se debe cancelar y revisar el plan.

### Firma e integridad

Los repositorios de las distribuciones publican metadatos firmados o mecanismos equivalentes para que el gestor pueda validar el origen y la integridad de los paquetes. No se debe desactivar la verificación de firmas ni aceptar claves desconocidas sin comprobar su origen. La firma no garantiza que el software sea seguro en todos los sentidos: autentica la procedencia respecto de una clave confiable y permite detectar alteraciones.

## Gestión de paquetes con APT

Los ejemplos siguientes son para Debian, Ubuntu y sistemas derivados que utilizan APT. Los comandos que modifican el sistema requieren privilegios administrativos; revisa la operación propuesta antes de confirmar.

### Consultar y buscar

```bash
apt search nombre
apt show nombre
apt list --installed
apt policy nombre
```

- `apt search` busca paquetes cuyos nombres o descripciones coinciden con el término.
- `apt show` presenta información y dependencias de un paquete disponible.
- `apt list --installed` muestra paquetes instalados.
- `apt policy` permite consultar las versiones disponibles, la versión instalada y su prioridad/origen.

Para consultar qué paquete instaló un archivo o qué archivos pertenecen a un paquete:

```bash
dpkg -S /ruta/al/archivo
dpkg -L nombre
```

### Actualizar índices e instalar actualizaciones

```bash
sudo apt update
apt list --upgradable
sudo apt upgrade
```

`apt update` descarga los índices de los repositorios configurados; no actualiza por sí mismo los paquetes instalados. `apt upgrade` instala las actualizaciones disponibles sin retirar paquetes instalados para resolver cambios. En una actualización que requiera cambiar dependencias o retirar paquetes, APT puede indicar que algunos paquetes no se actualizaron.

`sudo apt full-upgrade` permite cambios más amplios en dependencias y puede retirar paquetes para completar la actualización. Lee cuidadosamente el resumen antes de aceptar, especialmente en servidores. Para cambios de versión de Debian o Ubuntu, sigue la guía oficial de actualización de esa distribución; no basta con ejecutar `full-upgrade`.

### Instalar y verificar

```bash
sudo apt install nombre
apt show nombre
dpkg -s nombre
```

APT presenta el plan de instalación, incluidos paquetes adicionales y espacio requerido. Revisa el resumen antes de confirmar. Si el software proporciona una opción de versión, puede instalarse con `sudo apt install nombre=version`, siempre que esa versión esté disponible en las fuentes configuradas.

### Eliminar y limpiar

```bash
sudo apt remove nombre
sudo apt purge nombre
sudo apt autoremove
```

- `remove` desinstala el paquete, pero puede conservar archivos de configuración del sistema.
- `purge` elimina también los archivos de configuración administrados por el paquete; no necesariamente borra datos creados por la aplicación en otras ubicaciones.
- `autoremove` propone retirar dependencias instaladas automáticamente que ya no son necesarias. Revisa la lista antes de confirmar.

No uses `autoremove` a ciegas en un servidor: revisa si se propone eliminar software que el servicio todavía necesita.

### Paquetes locales y reparación

Para instalar un paquete `.deb` local, es preferible usar APT, que puede obtener dependencias desde los repositorios:

```bash
sudo apt install ./paquete.deb
```

Si se utilizó `dpkg` y una instalación quedó incompleta, primero consulta el estado y luego solicita a APT resolver las dependencias:

```bash
sudo dpkg --configure -a
sudo apt --fix-broken install
```

Estos comandos pueden modificar paquetes. Examina lo que APT propone antes de aceptar. No descargues paquetes aleatorios ni fuerces versiones para ocultar el problema.

## Gestores de otras distribuciones

Los nombres de paquetes y opciones pueden variar entre versiones de una misma distribución. Consulta `man dnf`, `man zypper` o la documentación de la versión instalada.

### Fedora, RHEL y derivadas: DNF

```bash
sudo dnf check-update
sudo dnf search nombre
sudo dnf info nombre
sudo dnf install nombre
sudo dnf upgrade
sudo dnf remove nombre
```

DNF administra paquetes RPM y resuelve dependencias mediante los repositorios habilitados. En Fedora, la actualización integral suele expresarse con `dnf upgrade`; el procedimiento para actualizar la versión principal del sistema depende de la distribución y debe seguir su guía oficial.

### openSUSE y SUSE Linux Enterprise: Zypper

```bash
sudo zypper refresh
zypper search nombre
zypper info nombre
sudo zypper install nombre
sudo zypper update
sudo zypper remove nombre
```

`zypper refresh` actualiza metadatos de repositorios, de manera similar a `apt update`; `zypper update` actualiza paquetes instalados. Revisa las propuestas de cambios antes de confirmar.

### Herramientas de bajo nivel

`rpm -q nombre` consulta si un paquete RPM está instalado y `rpm -ql nombre` enumera sus archivos. `rpm -i archivo.rpm` o `rpm -U archivo.rpm` instalan o actualizan paquetes locales, pero no son el método recomendado para gestionar dependencias en una instalación ordinaria. Usa `dnf` o `zypper` cuando estén disponibles.

## Paquetes de otros ecosistemas

Herramientas como Flatpak y Snap distribuyen aplicaciones con modelos de repositorio y aislamiento propios. No reemplazan necesariamente al gestor de paquetes del sistema: suelen enfocarse en aplicaciones de usuario y pueden mantener dependencias o permisos de forma distinta. Para instalar servicios y componentes base de un servidor, utiliza primero los repositorios y herramientas recomendados por la distribución.

## Flujo de trabajo recomendado

1. Identifica la distribución y versión: `cat /etc/os-release`.
2. Consulta el paquete y su origen antes de instalarlo.
3. Actualiza los índices o metadatos de los repositorios configurados.
4. Instala desde una fuente confiable y revisa las dependencias y acciones propuestas.
5. Comprueba la instalación con el gestor y con la opción de versión o ayuda del programa.
6. Registra cambios relevantes, en especial en servidores, y retira únicamente software que ya no se necesite.

No ejecutes varios gestores a la vez sobre la misma base de datos de paquetes. Espera a que finalice cualquier actualización en curso para evitar bloqueos o estados inconsistentes.

## Errores frecuentes

| Situación | Interpretación o acción inicial |
|---|---|
| El paquete no aparece en la búsqueda | Verifica el nombre, distribución, versión, arquitectura y repositorios habilitados; actualiza los índices. |
| No hay candidato de instalación | Puede que el paquete no esté en las fuentes configuradas o que estas no correspondan a la versión del sistema. No agregues una fuente al azar. |
| Hay dependencias incumplidas | Revisa si hubo una interrupción, repositorios mezclados o paquetes retenidos. Consulta el plan de `apt --fix-broken install` antes de aceptarlo. |
| El gestor informa que otro proceso tiene el bloqueo | Espera a que termine la actualización o identifica la herramienta que lo está usando. No borres archivos de bloqueo ni termines el proceso a la fuerza. |
| La verificación de firma falla | Detén la instalación y verifica la URL, la configuración y las instrucciones oficiales del proveedor. No desactives la verificación. |
| Se propone eliminar muchos paquetes | Cancela, revisa las fuentes, prioridades y dependencias; solicita apoyo antes de continuar en un sistema importante. |

## Actividad breve de comprobación

En una máquina virtual de práctica, identifica la distribución, busca un paquete pequeño disponible en sus repositorios, consulta su descripción y origen, instálalo, verifica su estado y elimínalo. Registra los comandos y distingue en el reporte entre actualización de índices y actualización de paquetes. No uses repositorios externos ni el equipo de producción para este ejercicio.

## Referencias

1. Debian Project. *Debian Handbook: APT*. https://www.debian.org/doc/manuals/debian-handbook/sect.apt-get.en.html
2. Debian Project. *Debian Reference: The Debian package management*. https://www.debian.org/doc/manuals/debian-reference/ch02.en.html
3. DNF Project. *DNF Command Reference*. https://dnf.readthedocs.io/en/latest/command_ref.html
4. openSUSE Project. *Managing software with command line tools*. https://doc.opensuse.org/documentation/leap/reference/html/book-reference/cha-sw-cl.html
5. Debian Project. *Debian 13 (trixie) Release Notes*. https://www.debian.org/releases/trixie/release-notes/






