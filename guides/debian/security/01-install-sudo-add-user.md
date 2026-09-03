# Debian/Ubuntu — Instalar `sudo` y otorgar privilegios administrativos a un usuario

En instalaciones mínimas de Debian, Ubuntu Server o sistemas derivados, puede ocurrir que el comando `sudo` no esté instalado o que el usuario creado durante la instalación no tenga permisos administrativos.

Esto impide ejecutar comandos con privilegios elevados mediante:

```bash
sudo comando
```

En estos casos es necesario acceder inicialmente como `root`, instalar el paquete `sudo`, agregar el usuario al grupo administrativo correspondiente y validar que la membresía se haya aplicado correctamente.

**Objetivo:** instalar `sudo`, otorgar privilegios administrativos al usuario `edercarmona`, validar su pertenencia al grupo `sudo` y aplicar los cambios mediante un reinicio del sistema.

---

## Alcance

- Debian / Ubuntu y distribuciones derivadas
- Instalaciones mínimas o servidores sin `sudo`
- Configuración mediante el grupo administrativo `sudo`

---
## Conceptos clave

- **root:** usuario administrador con privilegios completos sobre el sistema.
- **sudo:** herramienta que permite ejecutar comandos con privilegios administrativos.
- **Grupo `sudo`:** grupo utilizado normalmente en Debian/Ubuntu para autorizar a determinados usuarios a ejecutar comandos mediante `sudo`.
- **`/etc/sudoers`:** archivo principal que define qué usuarios y grupos pueden utilizar `sudo`.

> Importante: modificar incorrectamente `/etc/sudoers` puede dejar inutilizable el acceso mediante `sudo`.
>
> Siempre que sea posible, es preferible utilizar `visudo` para editar este archivo, ya que valida la sintaxis antes de guardar los cambios.

---

## Paso 1 — Actualizar la información de los repositorios

Ejecutar como `root`:

```bash
apt update
```

Este comando actualiza el índice local de paquetes disponibles en los repositorios configurados.

**Validar:**

- No deben aparecer errores críticos de repositorios.
- El sistema debe poder comunicarse correctamente con los servidores configurados en `/etc/apt/sources.list` o `/etc/apt/sources.list.d/`.

---

## Paso 2 — Instalar `sudo`

Instalar el paquete:

```bash
apt install sudo -y
```

La opción:

```text
-y
```

confirma automáticamente la instalación.

### Verificación obligatoria 1 — Confirmar instalación

```bash
sudo --version
```

Debe mostrar información de la versión instalada.

También puede validarse mediante:

```bash
which sudo
```

Resultado esperado similar a:

```text
/usr/bin/sudo
```

---

## Paso 3 — Revisar la configuración de `/etc/sudoers`

El archivo principal de configuración es:

```text
/etc/sudoers
```

Puede abrirse directamente con:

```bash
nano /etc/sudoers
```

Sin embargo, el método recomendado es:

```bash
visudo
```

`visudo` comprueba la sintaxis antes de permitir guardar el archivo y reduce el riesgo de dejar `sudo` inutilizable.

---

## Paso 4 — Confirmar que el grupo `sudo` tiene privilegios

Dentro de `/etc/sudoers` debe existir una línea similar a:

```text
%sudo ALL=(ALL:ALL) ALL
```

Esta configuración significa que los usuarios pertenecientes al grupo:

```text
sudo
```

pueden ejecutar comandos como otros usuarios, incluido `root`, mediante `sudo`.

> Normalmente esta línea ya viene configurada en Debian y Ubuntu, por lo que no es necesario agregar una regla específica para cada usuario.

---

## Paso 5 — Agregar `usuario` al grupo `sudo`

Ejecutar como `root`:

```bash
addgroup usuario sudo
```

Este comando agrega al usuario existente:

```text
usuario
```

al grupo:

```text
sudo
```

Una salida esperada puede ser similar a:

```text
Adding user `usuario' to group `sudo' ...
Done.
```

---

## Paso 6 — Verificar información del usuario

Ejecutar:

```bash
id usuario
```

La salida debe contener el grupo `sudo`.

Ejemplo:

```text
uid=1000(usuario) gid=1000(usuario) groups=1000(usuario),27(sudo)
```

**Validar específicamente:**

```text
27(sudo)
```

El número de GID puede variar dependiendo de la distribución.

---

## Paso 7 — Verificar grupos del usuario

También puede comprobarse mediante:

```bash
groups edercarmona
```

Una salida correcta será similar a:

```text
usuario : usuario sudo
```

**Objetivo:** confirmar que `sudo` aparece dentro de la lista de grupos asociados al usuario.

---

## Paso 8 — Aplicar la nueva membresía de grupo

Los grupos de una sesión de usuario se cargan normalmente al iniciar sesión.

Por ello, después de agregar al usuario al grupo `sudo`, es necesario cerrar su sesión y volver a iniciar.

Para garantizar que todos los cambios sean aplicados puede reiniciarse el sistema:

```bash
reboot
```

> Si se está conectado remotamente mediante SSH, el servidor dejará temporalmente de estar disponible durante el reinicio.

---

## Paso 9 — Iniciar sesión como `edercarmona`

Después del reinicio, iniciar sesión utilizando:

```text
usuario
```

En caso de acceso SSH:

```bash
ssh usuario@IP_DEL_SERVIDOR
```

---

## Paso 10 — Validar funcionamiento de `sudo`

Ejecutar:

```bash
sudo whoami
```

El sistema solicitará la contraseña del usuario `edercarmona`.

Resultado esperado:

```text
root
```

Esto confirma que el usuario puede elevar privilegios correctamente.

---

## Verificación obligatoria 2 — Consultar permisos `sudo`

Ejecutar:

```bash
sudo -l
```

Este comando muestra los privilegios disponibles para el usuario actual.

Una configuración estándar puede mostrar algo similar a:

```text
User usuario may run the following commands on this host:
    (ALL : ALL) ALL
```

Esto confirma que el usuario puede ejecutar comandos administrativos mediante `sudo`.

---

## Prueba final

Realizar una actualización de repositorios utilizando ahora el usuario `edercarmona`:

```bash
sudo apt update
```

Si solicita la contraseña del usuario y el comando se ejecuta correctamente, la configuración quedó funcional.

También puede probarse:

```bash
sudo whoami
```

Resultado esperado:

```text
root
```

---

## Secuencia completa de comandos

Ejecutados inicialmente como `root`:

```bash
apt update
apt install sudo -y
nano /etc/sudoers
addgroup usuario sudo
id usuario
groups usuario
reboot
```

Después del reinicio, iniciar sesión como `edercarmona` y comprobar:

```bash
sudo whoami
sudo -l
sudo apt update
```

---

## Método recomendado para `/etc/sudoers`

Aunque puede utilizarse:

```bash
nano /etc/sudoers
```

es más seguro utilizar:

```bash
visudo
```

Si se desea utilizar específicamente `nano` como editor de `visudo`:

```bash
EDITOR=nano visudo
```

De esta forma se obtiene la facilidad de edición de `nano` junto con la validación de sintaxis de `visudo`.

---

## Troubleshooting rápido

### `sudo: command not found`

Comprobar que `sudo` esté instalado:

```bash
dpkg -l sudo
```

Si no aparece instalado:

```bash
apt update
apt install sudo -y
```

---

### `usuario is not in the sudoers file`

Comprobar los grupos:

```bash
groups usuario
```

Debe aparecer:

```text
sudo
```

Si no aparece:

```bash
addgroup usuario sudo
```

Después cerrar sesión y volver a iniciar, o reiniciar:

```bash
reboot
```

---

### El usuario pertenece a `sudo` pero continúa sin funcionar

Validar:

```bash
id usuario
```

Revisar `/etc/sudoers`:

```bash
visudo
```

Confirmar la existencia de:

```text
%sudo ALL=(ALL:ALL) ALL
```

---

### Validar la configuración de `sudoers`

Ejecutar:

```bash
visudo -c
```

Resultado esperado:

```text
/etc/sudoers: parsed OK
```

Si existen archivos adicionales dentro de:

```text
/etc/sudoers.d/
```

también serán comprobados.

---

### Ver miembros actuales del grupo `sudo`

```bash
getent group sudo
```

Salida esperada similar a:

```text
sudo:x:27:usuario
```

---

## Alternativa con `usermod`

Otra forma común de agregar el usuario al grupo administrativo es:

```bash
usermod -aG sudo usuario
```

Las opciones significan:

- `-a`: agregar sin eliminar los grupos actuales del usuario.
- `-G`: especificar grupos suplementarios.

> Importante: no utilizar únicamente `-G sudo` sin `-a`, porque podrían eliminarse otras membresías de grupo del usuario.

Validar posteriormente:

```bash
groups usuario
```

---

## Notas

- En Debian y Ubuntu, normalmente basta con agregar el usuario al grupo `sudo`; no es necesario crear una entrada individual dentro de `/etc/sudoers`.
- Evita modificar directamente `/etc/sudoers` cuando no sea necesario.
- Utiliza preferentemente `visudo` para cualquier modificación.
- Los cambios de membresía de grupos normalmente requieren cerrar sesión y volver a iniciar.
- Un reinicio mediante `reboot` garantiza que la sesión posterior cargue los grupos actualizados.
- Si el servidor se administra remotamente, conserva una sesión de `root` abierta hasta comprobar que `sudo` funciona correctamente con el nuevo usuario.

---

## Resultado esperado

Después de completar el procedimiento:

```bash
id usuario
```

debe mostrar al usuario dentro del grupo `sudo`.

```bash
groups usuario
```

debe incluir:

```text
sudo
```

Y finalmente:

```bash
sudo whoami
```

debe devolver:

```text
root
```

Con esto, el usuario `edercarmona` queda habilitado para realizar tareas administrativas sin necesidad de trabajar permanentemente como `root`.
