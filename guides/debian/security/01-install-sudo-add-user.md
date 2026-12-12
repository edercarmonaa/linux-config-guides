---
title: "Debian y Ubuntu: instalación de sudo y asignación segura de privilegios administrativos"
date: "2026-12-11"
category: "Infraestructura"
summary: "Procedimiento reproducible para instalar sudo, autorizar usuarios locales, validar la política de elevación de privilegios y recuperar el acceso administrativo sin reinicios innecesarios."
tags:
  - Linux
  - Debian
  - Ubuntu
  - Seguridad
  - Administración de sistemas
  - sudo
draft: true
canonical_url: null
---

## Introducción

En una instalación mínima de Linux, la herramienta `sudo` puede no estar disponible o la cuenta creada durante la instalación puede carecer de autorización administrativa. El objetivo de esta guía es establecer una ruta de administración basada en cuentas individuales, evitando trabajar permanentemente como `root`.

La instalación de un paquete, la pertenencia a un grupo y la autorización efectiva son tres condiciones diferentes. Deben verificarse por separado. La pertenencia al grupo `sudo` concede normalmente acceso administrativo completo en Debian y Ubuntu, no un conjunto limitado de tareas.

---

## Alcance

- Debian y Ubuntu Server con APT y cuentas locales; derivados únicamente si conservan una política compatible.
- Instalaciones físicas o virtuales, con acceso autorizado a consola o SSH.
- Público: administradores, desarrolladores y operadores con conocimientos básicos de Linux.
- No cubre recuperación de contraseñas, autenticación centralizada LDAP/SSSD, políticas corporativas remotas ni contenedores sin elevación permitida.
- Los ejemplos emplean la cuenta ficticia `usuario` y la dirección documental `192.0.2.10`. Sustituirlas por valores reales únicamente en el entorno privado.
- Estado experimental: procedimiento no ejecutado en un servidor Debian/Ubuntu de destino.

## Fundamentos técnicos

| Componente | Responsabilidad |
|---|---|
| `root` | Cuenta con UID 0; administración completa en un sistema convencional. |
| `sudo` | Ejecuta comandos bajo otra identidad cuando la política y autenticación lo permiten. |
| Grupo `sudo` | Grupo suplementario habitualmente autorizado para administración completa. |
| `/etc/sudoers` | Política principal del complemento sudoers. |
| `/etc/sudoers.d/` | Políticas adicionales si están incluidas desde el archivo principal. |
| PAM | Autenticación y controles de cuenta según la configuración local. |
| NSS | Resolución de usuarios y grupos, locales o externos. |
| `visudo` | Edición con bloqueo y comprobación sintáctica de políticas. |

Los grupos suplementarios forman parte de las credenciales de cada proceso. Modificar la base de cuentas no actualiza automáticamente los procesos ya iniciados. Por eso `id usuario` puede mostrar una membresía nueva mientras `id`, ejecutado en una sesión antigua, todavía no la muestra.

`sudo` suele solicitar la contraseña de la cuenta que invoca el comando, no la de root; la política puede cambiar este comportamiento o reutilizar una autenticación reciente. La autenticación no sustituye la autorización.

## Arquitectura de la solución

```mermaid
flowchart TD
    A[Usuario autenticado] --> B[Invocación de sudo]
    B --> C[Política sudoers]
    C --> D{Autorización permitida}
    D -->|No| E[Acceso denegado]
    D -->|Sí| F[Autenticación según política]
    F --> G{Autenticación válida}
    G -->|Sí| H[Ejecución con identidad autorizada]
    G -->|No| E
    H --> I[Registro según configuración]
    J[Grupos resueltos por NSS] --> C
```

La regla de grupo vincula la identidad del usuario con la política. Los registros disponibles dependen del complemento y de la configuración de auditoría; no debe asumirse que se registra el contenido completo de cada sesión.

## Requisitos técnicos

| Componente | Versión o condición | Propósito | Requerido |
|---|---|---|---|
| Debian / Ubuntu | Versión mantenida, verificar localmente | Sistema objetivo | Sí |
| APT | Incluido en la distribución | Gestión de paquetes | Sí |
| sudo | Paquete/proveedor compatible con sudoers | Elevación autorizada | Sí |
| adduser o passwd | Herramientas de administración local | Membresía de grupos | Sí |
| Bash | Disponible para script opcional | Diagnóstico | Opcional |
| Consola o SSH | Acceso administrativo autorizado | Recuperación y pruebas | Sí |

En versiones que empleen una implementación alternativa como sudo-rs, revisar el proveedor instalado y sus opciones antes de sustituir paquetes. No reemplazar una implementación funcional únicamente para seguir esta guía.

---

## M00 — Preparación e inventario

### Objetivo

Confirmar el entorno y conservar una vía de recuperación antes de realizar cambios.

### Procedimiento

Desde una cuenta autorizada, abrir una sesión administrativa existente. Si root tiene contraseña habilitada y se permite su uso, ejecutar:

```bash
su -
```

Si root está bloqueado (habitual en Ubuntu), utilizar otra cuenta administrativa autorizada o la consola de recuperación aprobada. No habilitar root por SSH para resolver esta situación. Si no hay ninguna vía administrativa autorizada, detener el procedimiento.

```bash
id -u
cat /etc/os-release
command -v sudo || true
getent passwd usuario
getent group sudo
id usuario
```

`id -u` debe devolver `0` para los pasos administrativos. Confirmar que la cuenta es la correcta y que es local; comprobar su entrada en `/etc/passwd` antes de usar herramientas de modificación local. Si se administra remotamente, mantener la sesión administrativa abierta y disponer de consola alternativa.

### Criterios de aceptación

- Cuenta objetivo existente, autorizada para recibir privilegios completos.
- Acceso administrativo de recuperación comprobado.
- Estado inicial de paquetes y membresías registrado de forma privada.

## M01 — Instalación del paquete

### Objetivo y procedimiento

Como root, actualizar los índices e instalar el paquete si falta:

```bash
apt update
apt install sudo
```

`apt update` actualiza metadatos, no actualiza automáticamente todos los paquetes instalados. Revisar errores y advertencias antes de continuar. La variante `apt install sudo -y` confirma automáticamente las preguntas de APT; usarla solo si las acciones previstas están autorizadas. No desactivar la verificación de firmas para solventar problemas de repositorios.

Las fuentes pueden estar en `/etc/apt/sources.list`, archivos `.list` o archivos deb822 `.sources` dentro de `/etc/apt/sources.list.d/`.

### Verificación

```bash
command -v sudo
sudo --version
dpkg -s sudo
```

La ruta habitual es `/usr/bin/sudo`. Si existe otro proveedor funcional, identificarlo con `dpkg -S /usr/bin/sudo` y revisar la documentación correspondiente; la ausencia del paquete clásico no demuestra por sí sola ausencia del comando.

### Aceptación

Comando disponible y versión identificada, sin errores de instalación pendientes.

## M02 — Validación y respaldo de sudoers

### Fundamentos

La regla estándar suele ser:

```sudoers
%sudo ALL=(ALL:ALL) ALL
```

| Elemento | Interpretación |
|---|---|
| `%sudo` | Grupo de usuarios sudo. |
| Primer `ALL` | Hosts cubiertos por la regla. |
| `(ALL:ALL)` | Identidades de usuario y grupo de destino permitidas. |
| Último `ALL` | Todos los comandos. |

Esta autorización equivale prácticamente a control administrativo completo. No asignarla a cuentas de servicio o aplicaciones por comodidad.

### Procedimiento

Como root, comprobar la política actual antes de editar:

```bash
visudo -c
```

Si existe un error, conservar la sesión root y corregirlo antes de delegar permisos. Si la política es válida pero no existe una regla adecuada, confirmar primero que su ausencia no sea deliberada.

Crear respaldo privado antes de cualquier edición:

```bash
umask 077
BACKUP=$(mktemp -d /root/sudo-policy.XXXXXXXX)
cp -a /etc/sudoers "$BACKUP/"
if [ -d /etc/sudoers.d ]; then
    cp -a /etc/sudoers.d "$BACKUP/"
fi
printf 'Respaldo: %s\n' "$BACKUP"
```

Conservar la ruta para recuperación. Los archivos pueden incluir información sensible. Si la regla ya existe y está autorizada, no modificar nada. Si se requiere editar el archivo principal:

```bash
visudo
```

Para solicitar nano como editor, si está instalado y permitido por la política:

```bash
EDITOR=nano visudo
```

No ejecutar `nano /etc/sudoers` directamente. Para una política separada, usar `visudo -f /etc/sudoers.d/90-local-admins` únicamente si el directorio está incluido y la política organizativa permite la nueva regla. Evitar duplicar autorizaciones.

### Verificación

```bash
visudo -c
stat -c '%U:%G %a %n' /etc/sudoers
```

La configuración habitual del archivo es `root:root` y modo `440`; verificar requisitos del proveedor local. Una comprobación de sintaxis correcta no demuestra que un usuario concreto esté autorizado.

## M03 — Asignación de membresía administrativa

### Procedimiento

Como root, comprobar si la cuenta ya pertenece al grupo:

```bash
id usuario
getent group sudo
```

Si el grupo no existe, detenerse y revisar la política de la distribución. No crear grupos administrativos arbitrariamente. Para una cuenta local existente y aprobada, elegir **uno** de estos métodos:

```bash
adduser usuario sudo
```

El procedimiento original empleaba `addgroup usuario sudo`; es una variante disponible en implementaciones Debian compatibles. `adduser usuario sudo` expresa directamente la incorporación de una cuenta existente a un grupo existente.

Alternativa con shadow-utils:

```bash
usermod -aG sudo usuario
```

| Parámetro | Función |
|---|---|
| `-a` | Añade sin sustituir membresías suplementarias existentes. |
| `-G` | Especifica grupos suplementarios. |

No utilizar `usermod -G sudo usuario` sin `-a`: puede eliminar otros grupos necesarios para el trabajo de la cuenta.

### Verificación

```bash
id usuario
groups usuario
getent group sudo
sudo -l -U usuario
```

Las tres primeras consultas permiten revisar los datos de identidad; la última, ejecutada desde root con el proveedor clásico, comprueba la política efectiva para la cuenta. El GID de `sudo` depende del sistema; no debe exigirse el valor 27.

Ejemplo ilustrativo, no observado:

```text
usuario : usuario sudo
```

### Criterios de aceptación

La cuenta tiene la membresía esperada, conserva sus grupos anteriores y la política efectiva coincide con la autorización aprobada.

## M04 — Activación de la membresía sin reinicio

### Procedimiento

Mantener abierta la sesión administrativa original. Abrir una sesión independiente del usuario mediante consola o SSH:

```bash
ssh usuario@192.0.2.10
```

La IP es ilustrativa y no es un destino real del laboratorio. En la sesión nueva, ejecutar:

```bash
id
groups
```

Estas consultas sin argumento muestran las credenciales de la sesión actual. Si una conexión SSH reutiliza una sesión antigua, abrir una conexión independiente, por ejemplo con `ssh -o ControlMaster=no -o ControlPath=none usuario@192.0.2.10`.

Cerrar y volver a iniciar las sesiones antiguas del usuario cuando sea operativo. No hace falta reiniciar el sistema ni el servicio SSH para aplicar una membresía local ordinaria. Un reinicio es opcional y debe planificarse únicamente si existe otro motivo operativo.

### Resultado esperado

La sesión nueva contiene el grupo `sudo`; una sesión anterior puede seguir mostrando los grupos originales.

## M05 — Validación funcional

Desde la sesión nueva del usuario, no desde root:

```bash
whoami
sudo -k
sudo -v
sudo whoami
sudo -l
```

`sudo -k` invalida la credencial temporal aplicable; `sudo -v` solicita o valida autenticación según la política. Nunca proporcionar contraseñas como argumentos ni guardarlas en scripts.

Resultado esperado ilustrativo de `sudo whoami`:

```text
root
```

La salida de `sudo -l` debe reflejar los permisos autorizados. Una política de acceso completo suele incluir `(ALL : ALL) ALL`. No exigir que aparezca un mensaje de contraseña en todos los casos.

Como prueba operativa opcional y autorizada:

```bash
sudo apt update
```

Esta acción modifica índices locales y usa la red. Si falla por DNS o repositorios, diagnosticar APT por separado: no implica necesariamente un fallo de sudo.

Solo cerrar la sesión administrativa de recuperación tras comprobar que el nuevo acceso funciona.

## M06 — Persistencia y reinicio opcional

Los cambios de grupo y sudoers se guardan de manera persistente en el sistema. Para probar la persistencia sin interrumpir servicios, abrir otra sesión nueva y repetir `id` y `sudo -l`.

Si el laboratorio exige comprobar un reinicio, realizarlo después de la validación funcional, en ventana autorizada y con consola de recuperación disponible:

```bash
sudo reboot
```

Tras recuperar la disponibilidad, iniciar una sesión nueva y repetir `id`, `sudo whoami` y `sudo -l`. En servidores productivos verificar adicionalmente los servicios afectados y la conectividad.

---

## Automatización de diagnóstico

Archivo sugerido: `sudo-inventory.sh`. Solo consulta el entorno; no instala paquetes ni cambia permisos. Debe ejecutarse localmente. Su salida puede contener nombres de cuentas y grupos: no publicarla sin revisión.

```bash
#!/usr/bin/env bash
set -euo pipefail
if [[ $# -ne 1 || -z $1 || $1 == -* ]]; then
    printf 'Uso: %s USUARIO\n' "$0" >&2
    exit 2
fi
user=$1
for cmd in getent id; do
    command -v "$cmd" >/dev/null || {
        printf 'Dependencia ausente: %s\n' "$cmd" >&2
        exit 3
    }
done
if ! getent passwd "$user" >/dev/null; then
    printf 'Cuenta no encontrada\n' >&2
    exit 4
fi
status=0
if command -v sudo >/dev/null; then
    command -v sudo
else
    printf 'sudo no disponible en PATH\n' >&2
    status=1
fi
id "$user"
if ! getent group sudo >/dev/null; then
    printf 'Grupo sudo no encontrado\n' >&2
    status=1
elif id -nG "$user" | tr ' ' '\n' | grep -Fx sudo >/dev/null; then
    printf 'Membresía sudo detectada; validar política y sesión por separado\n'
else
    printf 'Membresía sudo no detectada\n' >&2
    status=1
fi
exit "$status"
```

```bash
bash sudo-inventory.sh usuario
```

Códigos: 0 indica comando y membresía detectados (no certifica autorización); 1 indica una condición faltante; 2 argumentos incorrectos; 3 dependencia faltante; 4 cuenta no encontrada. Requiere también `tr` y `grep` de las herramientas base. La comprobación de membresía supone nombres de grupo convencionales sin espacios.

## Diagnóstico y resolución de problemas

```mermaid
flowchart TD
    A[No funciona sudo] --> B{Comando disponible}
    B -->|No| C[Revisar paquete y PATH]
    B -->|Sí| D{Membresía en sesión actual}
    D -->|No| E[Comprobar grupos y abrir sesión nueva]
    D -->|Sí| F{Política válida y autorizada}
    F -->|No| G[Revisar visudo y sudo -l desde root]
    F -->|Sí| H[Revisar autenticación y restricciones]
```

| Síntoma | Causa posible | Diagnóstico | Acción |
|---|---|---|---|
| `sudo: command not found` | Paquete ausente o PATH incorrecto | `command -v sudo`; `dpkg -s sudo` | Instalar proveedor aprobado o revisar PATH. |
| Usuario no autorizado | Grupo ausente o regla no aplicable | `id usuario`; `sudo -l -U usuario` desde root | Corregir membresía o política autorizada. |
| Grupo aparece con argumento pero no sin él | Sesión antigua | Comparar `id usuario` con `id` | Abrir sesión independiente. |
| Error de sintaxis | Política inválida | `visudo -c` | Corregir desde sesión root conservada. |
| Contraseña rechazada | PAM, cuenta bloqueada o credenciales | Revisar mensajes y política local | Seguir recuperación autorizada; no desactivar PAM. |
| APT falla | DNS, repositorio, bloqueo o firma | Revisar salida de `apt update` | Resolver causa específica sin desactivar firmas. |
| Root inaccesible | Cuenta bloqueada o política SSH | Revisar vías de administración existentes | Usar consola o recuperación aprobada. |

En sistemas con journal disponible, revisar de forma privada:

```bash
journalctl -t sudo -b --no-pager
```

Según la distribución y configuración, también puede existir `/var/log/auth.log`. La ausencia de eventos en una fuente no demuestra que no se ejecutó el comando.

## Respaldo, despliegue y reversión

En DEV o laboratorio, probar primero el procedimiento. En QA verificar tanto autorización como denegación para cuentas no privilegiadas. En PROD exigir aprobación, consola de recuperación y registro del cambio. No reutilizar credenciales entre ambientes.

Para revertir únicamente una membresía concedida durante este cambio, desde una sesión administrativa independiente:

```bash
deluser usuario sudo
id usuario
visudo -c
```

No ejecutar si la cuenta ya era miembro antes del cambio o si es la única vía administrativa. La eliminación no revoca inmediatamente los grupos de procesos existentes ni deshace acciones administrativas realizadas. Coordinar el cierre de sesiones y procesos pertinentes; si existe un incidente de seguridad, aplicar el procedimiento de respuesta correspondiente.

Si se modificó sudoers, recuperar solo los archivos afectados desde el respaldo privado, verificando antes que no existan cambios posteriores de otros administradores. Para el archivo principal, desde root y con la variable `BACKUP` apuntando al respaldo correcto:

```bash
visudo -c -f "$BACKUP/sudoers"
cp -a "$BACKUP/sudoers" /etc/sudoers
visudo -c
```

La comprobación de un archivo alternativo puede consultar inclusiones en las rutas actuales; no equivale a validar un conjunto de respaldo aislado. Si se modificó un fragmento, restaurarlo o retirarlo de forma individual conforme al registro de cambios y volver a comprobar toda la política. No sobrescribir en masa `/etc/sudoers.d/`.

No desinstalar sudo automáticamente: otras cuentas y automatizaciones pueden depender de él. Mantener acceso root hasta verificar una sesión nueva tras la reversión.

## Pruebas y validación

| ID | Prueba | Resultado esperado | Estado |
|---|---|---|---|
| T01 | `command -v sudo` | Ruta válida | Pendiente en destino |
| T02 | `visudo -c` | Política válida | Pendiente en destino |
| T03 | Comparar grupos antes/después | Se conserva el resto de membresías | Pendiente |
| T04 | `id` en sesión nueva | Grupo sudo presente | Pendiente |
| T05 | `sudo whoami` | root | Pendiente |
| T06 | `sudo -l` | Privilegios aprobados | Pendiente |
| T07 | Cuenta de prueba no autorizada: `sudo -l` | Denegación según política de laboratorio | Pendiente |
| T08 | Nueva sesión después de revocar | Membresía retirada y política revisada | Pendiente |
| T09 | Reinicio opcional | Acceso y servicios disponibles | Pendiente |
| T10 | Script con argumentos ausentes | Código 2 | Aprobada en entorno auxiliar |
| T11 | Script con cuenta inexistente | Código 4 | Aprobada en entorno auxiliar |

No se presentan salidas reales del servidor de destino. Los ejemplos son ilustrativos.

## Operación, mantenimiento y seguridad

- Revisar periódicamente los miembros del grupo administrativo y las reglas adicionales.
- Utilizar cuentas individuales, autenticación robusta y privilegio mínimo.
- Para operadores con funciones limitadas, diseñar reglas específicas y revisar riesgos de escape a shell; no usar el grupo sudo como sustituto del diseño de permisos.
- Evitar `NOPASSWD: ALL` como solución genérica a problemas de autenticación.
- Mantener paquetes actualizados a través de repositorios aprobados.
- Proteger respaldos, registros e inventarios; anonimizar nombres, IP, rutas y datos organizacionales antes de publicar.
- No habilitar SSH directo de root ni cambiar políticas PAM sin necesidad y aprobación.
- Registrar quién aprobó el cambio y verificar la revocación cuando finalice la necesidad de acceso.

## Referencia rápida

| Actividad | Comando | Contexto |
|---|---|---|
| Actualizar índices | `apt update` | root |
| Instalar | `apt install sudo` | root |
| Revisar política | `visudo -c` | root |
| Editar política | `visudo` | root |
| Añadir cuenta | `adduser usuario sudo` | root |
| Método alternativo | `usermod -aG sudo usuario` | root |
| Consultar grupos registrados | `id usuario` | Consulta |
| Consultar grupos de sesión | `id` | Usuario nuevo |
| Ver miembros explícitos | `getent group sudo` | Consulta NSS |
| Comprobar política | `sudo -l` | Usuario nuevo |
| Comprobar elevación | `sudo whoami` | Usuario nuevo |
| Revocar membresía | `deluser usuario sudo` | root, cambio autorizado |

## Checklist operativo

- [ ] Identidad y autorización de la cuenta verificadas.
- [ ] Sesión de recuperación administrativa disponible.
- [ ] Estado inicial de grupos documentado.
- [ ] Proveedor sudo identificado o instalado.
- [ ] Política validada con visudo.
- [ ] Respaldo privado creado si se editará la política.
- [ ] Membresía concedida sin eliminar grupos existentes.
- [ ] Sesión independiente iniciada.
- [ ] `id` confirma credenciales actualizadas.
- [ ] `sudo whoami` y `sudo -l` validados.
- [ ] Reversión documentada.
- [ ] Evidencias privadas revisadas y anonimizadas antes de publicar.

## Conclusiones

La instalación de sudo no concede por sí sola permisos administrativos. La solución combina un proveedor instalado, una política válida, una membresía autorizada y una sesión con credenciales actualizadas. Usar visudo, conservar acceso de recuperación y probar en una sesión independiente reduce el riesgo de bloqueo administrativo. El reinicio no es un requisito para una modificación ordinaria de grupos locales. La ejecución en el servidor objetivo sigue pendiente.

## Referencias técnicas

- [Debian — sudo(8)](https://manpages.debian.org/trixie/sudo/sudo.8.en.html)
- [Debian — sudoers(5)](https://manpages.debian.org/trixie/sudo/sudoers.5.en.html)
- [Debian — visudo(8)](https://manpages.debian.org/trixie/sudo/visudo.8.en.html)
- [Debian — adduser(8)](https://manpages.debian.org/trixie/adduser/adduser.8.en.html)
- [Debian — usermod(8)](https://dyn.manpages.debian.org/trixie/passwd/usermod.8.en.html)
