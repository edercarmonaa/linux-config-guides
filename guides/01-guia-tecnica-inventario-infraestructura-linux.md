---
title: "Inventario técnico de infraestructura Linux: diagnóstico de servidores y virtualización"
date: "2026-12-09"
category: "Infraestructura"
summary: "Procedimiento reproducible para identificar el sistema operativo, CPU, memoria, almacenamiento, arranque, virtualización y red de un host Linux antes de implementar plataformas empresariales."
tags:
  - Linux
  - Debian
  - Infraestructura
  - Virtualización
  - WildFly
  - Bash
draft: false
canonical_url: null
---

## Introducción

Antes de instalar un servidor de aplicaciones Java o configurar un hipervisor es necesario conocer los recursos disponibles y las restricciones del sistema operativo. Un inventario inicial permite establecer una línea base, detectar incompatibilidades y dimensionar futuros servicios sin confundir recursos asignados con capacidad física real.

Esta guía constituye el laboratorio de inventario del Host 02 de WildFly Enterprise Mastery. También puede utilizarse independientemente para inspeccionar servidores Linux, estaciones de trabajo y máquinas virtuales. El procedimiento es de consulta: no requiere `sudo` para las comprobaciones básicas ni modifica la configuración.

---

## Alcance

Se cubren distribución, identidad, kernel, topología de CPU, RAM, dispositivos de bloques, sistemas de archivos, modo de arranque, virtualización y direccionamiento. Se utiliza Debian con systemd como referencia, sin exigir una versión concreta. Otras distribuciones pueden requerir ajustes; los indicadores `vmx` y `svm` son específicos de x86.

No se instala WildFly, Java, KVM ni un hipervisor; tampoco se realizan pruebas de carga, cambios de firmware, auditorías exhaustivas o modificaciones de red. Público objetivo: administradores, desarrolladores e ingenieros con conocimientos básicos de terminal. La capacidad para ejecutar una carga empresarial deberá verificarse posteriormente.

---

## Fundamentos técnicos y arquitectura

Linux expone información a través de interfaces del kernel, archivos virtuales como `/proc` y `/sys`, servicios de administración y utilidades de espacio de usuario. El inventario combina varias perspectivas: el hardware visible, los recursos gestionados por el kernel y los recursos realmente disponibles para aplicaciones.

```mermaid
flowchart TD
    A[Terminal Bash] --> B[Utilidades de inventario]
    B --> C[Metadatos de distribución y systemd]
    B --> D[Kernel procfs y sysfs]
    B --> E[Dispositivos y montajes]
    B --> F[Interfaces de red]
    C --> G[Inventario local]
    D --> G
    E --> G
    F --> G
    G --> H[Evaluación de capacidad y compatibilidad]
```

El flujo es de lectura; el informe no debe publicarse sin revisar identificadores. En un invitado virtual, la topología visible corresponde a recursos expuestos por el hipervisor, no necesariamente al servidor físico. Un contenedor puede ver información del kernel anfitrión y estar limitado por cgroups y namespaces.

---

## Requisitos técnicos

| Componente | Versión o compatibilidad | Propósito | Requerido |
|---|---|---|---|
| Linux | Distribución vigente con procfs y sysfs | Plataforma | Sí |
| Bash | Compatible con funciones y arrays | Script opcional | Sí para automatización |
| coreutils | `cat`, `uname`, `df`, `date` | Identidad y almacenamiento | Sí |
| util-linux | `lscpu`, `lsblk`, `findmnt` | CPU y bloques | Sí |
| procps | `free` | Memoria | Sí |
| iproute2 | `ip` | Red | Sí |
| grep | Expresiones regulares extendidas | Flags CPU | Sí |
| systemd | `hostnamectl`, `systemd-detect-virt` | Identidad y entorno virtual | Según entorno |

No se ha confirmado la versión instalada en el Host 02. Consultar `man` y las opciones `--version` localmente cuando estén disponibles.

---

## M00 — Preparación del entorno

### Objetivo y procedimiento

Abrir una terminal local o una sesión SSH previamente autorizada. Verificar que se está inspeccionando el host correcto antes de registrar resultados. No confundir la terminal de una VM, un contenedor o una sesión remota con el equipo físico.

```bash
for tool in cat uname hostnamectl lscpu free lsblk df grep ip; do
    command -v "$tool" || printf 'No disponible: %s\n' "$tool"
done
```

`command -v` consulta cómo resolvería el shell cada comando. Si falta una herramienta, identificar el paquete correspondiente antes de solicitar autorización de instalación. En Debian puede consultarse el estado de paquetes sin instalar nada:

```bash
dpkg-query -W coreutils util-linux procps iproute2 grep systemd
```

### Criterios de aceptación

Identificar las herramientas disponibles, registrar las ausentes y confirmar el entorno inspeccionado. Un sistema mínimo puede no incluir todas las utilidades; esto no implica un fallo de hardware.

---

## M01 — Distribución, identidad y kernel

### Procedimiento

```bash
cat /etc/os-release
hostnamectl
uname -r
uname -m
```

| Comando | Interpretación |
|---|---|
| `cat /etc/os-release` | Metadatos de distribución, como `ID`, `VERSION_ID` y `PRETTY_NAME` |
| `hostnamectl` | Estado de nombres del host y metadatos disponibles mediante systemd |
| `uname -r` | Release del kernel en ejecución, no versión de la distribución |
| `uname -m` | Arquitectura de máquina que informa el kernel |

`hostnamectl` sin argumentos consulta el estado; no debe confundirse con `hostnamectl set-hostname`, que modifica configuración. Puede mostrar identificadores de máquina y arranque, nombre del host y detalles de hardware que no deben publicarse. Para una consulta más limitada usar `hostnamectl --static` cuando esté disponible o `uname -n` como alternativa.

Si `/etc/os-release` no existe, consultar `/usr/lib/os-release` si está disponible. No es necesario ejecutar o importar el archivo para inspeccionarlo.

### Resultado esperado y aceptación

Identificar la distribución y versión, nombre del host, release del kernel y arquitectura. `x86_64` suele indicar x86 de 64 bits y `aarch64`, ARM de 64 bits. No deducir la arquitectura del hardware físico a partir de un entorno emulado. Si `hostnamectl` falla por ausencia de systemd o D-Bus, utilizar `uname -n` y registrar la limitación.

---

## M02 — Procesador y topología

```bash
lscpu
lscpu -e=CPU,CORE,SOCKET,ONLINE
```

`lscpu` resume arquitectura, CPU lógicas, sockets, núcleos, hilos, cachés y otras características disponibles. `-e` muestra una tabla de CPU con columnas explícitas; `ONLINE` identifica las CPU activas. En sistemas heterogéneos o virtuales, no asumir que la multiplicación de sockets, núcleos e hilos representa fielmente el equipo físico.

| Campo | Utilidad |
|---|---|
| Architecture | Compatibilidad de binarios y herramientas |
| CPU(s) | CPU lógicas visibles, no necesariamente disponibles para el proceso |
| Core(s) per socket | Topología de núcleos informada |
| Thread(s) per core | Hilos por núcleo informados |
| Model name | Modelo informado del procesador |
| Hypervisor vendor | Hipervisor detectado, cuando se expone |

### Verificación y aceptación

Comparar la topología con la configuración de la VM o el inventario físico autorizado. Si existe una discrepancia, conservar ambas perspectivas. En un contenedor, comprobar además límites de CPU; el número visible no garantiza capacidad de ejecución sostenida.

---

## M03 — Memoria RAM y swap

```bash
free -h
cat /proc/meminfo
```

`free` obtiene estadísticas de memoria de `/proc/meminfo`; `-h` utiliza unidades legibles. La columna `available` estima cuánta memoria puede emplearse en nuevas aplicaciones sin recurrir a swap, considerando memoria recuperable. `free` representa memoria inmediatamente libre y no es por sí sola una medida de presión.

| Campo | Significado |
|---|---|
| total | Memoria utilizable que informa el sistema |
| used | Memoria usada según el cálculo de la versión de procps |
| free | Memoria libre |
| buff/cache | Memoria destinada a buffers y cachés |
| available | Estimación de RAM disponible para nuevas cargas |
| Swap | Espacio de intercambio, no equivalente a RAM |

Las unidades binarias KiB, MiB y GiB se basan en potencias de 1024. No confundirlas con kB, MB y GB decimales. En un contenedor con cgroups v2, comprobar los límites aplicables al proceso; la ruta exacta depende de su cgroup y namespace.

```bash
cat /proc/self/cgroup
# Solo si el cgroup aplicable coincide con la raíz visible:
cat /sys/fs/cgroup/memory.max
cat /sys/fs/cgroup/cpu.max
```

`memory.max` expresa bytes o `max`; `cpu.max` contiene cuota y periodo o `max` para una cuota no limitada localmente. También pueden existir límites heredados. No utilizar estos archivos de la raíz como prueba universal de recursos efectivos.

### Criterios de aceptación

Registrar RAM total, disponible y swap. Para WildFly se deberá reservar memoria para el sistema, heap Java, memoria nativa, metaspace y servicios adicionales; no asignar toda la RAM visible a `-Xmx`.

---

## M04 — Discos, particiones y sistemas de archivos

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
df -hT
findmnt --target /
df -hT /
df -i /
```

`lsblk` describe la jerarquía de dispositivos de bloques. `-o` selecciona columnas: nombre, tamaño, tipo de dispositivo, sistema de archivos y puntos de montaje. `MOUNTPOINTS` requiere una versión que admita esa columna; consultar `lsblk --help` y utilizar `MOUNTPOINT` como alternativa si fuese necesario, sabiendo que puede omitir montajes adicionales.

`df` consulta capacidad y uso de sistemas de archivos montados; `-h` presenta unidades legibles y `-T` muestra el tipo de filesystem. `findmnt --target /` identifica el montaje que contiene la raíz. `df -i` consulta el uso de inodos cuando el filesystem proporciona esa información.

| Perspectiva | Herramienta | Qué no demuestra |
|---|---|---|
| Dispositivos y particiones | `lsblk` | Espacio libre real en cada filesystem |
| Filesystems montados | `df -hT` | Capacidad de discos sin montar |
| Relaciones de montaje | `findmnt` | Rendimiento del dispositivo |
| Inodos | `df -i` | Latencia o IOPS |

LVM, RAID, cifrado, almacenamiento thin provisioned y discos virtuales introducen capas adicionales. Evitar sumar indiscriminadamente tamaños de discos, particiones y volúmenes lógicos. `tmpfs` usa memoria y posiblemente swap; no es un disco físico. La columna `Avail` puede excluir bloques reservados.

### Aceptación

Identificar el filesystem raíz, capacidad disponible y posibles volúmenes para aplicaciones, registros y respaldos. La capacidad de escritura real debe considerar cuotas y permisos. No se ejecutan `mkfs`, `fdisk`, cambios LVM ni montajes.

---

## M05 — Modo de arranque

```bash
if [ -d /sys/firmware/efi ]; then
    echo 'UEFI detectado'
else
    echo 'UEFI no detectado; verificar entorno'
fi
```

`[ -d ruta ]` comprueba la existencia de un directorio. Cuando el kernel expone `/sys/firmware/efi`, hay evidencia de arranque EFI. Su ausencia suele corresponder a un arranque BIOS tradicional en un PC x86, pero también puede obedecer a restricciones del entorno, arquitectura o configuración del kernel. Por tanto, no se debe afirmar automáticamente que todo sistema sin esa ruta usa Legacy BIOS.

UEFI no significa necesariamente Secure Boot activo, ni la presencia de GPT demuestra por sí sola el modo de arranque. Si se necesita revisar Secure Boot, utilizar una herramienta apropiada como `mokutil --sb-state` cuando esté instalada y sea compatible.

### Aceptación

Registrar UEFI detectado o no detectado. Si es imprescindible conocer el firmware real, contrastar con la configuración de la máquina física o virtual. No cambiar firmware, particiones ni parámetros de arranque durante este inventario.

---

## M06 — Virtualización y capacidad de hipervisor

### Fundamentos

La capacidad de CPU para virtualización, el hecho de ejecutar Linux dentro de una VM y la posibilidad de iniciar invitados son tres cuestiones diferentes. Intel VT-x utiliza el indicador `vmx` y AMD-V el indicador `svm` en x86.

El comando original es:

```bash
grep -Eoc '(vmx|svm)' /proc/cpuinfo
```

`-E` activa expresiones regulares extendidas, `-o` solicita solo coincidencias y `-c` cuenta líneas coincidentes; con `-c` no se obtiene un recuento de todas las ocurrencias. El resultado suele relacionarse con las entradas de CPU lógica que exponen esas extensiones, pero la expresión original no está restringida al campo `flags` ni a palabras completas. No representa cantidad de máquinas virtuales, núcleos físicos ni rendimiento.

Una consulta más precisa en x86 es:

```bash
grep -Ec '^flags[[:space:]]*:.*[[:space:]](vmx|svm)([[:space:]]|$)' /proc/cpuinfo
```

Un valor superior a cero indica que alguna línea de flags expone dichas extensiones; cero significa que no se encontraron coincidencias. `grep` devuelve 1 si no encuentra coincidencias y 2 en caso de error. En ARM este método no es aplicable.

```bash
systemd-detect-virt
ls -l /dev/kvm
```

`systemd-detect-virt` identifica entornos virtualizados conocidos, si está disponible; `none` con código 1 indica que no detectó virtualización, no una garantía absoluta de hardware físico. `/dev/kvm` es una interfaz de acceso a KVM: su presencia y los permisos aparentes son indicios, pero solo una prueba autorizada de apertura e inicialización confirma el acceso efectivo. La ausencia puede deberse a módulos no cargados, restricciones o falta de soporte.

```mermaid
flowchart TD
    A[Identificar arquitectura] --> B{Es x86}
    B -->|Si| C[Consultar flags vmx o svm]
    B -->|No| D[Usar comprobaciones propias de arquitectura]
    C --> E[Detectar entorno virtual]
    D --> E
    E --> F[Revisar disponibilidad de KVM]
    F --> G[Registrar evidencias y limitaciones]
    G --> H[Prueba funcional autorizada posterior]
```

| Evidencia | Interpretación prudente |
|---|---|
| Flags presentes | Extensiones x86 visibles al kernel |
| Flags ausentes | No visibles; revisar firmware, hipervisor o arquitectura |
| VM detectada | Se identificó un entorno invitado |
| `/dev/kvm` presente | Interfaz expuesta; falta comprobar acceso funcional |

### Criterios de aceptación

Registrar arquitectura, flags si aplican, entorno detectado y presencia de `/dev/kvm`. No instalar ni cargar módulos, habilitar virtualización anidada ni modificar permisos automáticamente. Para un host exclusivamente destinado a WildFly, KVM no es requisito de ejecución de Java; es relevante si se alojarán máquinas virtuales.

---

## M07 — Interfaces y direccionamiento de red

```bash
ip -br address
ip -br link
ip route show
ip -6 route show
```

`ip` pertenece a iproute2. `-br` genera una salida breve; `address` muestra interfaces y direcciones IPv4/IPv6, mientras `link` muestra datos de enlace. Las rutas permiten entender la salida prevista hacia otras redes, pero no prueban conectividad extremo a extremo. El estado `UP` tampoco garantiza que un servicio remoto sea alcanzable.

| Elemento | Interpretación |
|---|---|
| `lo` | Loopback local |
| `UP` | Estado informado de la interfaz |
| Dirección y prefijo | Configuración de capa IP |
| Ruta por defecto | Siguiente salto para destinos sin ruta más específica, si existe |

### Aceptación y seguridad

Identificar interfaces relevantes y direccionamiento para futuros servicios. No publicar IP reales, MAC, rutas internas, nombres de interfaces reveladores ni detalles de VPN. No cambiar direcciones ni ejecutar escaneos de red. La comprobación de DNS, firewall y puertos de WildFly corresponde a una etapa posterior.

---

## M08 — Inventario consolidado original

El siguiente bloque reproduce el procedimiento proporcionado. Se conserva su propósito como diagnóstico inicial; la inferencia de Legacy BIOS y el conteo de virtualización deben interpretarse según M05 y M06. Los encabezados son etiquetas informativas, no ejecutan ninguna acción de administración.

```bash
echo "=== WILDFLY ENTERPRISE MASTERY ==="
echo "=== HOST 02 - LINUX INVENTORY ==="
echo "=== SISTEMA OPERATIVO ==="
cat /etc/os-release
echo "=== HOSTNAME ==="
hostnamectl
echo "=== KERNEL ==="
uname -r
echo "=== PROCESADOR ==="
lscpu
echo "=== MEMORIA RAM ==="
free -h
echo "=== DISCOS Y PARTICIONES ==="
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
echo "=== SISTEMAS DE ARCHIVOS ==="
df -hT
echo "=== MODO DE ARRANQUE ==="
if [ -d /sys/firmware/efi ]; then
    echo "UEFI"
else
    echo "Legacy BIOS"
fi
echo "=== VIRTUALIZACION ==="
grep -Eoc '(vmx|svm)' /proc/cpuinfo
echo "=== INTERFACES DE RED ==="
ip -br address
echo "=== FIN DEL DIAGNOSTICO ==="
```

La última línea indica que el bloque llegó a su final, no que todos los comandos hayan funcionado. Revisar mensajes de error. Para uso repetido, se recomienda el script del siguiente módulo, que registra fallos explícitamente y omite direccionamiento por defecto.

---

## M09 — Automatización reutilizable

Guardar el siguiente código como `inventario-linux.sh`. No necesita permisos de administrador. El modo predeterminado omite nombre real, direcciones y detalles de dispositivos y montajes; no garantiza anonimización completa. `--full` incluye esos datos para uso interno autorizado. El script solo escribe en stdout y stderr; una redirección solicitada por el operador puede crear archivos.

```bash
#!/usr/bin/env bash
set -euo pipefail
export LC_ALL=C
full=0
failures=0
if (( $# > 1 )); then
    printf 'Uso: %s [--full|--help]\n' "$0" >&2
    exit 2
fi
case "${1:-}" in
    '') ;;
    --full) full=1 ;;
    --help) printf 'Uso: %s [--full|--help]\n' "$0"; exit 0 ;;
    *) printf 'Argumento desconocido\n' >&2; exit 2 ;;
esac
section() { printf '\n=== %s ===\n' "$1"; }
run() {
    local rc
    if ! command -v "$1" >/dev/null 2>&1; then
        printf 'No disponible: %s\n' "$1" >&2
        failures=$((failures + 1))
        return 0
    fi
    if "$@"; then
        return 0
    else
        rc=$?
        printf 'Fallo: %s (codigo %s)\n' "$1" "$rc" >&2
        failures=$((failures + 1))
    fi
}
section 'WILDFLY ENTERPRISE MASTERY / HOST 02'
run date -u '+%Y-%m-%dT%H:%M:%SZ'
section 'SISTEMA OPERATIVO'
if [[ -r /etc/os-release ]]; then
    run cat /etc/os-release
else
    run cat /usr/lib/os-release
fi
section 'HOSTNAME'
if (( full )); then
    if command -v hostnamectl >/dev/null && hostnamectl --static; then
        :
    else
        run uname -n
    fi
else
    printf 'host-02 (identificador ilustrativo)\n'
fi
section 'KERNEL Y ARQUITECTURA'
run uname -r
run uname -m
section 'CPU'
run lscpu
section 'MEMORIA'
run free -h
section 'ALMACENAMIENTO'
if (( full )); then
    run lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
    run df -hT
else
    printf 'Inventario de dispositivos y montajes omitido\n'
    run df -h --output=size,used,avail,pcent / 
fi
section 'ARRANQUE'
if [[ -d /sys/firmware/efi ]]; then
    printf 'UEFI detectado\n'
else
    printf 'UEFI no detectado; verificar entorno\n'
fi
section 'VIRTUALIZACION'
arch=$(uname -m)
case "$arch" in
    x86_64|i?86)
        if count=$(grep -Ec '^flags[[:space:]]*:.*[[:space:]](vmx|svm)([[:space:]]|$)' /proc/cpuinfo); then
            printf 'Lineas con extensiones visibles: %s\n' "$count"
        else
            rc=$?
            if (( rc == 1 )); then
                printf 'Extensiones x86 no detectadas\n'
            else
                printf 'Error al consultar flags\n' >&2
                failures=$((failures + 1))
            fi
        fi ;;
    *) printf 'Prueba vmx/svm no aplicable a %s\n' "$arch" ;;
esac
if command -v systemd-detect-virt >/dev/null; then
    if virt=$(systemd-detect-virt); then
        printf 'Entorno detectado: %s\n' "$virt"
    else
        rc=$?
        if (( rc == 1 )) && [[ "$virt" == none ]]; then
            printf 'Virtualizacion no detectada\n'
        else
            printf 'Deteccion inconclusa (codigo %s)\n' "$rc" >&2
            failures=$((failures + 1))
        fi
    fi
else
    printf 'systemd-detect-virt no disponible; entorno no evaluado\n'
fi
if [[ -c /dev/kvm ]]; then
    printf '/dev/kvm presente; acceso funcional no probado\n'
else
    printf '/dev/kvm no visible\n'
fi
section 'RED'
if (( full )); then
    run ip -br address
else
    printf 'Direccionamiento omitido\n'
fi
section 'FIN DEL DIAGNOSTICO'
printf 'Fallos registrados: %s\n' "$failures"
if (( failures > 0 )); then exit 1; fi
```

### Ejecución y verificación

```bash
bash -n inventario-linux.sh
bash inventario-linux.sh --help
bash inventario-linux.sh
bash inventario-linux.sh --full
```

El código 0 indica que las comprobaciones obligatorias ejecutadas no reportaron fallos; no certifica la idoneidad del host. El código 1 registra fallos de consulta y el código 2 indica argumentos incorrectos. Una comprobación opcional no disponible puede quedar sin evaluar.

Para conservar evidencia local sin sobrescribir informes anteriores, utilizar un directorio privado y `mktemp`:

```bash
umask 077
report=$(mktemp ./inventario-host02.XXXXXX)
bash inventario-linux.sh --full > "$report" 2>&1
printf 'Informe local: %s\n' "$report"
```

La redirección crea contenido local; conservar el informe exclusivamente en almacenamiento autorizado. Si la ejecución falla, revisar el informe parcial y el código de salida. Eliminar el archivo solo conforme a la política de retención. El script no instala dependencias ni modifica parámetros.

---

## Ambientes, estructura y gestión de evidencias

Una organización opcional para el laboratorio es:

```text
inventory/
├── scripts/
│   └── inventario-linux.sh
├── docs/
│   └── guia-tecnica-inventario-infraestructura-linux.md
└── evidence/
    └── README.md
```

`evidence/` debe contener instrucciones de custodia, no informes sensibles en un repositorio público. Almacenar las salidas privadas fuera del repositorio o en un sistema aprobado. Separar los inventarios DEV, TEST, QA y PROD mediante identificadores ficticios y registrar las fechas. Comparar capacidad y versiones entre entornos sin reutilizar credenciales.

## Diagnóstico de problemas

| Síntoma | Causa posible | Diagnóstico y solución | Verificación |
|---|---|---|---|
| `hostnamectl` no conecta con bus | systemd no operativo o contenedor | Usar `uname -n`; confirmar entorno | Nombre obtenido sin cambiarlo |
| `lsblk` columna desconocida | util-linux antiguo | Consultar `lsblk --help`; usar `MOUNTPOINT` | Columnas disponibles |
| `free` no encontrado | procps ausente | Consultar `/proc/meminfo`; solicitar instalación si procede | RAM identificada |
| `df` lento | Montaje remoto no responde | Limitar consulta a `df -hT /`; investigar montaje autorizado | Salida de filesystem raíz |
| UEFI no detectado | BIOS, sysfs restringido u otra causa | Contrastar firmware | Modo confirmado o inconcluso |
| Flags x86 ausentes | Extensiones ocultas o desactivadas | Revisar arquitectura y configuración autorizada | Evidencias registradas |
| `/dev/kvm` ausente | Módulos, entorno o soporte | Revisar hipervisor y documentación del host | Estado registrado |
| `ip` ausente | iproute2 no instalado | Consultar paquetes y solicitar autorización | Herramienta disponible o limitación registrada |

No adjudicar causa raíz a partir de una única salida. No desactivar controles de seguridad para obtener más información.

---

## Pruebas y validación

| ID | Prueba | Resultado esperado | Estado |
|---|---|---|---|
| T01 | `bash -n inventario-linux.sh` | Código 0 | Ejecutada en entorno auxiliar |
| T02 | `--help` | Ayuda y código 0 | Ejecutada en entorno auxiliar |
| T03 | Argumento no válido | Código 2 | Ejecutada en entorno auxiliar |
| T04 | Ejecución predeterminada | Omite direccionamiento y hostname real | Ejecutada en entorno auxiliar |
| T05 | Inventario completo en Host 02 | Datos reales revisados localmente | Pendiente |
| T06 | Comparar recursos con hipervisor | Concordancia o discrepancias justificadas | Pendiente |
| T07 | Validación funcional de KVM, si aplica | Acceso y ejecución autorizados | Pendiente |
| T08 | Revisión de informe antes de publicar | Sin identificadores sensibles | Pendiente para resultados reales |

Las pruebas auxiliares no equivalen a ejecutar los comandos en Host 02. No se incluyen salidas reales del equipo del usuario ni se afirma que esté preparado para producción.

---

## Respaldo, despliegue y reversión

El bloque de diagnóstico no cambia configuración y no requiere restauración de servicios. Si se guarda el script, se puede versionar de manera independiente; comprobar su contenido antes de ejecutarlo. Si se generan informes, establecer permisos privados y retención. Si una consulta provoca lentitud por montajes remotos, interrumpirla y limitar el alcance. Cualquier instalación de paquetes, configuración de hipervisor o cambio de red requiere un procedimiento separado con respaldo y reversión.

## Operación y mantenimiento

Repetir el inventario tras actualizaciones de kernel, cambios de memoria o CPU, ampliaciones de almacenamiento, migraciones de VM o modificaciones de red. Comparar fechas, versiones y capacidad disponible; una variación no implica por sí sola un incidente. Mantener el script alineado con las opciones de las utilidades instaladas y validar cambios primero en ambientes no productivos.

## Seguridad y anonimización

Los inventarios pueden revelar topología, versiones vulnerables, identificadores, rutas de montaje, nombres de equipos y direcciones. El modo reducido del script minimiza algunas categorías, pero todavía informa kernel, CPU y RAM. Revisar también esas características antes de publicar. Los nombres `host-02` y `example.com`, y las direcciones de ejemplo como `192.0.2.10`, son ficticios. No adjuntar salidas originales a un blog público ni compartir secretos. No ampliar privilegios únicamente para completar un campo del inventario.

---

## Referencia rápida de comandos

| Actividad | Comando | Propósito |
|---|---|---|
| Distribución | `cat /etc/os-release` | Identificación del SO |
| Identidad | `hostnamectl --static` | Nombre estático |
| Kernel | `uname -r` | Release activo |
| Arquitectura | `uname -m` | Arquitectura visible |
| CPU | `lscpu` | Topología |
| Memoria | `free -h` | RAM y swap |
| Bloques | `lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS` | Jerarquía y montajes |
| Filesystem | `df -hT /` | Capacidad de raíz |
| Arranque | `test -d /sys/firmware/efi` | Indicio EFI |
| Entorno | `systemd-detect-virt` | Virtualización detectada |
| Red | `ip -br address` | Direccionamiento |

## Checklist operativo

- [ ] Confirmar identidad y contexto del host.
- [ ] Verificar dependencias disponibles.
- [ ] Registrar distribución, kernel y arquitectura.
- [ ] Registrar CPU y RAM disponible.
- [ ] Identificar almacenamiento y filesystem raíz.
- [ ] Evaluar modo de arranque con sus limitaciones.
- [ ] Diferenciar extensiones CPU, entorno virtual y capacidad KVM.
- [ ] Revisar interfaces y direccionamiento local.
- [ ] Registrar fallos y verificaciones pendientes.
- [ ] Anonimizar evidencia antes de compartirla.
- [ ] Evaluar requisitos de Java y WildFly en una etapa posterior.

## Buenas prácticas y conclusiones

El inventario constituye una línea base, no una certificación de rendimiento, seguridad ni compatibilidad. Una implementación empresarial debe considerar límites de recursos, crecimiento de logs, dependencias del JDK, requisitos de la versión de WildFly y pruebas de conectividad. La lectura combinada de `lscpu`, `free`, `lsblk`, `df` y herramientas de virtualización permite fundamentar decisiones sin modificar el sistema. Evitar inferir capacidad física desde invitados o contenedores y conservar separadamente los resultados esperados de las evidencias reales.

## Referencias técnicas

Fuentes consultadas para verificar semántica de systemd y flags x86:

- [systemd: os-release](https://freedesktop.org/software/systemd/man/latest/os-release.html)
- [systemd: hostnamectl](https://freedesktop.org/software/systemd/man/latest/hostnamectl.html)
- [systemd: systemd-detect-virt](https://www.freedesktop.org/software/systemd/man/latest/systemd-detect-virt.html)
- [Linux Kernel: x86 Feature Flags](https://kernel.org/doc/html/latest/arch/x86/cpuinfo.html)
- [KVM: FAQ](https://linux-kvm.org/page/FAQ)

Para las opciones específicas de las versiones instaladas, consultar las páginas locales `man lscpu`, `man lsblk`, `man free`, `man df`, `man ip`, `man grep` y `man findmnt`. Su disponibilidad en Host 02 no se ha comprobado.
