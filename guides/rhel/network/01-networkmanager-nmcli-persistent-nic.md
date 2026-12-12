---
title: "RHEL 10: configuración persistente de interfaces Ethernet con NetworkManager y nmcli"
date: "2026-12-10"
category: "Infraestructura"
summary: "Diagnóstico, configuración DHCP, activación persistente y recuperación de interfaces Ethernet en RHEL 10 mediante NetworkManager, con procedimientos de verificación y reversión."
tags:
  - Linux
  - RHEL
  - NetworkManager
  - Redes
  - DHCP
  - Infraestructura
  - Automatización
draft: true
canonical_url: null
---

## 1. Introducción

Una instalación de Linux puede detectar correctamente una tarjeta de red sin disponer de una dirección IP utilizable. El reconocimiento del dispositivo por el kernel, la gestión por NetworkManager, la activación de un perfil y la adquisición de parámetros IP son procesos diferentes. Una falla en cualquiera de ellos puede dejar un servidor aislado después de instalarlo o reiniciarlo.

Esta guía organiza el diagnóstico y recuperación de una interfaz Ethernet en RHEL 10, con especial atención a máquinas virtuales y a la preparación de infraestructura para servicios empresariales como WildFly. Una red funcional es un requisito para administrar repositorios, acceder por SSH, conectar aplicaciones con bases de datos y desplegar servicios distribuidos.

No se presupone una causa raíz: una interfaz sin IP puede deberse a un perfil incompatible, falta de enlace, reglas de gestión, DHCP indisponible o restricciones de la red virtual. El procedimiento original aportado constituye la base de esta guía; las ampliaciones y correcciones se contrastaron con las referencias oficiales indicadas al final.

---

## 2. Alcance

Incluye RHEL 10 con NetworkManager y una interfaz Ethernet independiente que debe recibir IPv4 por DHCP. Los derivados Rocky Linux y AlmaLinux con versiones equivalentes pueden utilizar procedimientos similares, previa comprobación de sus paquetes y políticas. No se ha certificado su compatibilidad experimental.

No cubre la configuración de servidores DHCP, bonding, bridges, VLAN, SR-IOV, redes de almacenamiento, direcciones estáticas de producción ni autenticación 802.1X. Si la interfaz forma parte de una de estas topologías, no se debe sustituir su perfil por uno Ethernet simple.

Público objetivo: administradores Linux, ingenieros de infraestructura y desarrolladores con conocimientos básicos de terminal y TCP/IP. Los ejemplos utilizan `ens160` y `Wired connection 1` como nombres ilustrativos; deben sustituirse por los valores reales. Ninguna dirección o salida presentada representa evidencia de un servidor concreto.

---

## 3. Fundamentos técnicos

| Concepto | Responsabilidad |
|---|---|
| NIC | Dispositivo de red físico o virtual presentado al sistema operativo. |
| Device | Interfaz reconocida por el kernel y expuesta a NetworkManager. |
| Connection | Perfil de configuración que puede activarse sobre un dispositivo compatible. |
| UUID | Identificador de un perfil; evita confundir perfiles con nombres repetidos. |
| Carrier | Indicación de enlace en la capa física o virtual. |
| DHCP | Asignación dinámica de parámetros IPv4, potencialmente incluyendo prefijo, rutas y DNS. |
| Gateway | Siguiente salto hacia otras redes; no es necesario para todos los destinos locales. |
| DNS | Resolución de nombres a direcciones mediante los mecanismos configurados. |

NetworkManager administra perfiles y estados de conexión. `nmcli` es su cliente de línea de comandos; las consultas de `ip` reflejan el estado de red del kernel. Un perfil guardado puede existir sin estar activo, y el nombre del perfil no tiene por qué coincidir con el nombre de la interfaz.

El estado administrativo `UP` no prueba que exista enlace ni que DHCP haya entregado una dirección. `LOWER_UP` suele indicar disponibilidad de la capa inferior; tampoco prueba acceso a Internet.

En RHEL 10 se utilizan perfiles keyfile de NetworkManager. Los perfiles persistentes locales suelen residir en `/etc/NetworkManager/system-connections/`; también pueden existir perfiles de ejecución u otras ubicaciones. No se recomienda depender de archivos ifcfg heredados para configurar RHEL 10.

### IPv6

| Método | Interpretación |
|---|---|
| `auto` | Configuración automática mediante anuncios de router y DHCPv6 cuando corresponda. |
| `ignore` | NetworkManager no administra la configuración IPv6 de ese perfil; no garantiza su desactivación. |
| `disabled` | Deshabilita IPv6 para la conexión según el comportamiento de NetworkManager. |

Mantener IPv6 si la red o las aplicaciones lo necesitan. Deshabilitarlo no es una solución genérica para DHCPv4 ni un requisito de WildFly.

---

## 4. Arquitectura de la solución

```mermaid
flowchart TD
    A[Administrador o consola VM] --> B[nmcli]
    B --> C[NetworkManager]
    C --> D[Perfil persistente]
    C --> E[Interfaz Ethernet del kernel]
    E --> F[Switch virtual o físico]
    F --> G[Servidor DHCP]
    F --> H[Gateway y servicios DNS]
    I[systemd] --> C
```

El cliente solicita cambios a NetworkManager; este aplica el perfil a la interfaz y coordina la configuración IP. systemd administra el arranque del servicio. La conectividad depende además de componentes externos que nmcli no puede reparar por sí mismo.

---

## 5. Requisitos técnicos y preparación

| Componente | Versión o requisito | Propósito |
|---|---|---|
| Sistema operativo | RHEL 10 | Plataforma objetivo |
| NetworkManager y nmcli | Versión suministrada por la distribución | Gestión de perfiles |
| iproute | Paquete compatible | Diagnóstico del kernel |
| systemd y journalctl | Instalación estándar | Servicio y registros |
| Bash | Versión instalada | Automatización opcional |
| sudo | Permisos autorizados | Modificación de configuración |
| Consola local o del hipervisor | Acceso independiente de la NIC | Recuperación ante pérdida de SSH |
| DHCP | Disponible en el segmento | Asignación IPv4 |

```bash
cat /etc/os-release
rpm -q NetworkManager iproute
nmcli --version
systemctl status NetworkManager --no-pager
```

Las consultas anteriores no cambian el sistema. Si faltan paquetes, resolver su instalación desde repositorios o medios autorizados; no asumir que un equipo desconectado puede acceder a DNF. En una VM, comprobar que la NIC existe, está conectada al encender y pertenece a la red virtual correcta. NAT y bridge no garantizan por sí mismos que haya DHCP.

**Precaución:** ejecutar las modificaciones desde consola local o consola del hipervisor. Disponer de respaldo y ventana de mantenimiento. No intervenir una NIC de administración remota sin acceso alternativo.

---

## M00 — Inventario inicial y respaldo

### Objetivo y procedimiento

Identificar el dispositivo y registrar el estado previo. Definir las variables en una misma sesión Bash y reemplazar los ejemplos por los nombres reales.

```bash
NIC=ens160
ip -br link
ip link show dev "$NIC"
ip -br address
ip route
nmcli general status
nmcli device status
nmcli -f NAME,UUID,TYPE,DEVICE,STATE connection show
nmcli connection show --active
```

No seleccionar una NIC solo por su nombre aparente: contrastar su función, dirección MAC localmente, enlace y relación con el hipervisor. La columna DEVICE normalmente identifica una asociación activa; un valor vacío no demuestra que el perfil sea incompatible.

Para conservar los perfiles locales y fragmentos de configuración antes de intervenir:

```bash
sudo bash -c 'umask 077; d=$(mktemp -d /root/nm-backup.XXXXXXXX) || exit 1; cp -a /etc/NetworkManager/. "$d/" || exit 1; printf "Backup: %s\n" "$d"'
```

Guardar la ruta mostrada en el registro privado de cambios. Este respaldo no incluye necesariamente perfiles temporales, archivos fuera del directorio ni configuraciones del hipervisor. Si existen, documentarlos por separado. Los keyfiles pueden contener credenciales: no subir el respaldo a Git ni compartirlo sin protección.

### Criterios de aceptación

- NIC identificada inequívocamente.
- Perfiles y conexiones activas inventariados.
- Acceso alternativo y respaldo disponibles antes de modificar.

---

## M01 — Diagnóstico de interfaz y gestión

```bash
ip link show dev "$NIC"
nmcli device show "$NIC"
systemctl is-active NetworkManager
systemctl is-enabled NetworkManager
```

| Estado de NetworkManager | Interpretación y acción |
|---|---|
| connected | Perfil activo; comprobar IPv4, rutas y DNS. |
| disconnected | Dispositivo disponible sin perfil activo; revisar perfiles y autoconexión. |
| unavailable | Puede faltar enlace, firmware u otro requisito; investigar antes de activar. |
| unmanaged | NetworkManager no administra la interfaz; investigar la política aplicable. |

Si NetworkManager no se encuentra activo y es el gestor autorizado del servidor, iniciarlo desde consola:

```bash
sudo systemctl start NetworkManager
```

Si el dispositivo no existe, revisar hardware virtual y registros del kernel (`journalctl -k -b`). No intentar crear una NIC inexistente mediante un perfil. Si falta carrier, corregir primero la conexión física o virtual.

### Recuperar un dispositivo unmanaged

```bash
sudo NetworkManager --print-config
nmcli -f GENERAL device show "$NIC"
sudo nmcli device set "$NIC" managed yes
nmcli device status
```

La última modificación puede no prevalecer sobre reglas estrictas de exclusión. Revisar `unmanaged-devices`, secciones `device` con `managed=0`, reglas udev y cualquier gestor alternativo. No eliminar exclusiones globales ni editar archivos de proveedor bajo `/usr/lib` indiscriminadamente.

Si una política local excluye la NIC por error, corregir únicamente la regla responsable, previo respaldo y autorización. Cuando resulte apropiado para esa configuración, puede utilizarse un fragmento local en `/etc/NetworkManager/conf.d/`:

```ini
[device-ens160-managed]
match-device=interface-name:ens160
managed=1
```

Este ejemplo no anula necesariamente una exclusión estricta `unmanaged-devices`. Si existe, corregir su fuente real. Recargar la configuración y comprobar el resultado:

```bash
sudo nmcli general reload conf
nmcli device status
```

Si la versión instalada requiere otro mecanismo para aplicar una regla concreta, consultar `man NetworkManager.conf` y `man nmcli`; planificar cualquier reinicio del servicio. No modificar políticas de una NIC administrada deliberadamente por otro componente.

**Aceptación:** la NIC existe, está disponible y NetworkManager puede gestionarla; si no, detener el procedimiento y resolver la causa.

---

## M02 — Selección o creación de perfil

### Perfil existente

```bash
nmcli -f NAME,UUID,TYPE,DEVICE connection show
read -r -p 'UUID del perfil confirmado: ' PROFILE_UUID
nmcli connection show uuid "$PROFILE_UUID"
```

Examinar `connection.type`, `connection.interface-name`, restricciones MAC, controlador de bridge/bond y configuración IP. Solo continuar si es un perfil Ethernet independiente destinado a esta NIC. Un perfil sin nombre de interfaz puede ser válido para varias NIC; vincularlo cambia ese comportamiento.

```bash
sudo nmcli connection modify uuid "$PROFILE_UUID" connection.interface-name "$NIC"
```

### Si no existe un perfil adecuado

No crear otro si el existente puede corregirse de manera segura. Si hace falta, crear uno independiente, inicialmente sin autoconexión:

```bash
sudo nmcli connection add type ethernet ifname "$NIC" \
    con-name "ethernet-${NIC}" connection.autoconnect no \
    ipv4.method auto ipv6.method auto
nmcli -f NAME,UUID,TYPE,DEVICE connection show
read -r -p 'UUID del nuevo perfil: ' PROFILE_UUID
nmcli connection show uuid "$PROFILE_UUID"
```

Registrar si se creó un perfil nuevo para poder retirarlo durante una reversión. No asumir que `ens160` es también el nombre del perfil. Si se usa un nombre con espacios, debe citarse, por ejemplo `nmcli connection show 'Wired connection 1'`.

**Aceptación:** UUID seleccionado, tipo correcto y asociación explícita con la NIC, sin afectar perfiles ajenos.

---

## M03 — Configuración de IPv4 e IPv6

### IPv4 por DHCP

```bash
sudo nmcli connection modify uuid "$PROFILE_UUID" ipv4.method auto
nmcli -f ipv4 connection show uuid "$PROFILE_UUID"
```

El método `auto` solicita parámetros dinámicos. No implica eliminar automáticamente todas las direcciones, rutas o DNS manuales existentes. Revisar `ipv4.addresses`, `ipv4.gateway`, `ipv4.routes`, `ipv4.dns`, `ipv4.ignore-auto-routes`, `ipv4.ignore-auto-dns` y `ipv4.never-default`.

Solo si se autorizó un perfil exclusivamente DHCP y se confirmó que no se necesitan parámetros estáticos anteriores:

```bash
sudo nmcli connection modify uuid "$PROFILE_UUID" \
    ipv4.addresses "" ipv4.gateway "" ipv4.routes "" ipv4.dns "" \
    ipv4.dns-search "" ipv4.ignore-auto-routes no \
    ipv4.ignore-auto-dns no ipv4.never-default no
```

No aplicar ese bloque a redes de administración con rutas especiales. Si IPv4 es obligatorio, configurar el criterio de activación:

```bash
sudo nmcli connection modify uuid "$PROFILE_UUID" ipv4.may-fail no
```

Esto evita aceptar como satisfactoria una activación que carezca de la configuración IPv4 requerida; no garantiza que el DHCP funcione.

### IPv6 opcional

Conservar la configuración existente si no hay una razón operativa para cambiarla. En una red dual stack que requiera autoconfiguración:

```bash
sudo nmcli connection modify uuid "$PROFILE_UUID" ipv6.method auto
```

Alternativamente, solo en un laboratorio donde se haya aprobado deshabilitar IPv6 para esa NIC:

```bash
sudo nmcli connection modify uuid "$PROFILE_UUID" ipv6.method disabled
```

No ejecutar ambas alternativas. El método `ignore` del procedimiento original no equivale a deshabilitar IPv6. Verificar con `nmcli -f ipv6.method connection show uuid "$PROFILE_UUID"`.

---

## M04 — Activación y validación inmediata

Desde una consola independiente, activar el perfil directamente. Esta operación puede interrumpir las conexiones actuales y cambiar la IP del equipo.

```bash
sudo nmcli --wait 90 connection up uuid "$PROFILE_UUID" ifname "$NIC"
ip -4 address show dev "$NIC"
nmcli device show "$NIC"
nmcli connection show --active
ip -4 route show
```

No es necesario ejecutar `connection down` de manera rutinaria antes de `up`. Si se requiere un ciclo explícito de desconexión, realizarlo únicamente con acceso alternativo. Una sesión SSH perdida no demuestra que la activación falló: el servidor pudo recibir otra IP.

Resultado esperado: perfil correcto activo sobre la NIC e IPv4 utilizable según el segmento de red. Una dirección link-local por sí sola no constituye evidencia de una concesión DHCP válida. Revisar las opciones DHCP que muestre `nmcli device show` y los registros si es necesario.

### Pruebas por capas

```bash
ip -4 route show default
ip -4 route get 8.8.8.8
ping -c 3 -W 2 8.8.8.8
getent ahostsv4 google.com
```

Los destinos públicos son ejemplos opcionales, sujetos a políticas de salida; preferir el gateway y servicios de prueba autorizados. Usar `ping -I "$NIC"` para vincular una prueba ICMP a la interfaz cuando corresponda. Probar el gateway real si la política permite ICMP. En un sistema con varias NIC, revisar qué interfaz selecciona la ruta; una respuesta por otra NIC no valida la interfaz objetivo.

| Resultado | Interpretación |
|---|---|
| Sin IPv4 | Revisar DHCP, perfil, enlace y registros. |
| IPv4 sin ruta necesaria | Revisar opciones DHCP y política de rutas. |
| IP externa responde y nombre no resuelve | Posible problema de resolución; revisar DNS y NSS. |
| Ping falla | No es prueba concluyente de falta de conectividad: ICMP puede estar filtrado. |
| Nombre resuelto | El mecanismo de resolución funciona para ese nombre; no prueba acceso a todos los servicios. |

Para WildFly, verificar también el destino y puerto autorizados de las dependencias reales; la accesibilidad de Internet no reemplaza una prueba de la aplicación.

---

## M05 — Persistencia y reinicio controlado

```bash
sudo nmcli connection modify uuid "$PROFILE_UUID" connection.autoconnect yes
sudo systemctl enable NetworkManager
nmcli -f connection.id,connection.uuid,connection.interface-name,connection.autoconnect,ipv4.method,ipv6.method connection show uuid "$PROFILE_UUID"
systemctl is-enabled NetworkManager
systemctl is-active NetworkManager
```

`connection.autoconnect yes` permite activar el perfil automáticamente cuando el dispositivo está disponible; otros perfiles compatibles y su prioridad pueden afectar la selección. `systemctl enable` configura el arranque del servicio, pero no sustituye la verificación de que está activo. Confirmar que el perfil se guardó de forma persistente, revisando sus archivos locales como administrador sin exponer secretos.

Si hay perfiles competidores, inventariar sus prioridades y decidir cuál debe activarse. No deshabilitar otros perfiles sin confirmar su función. Si se utiliza `nmcli device set ... managed yes`, comprobar la gestión después de reiniciar: una orden de ejecución no debe considerarse evidencia suficiente de persistencia ante políticas de exclusión.

No reiniciar NetworkManager solo para guardar un cambio de perfil. Reservar un reinicio del servicio para un requisito de configuración concreto y una ventana autorizada.

### Prueba final de arranque

```bash
sudo systemctl reboot
```

El comando interrumpe todos los servicios del equipo. Ejecutarlo únicamente cuando esté autorizado y con acceso a consola. Después del arranque, volver a definir NIC y UUID (las variables de shell no persisten) y verificar:

```bash
NIC=ens160
read -r -p 'UUID del perfil confirmado: ' PROFILE_UUID
systemctl is-active NetworkManager
systemctl is-enabled NetworkManager
nmcli device status
nmcli connection show --active
nmcli -g connection.autoconnect connection show uuid "$PROFILE_UUID"
ip -4 address show dev "$NIC"
ip -4 route show
```

Repetir las pruebas por capas de M04. DHCP puede asignar una IP distinta: persistencia significa recuperación automática de una configuración válida, no garantía de una dirección fija. Para servicios con identidad estable, planificar reservas DHCP o direccionamiento gestionado por el administrador de red.

**Aceptación:** NetworkManager arranca, el perfil esperado se activa sin intervención, la NIC obtiene IPv4 y los servicios de prueba autorizados son accesibles.

---

## M06 — Diagnóstico avanzado

```bash
nmcli connection show --active
journalctl -u NetworkManager -b -n 200 --no-pager
journalctl -k -b --no-pager
nmcli device show "$NIC"
```

La lectura de ciertos registros puede requerir sudo. Buscar transiciones de estado, timeouts DHCP, errores de configuración, falta de carrier y perfiles incompatibles. No publicar registros sin revisar direcciones, nombres, MAC, UUID y datos de infraestructura.

| Problema | Diagnóstico | Acción y verificación |
|---|---|---|
| NIC inexistente | `ip link` y registro del kernel | Corregir hardware/driver; verificar aparición. |
| Sin carrier | `ip link`, consola del hipervisor | Conectar NIC/switch; comprobar enlace. |
| Unmanaged | `NetworkManager --print-config` | Corregir regla autorizada; revisar estado. |
| Perfil no disponible | Inspección por UUID | Corregir restricciones y tipo; activar por UUID. |
| DHCP timeout | Journal y opciones DHCP | Revisar segmento, DHCP y políticas; comprobar concesión. |
| Sin gateway | `ip -4 route` | Revisar DHCP y `never-default`; verificar ruta. |
| DNS falla | `getent`, información DNS del device | Corregir origen DNS autorizado y repetir consulta. |
| Funciona hasta reiniciar | Servicio, perfil, reglas y arranque | Verificar persistencia y perfiles competidores. |
| SSH se pierde | Consola del hipervisor | Validar nueva IP o restaurar perfil anterior. |

Evitar `nmcli device disconnect` / `connect` como solución automática: desconectar interrumpe tráfico y conectar puede elegir o crear un perfil distinto del esperado. Para recuperar una conexión conocida, preferir la activación explícita por UUID.

```mermaid
flowchart TD
    A[NIC sin conectividad] --> B{Existe en kernel?}
    B -->|No| C[Revisar hardware o driver]
    B -->|Si| D{Gestionada y con enlace?}
    D -->|No| E[Revisar reglas y enlace]
    D -->|Si| F[Seleccionar perfil por UUID]
    F --> G[Activar DHCP]
    G --> H{IPv4 valida?}
    H -->|No| I[Revisar DHCP y journal]
    H -->|Si| J[Validar rutas y DNS]
    J --> K[Verificar autoconnect y reinicio]
```

---

## M07 — Automatización de inventario no destructivo

El script `nm-inventory.sh` recopila datos locales sin cambiar perfiles ni reiniciar servicios. Devuelve código 2 para argumentos incorrectos, 3 para dependencias ausentes y 1 si alguna consulta falla. La salida es privada y puede contener información identificable. No ejecutarlo con sudo salvo necesidad justificada.

```bash
#!/usr/bin/env bash
set -euo pipefail

if [[ $# -ne 1 || -z ${1:-} || ${1:-} == -* ]]; then
    printf 'Uso: %s INTERFAZ\n' "$0" >&2
    exit 2
fi
nic=$1
for tool in ip nmcli systemctl; do
    if ! command -v "$tool" >/dev/null 2>&1; then
        printf 'Dependencia ausente: %s\n' "$tool" >&2
        exit 3
    fi
done
if ! ip link show dev "$nic" >/dev/null 2>&1; then
    printf 'Interfaz inexistente o inaccesible: %s\n' "$nic" >&2
    exit 1
fi
rc=0
run() {
    printf '\n=== %s ===\n' "$1"
    shift
    if ! "$@"; then
        printf 'Consulta fallida o estado no satisfactorio\n' >&2
        rc=1
    fi
}
run 'Servicio activo' systemctl is-active NetworkManager
run 'Servicio habilitado' systemctl is-enabled NetworkManager
run 'Estado NIC' nmcli device status
run 'Perfiles' nmcli -f NAME,UUID,TYPE,DEVICE connection show
run 'Conexiones activas' nmcli connection show --active
run 'Detalle NIC' nmcli device show "$nic"
run 'IPv4' ip -4 address show dev "$nic"
run 'Rutas IPv4' ip -4 route show
exit "$rc"
```

Guardar el bloque en un archivo y ejecutar:

```bash
bash -n nm-inventory.sh
bash nm-inventory.sh ens160
```

Para guardar una salida privada sin sobrescribir un archivo existente:

```bash
(umask 077; set -o noclobber; bash nm-inventory.sh ens160 > inventory-private.txt 2>&1)
```

La automatización no modifica perfiles. Un código cero indica que las consultas concluyeron correctamente y los chequeos del servicio fueron satisfactorios; no certifica DHCP ni conectividad. Revisar los resultados de forma explícita.

---

## 6. Respaldo, despliegue y reversión

Aplicar primero en una VM de laboratorio con consola disponible. En producción registrar el cambio, el perfil anterior, el UUID, la configuración del gestor y una prueba de conectividad inicial. Un snapshot de VM puede complementar el respaldo, sujeto a políticas de consistencia y almacenamiento; no sustituye un respaldo independiente.

Si se pierde acceso o se activa un perfil incorrecto, usar la consola. Si se creó un perfil nuevo exclusivamente para este cambio, identificar su UUID y desactivarlo o eliminarlo solo después de comprobar que no es necesario para otros servicios. Para un perfil existente modificado, recuperar su keyfile original desde el respaldo privado, conservando permisos y propietario. Restaurar únicamente archivos afectados y las reglas locales modificadas; no copiar indiscriminadamente todo el directorio sobre una configuración que pudo cambiar entretanto.

Ejemplo de restauración de un archivo individual (sustituir las rutas por las previamente inventariadas, no ejecutar literalmente):

```bash
sudo cp -a -- /root/nm-backup.EXAMPLE/system-connections/example.nmconnection /etc/NetworkManager/system-connections/example.nmconnection
sudo restorecon /etc/NetworkManager/system-connections/example.nmconnection
sudo nmcli connection reload
```

Si se restauraron reglas de gestión, aplicar la recarga pertinente. Activar desde consola el perfil original por UUID y comprobar rutas y acceso. Si se modificó el estado de arranque del servicio, restaurar el estado anterior únicamente si esa es la política autorizada. La reversión puede interrumpir tráfico y no garantiza recuperar una concesión DHCP anterior.

---

## 7. Matriz de validación

| ID | Prueba | Resultado esperado | Estado |
|---|---|---|---|
| T01 | Identificar NIC | Existe en kernel | Pendiente |
| T02 | Gestión y carrier | NIC disponible | Pendiente |
| T03 | Asociación UUID | Perfil compatible seleccionado | Pendiente |
| T04 | Activación | Perfil activo en NIC correcta | Pendiente |
| T05 | DHCP IPv4 | Dirección válida para el segmento | Pendiente |
| T06 | Rutas | Destinos autorizados alcanzables por ruta prevista | Pendiente |
| T07 | Resolución | Nombre de prueba resuelto | Pendiente |
| T08 | IPv6 | Estado conforme a la política | Pendiente |
| T09 | Reinicio | Perfil activo automáticamente | Pendiente |
| T10 | Reversión en laboratorio | Configuración previa restaurada | Pendiente |
| T11 | Script Bash | Sintaxis y manejo de argumentos | Ver informe de generación |

No se dispone de resultados del servidor objetivo. Las salidas descritas son esperadas y no observadas. La prueba de persistencia requiere un reinicio real autorizado.

---

## 8. Operación, seguridad y buenas prácticas

- Separar perfiles de administración, aplicaciones y almacenamiento según la arquitectura.
- Registrar cambios por UUID en documentación privada y utilizar nombres descriptivos.
- Revisar la configuración tras cambiar la NIC virtual, clonar una VM o actualizar paquetes.
- Verificar reservas DHCP, identidad del host y ausencia de conflictos al clonar máquinas.
- Monitorizar estado de interfaz, rutas, resolución y disponibilidad de dependencias empresariales.
- No desactivar SELinux, firewalld ni IPv6 globalmente para solucionar un problema DHCP.
- No publicar keyfiles, capturas de red, direcciones privadas, MAC, UUID reales, nombres internos ni credenciales.
- Mantener respaldos con permisos restrictivos y aplicar cambios en laboratorio antes de producción.
- No utilizar `network.service` ni scripts de red heredados como mecanismo principal de configuración en RHEL 10.

## 9. Referencia rápida

| Actividad | Comando |
|---|---|
| Interfaces | `ip -br link` |
| Estado de dispositivos | `nmcli device status` |
| Perfiles | `nmcli connection show` |
| Perfiles activos | `nmcli connection show --active` |
| Configuración efectiva del gestor | `sudo NetworkManager --print-config` |
| Activar perfil | `sudo nmcli connection up uuid "$PROFILE_UUID" ifname "$NIC"` |
| Dirección IPv4 | `ip -4 address show dev "$NIC"` |
| Rutas | `ip -4 route show` |
| Servicio activo | `systemctl is-active NetworkManager` |
| Arranque automático | `systemctl is-enabled NetworkManager` |
| Registros | `journalctl -u NetworkManager -b -n 200 --no-pager` |

## 10. Checklist operativo

- [ ] Acceso alternativo a consola confirmado.
- [ ] NIC y red virtual verificadas.
- [ ] Estado inicial y perfiles registrados.
- [ ] Respaldo privado generado.
- [ ] Exclusiones de gestión revisadas.
- [ ] UUID y tipo de perfil confirmados.
- [ ] IPv4 DHCP configurado según política.
- [ ] IPv6 revisado según necesidades.
- [ ] Perfil activado y dirección validada.
- [ ] Rutas, DNS y servicios comprobados.
- [ ] Autoconnect y arranque de NetworkManager verificados.
- [ ] Reinicio autorizado y prueba posterior completada.
- [ ] Reversión documentada.
- [ ] Evidencias anonimizadas.

## 11. Conclusiones

La recuperación de una interfaz no depende únicamente de levantarla mediante un comando: requiere comprobar el enlace, la política de gestión, la compatibilidad del perfil y la asignación IP. La persistencia debe validarse después del arranque, diferenciando entre los ajustes guardados y el estado efectivo de ejecución.

El uso de UUID, respaldo previo y activación explícita reduce errores de administración. El procedimiento conserva IPv6 salvo decisión autorizada, evita reinicios innecesarios y separa las pruebas de red de las pruebas de servicio. La validación en RHEL 10 real y en sus derivados continúa pendiente; por ese motivo el documento conserva el estado editorial `draft: true`.

## 12. Referencias técnicas

- [Red Hat Enterprise Linux 10: Configuring and managing networking](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_and_managing_networking/).
- [Red Hat Enterprise Linux 10: Configuring NetworkManager to ignore certain interfaces](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_and_managing_networking/configuring-networkmanager-to-ignore-certain-devices).
- [NetworkManager: nmcli reference](https://networkmanager.dev/docs/api/latest/nmcli.html).
- [NetworkManager: nm-settings-nmcli reference](https://networkmanager.dev/docs/api/latest/nm-settings-nmcli.html).

Consultar también los manuales instalados (`man nmcli`, `man nm-settings-nmcli`, `man NetworkManager.conf`) para confirmar las opciones de la versión suministrada por RHEL. La documentación upstream puede incluir capacidades posteriores a la versión instalada.
