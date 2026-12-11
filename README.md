# Linux Configuration Guides

**Guías técnicas de configuración, administración, seguridad y diagnóstico de sistemas Linux.**

Repositorio de documentación práctica para administradores de sistemas, desarrolladores e ingenieros de infraestructura que trabajan con distribuciones Linux en entornos de desarrollo, laboratorio y producción.

Las guías están organizadas por distribución y categoría técnica, con procedimientos paso a paso, comandos de referencia y mecanismos de verificación.

## Objetivos del repositorio

- Documentar procedimientos de configuración y administración de Linux.
- Proporcionar soluciones prácticas a problemas frecuentes.
- Facilitar el diagnóstico de servicios, redes y componentes del sistema.
- Reunir comandos y buenas prácticas de administración.
- Mantener documentación técnica reutilizable y fácil de consultar.

---

## Índice

1. [Guías disponibles](#guías-disponibles)
2. [Estructura del repositorio](#estructura-del-repositorio)
3. [Organización de las guías](#organización-de-las-guías)
4. [Recomendaciones de uso](#recomendaciones-de-uso)
5. [Contribuciones](#contribuciones)
6. [Alcance](#alcance)

---

## Guías disponibles

### Red Hat Enterprise Linux (RHEL)

Documentación relacionada con la administración y configuración de sistemas basados en Red Hat Enterprise Linux.

#### Networking

| ID | Guía | Descripción |
|---|---|---|
| 01 | [NetworkManager: configuración persistente de interfaces con nmcli](guides/rhel/network/01-networkmanager-nmcli-persistent-nic.md) | Activación y configuración de interfaces de red mediante NetworkManager y `nmcli`, asegurando la persistencia de la configuración. |



### Debian

Procedimientos de administración, seguridad y configuración para sistemas Debian.

#### Security

| ID | Guía | Descripción |
|---|---|---|
| 01 | [Instalación de sudo y asignación de permisos](guides/debian/security/01-install-sudo-add-user.md) | Instalación de `sudo`, incorporación de usuarios al grupo correspondiente y verificación de privilegios. |
| 02 | [Administración de TrustStores PKCS12 con Java y OpenSSL](guides/debian/security/02-tetruststores-pkcs12-java-openssl.md) | Generación, administración y validación de almacenes de confianza PKCS12 utilizados en comunicaciones TLS de aplicaciones Java. |

### Ubuntu

### System Administration

| ID | Guía | Descripción |
|---|---|---|
| 01 | [Inventario técnico de infraestructura Linux: diagnóstico de servidores y virtualización](guides/ubuntu/system/01-guia-tecnica-inventario-infraestructura-linux.md) | Identificación de las características del equipo y recopilación de información del sistema desde la línea de comandos. |

---

## Estructura del repositorio

La documentación se organiza jerárquicamente por distribución Linux y área de conocimiento.

```text
linux-config-guides/
│
├── README.md
│
├── guides/
│   │
│   ├── rhel/
│   │   └── network/
│   │       └── 01-networkmanager-nmcli-persistent-nic.md
│   │
│   ├── debian/
│   │   └── security/
│   │       ├── 01-install-sudo-add-user.md
│   │       └── 02-tetruststores-pkcs12-java-openssl.md
│   │
│   └── ubuntu/
│
└── assets/
    └── images/
```

**Directorios principales:**

- `guides/`: documentación técnica organizada por distribución.
- `guides/rhel/`: procedimientos relacionados con Red Hat Enterprise Linux.
- `guides/debian/`: procedimientos específicos de Debian.
- `guides/ubuntu/`: documentación destinada a Ubuntu.
- `assets/images/`: imágenes, capturas de pantalla y recursos gráficos utilizados en las guías.

---

## Organización de las guías

Cada documento busca mantener una estructura técnica consistente para facilitar su consulta y reutilización.

### Estructura recomendada

1. **Objetivo:** propósito del procedimiento.
2. **Contexto técnico:** explicación del problema o escenario.
3. **Requisitos previos:** herramientas, permisos y dependencias.
4. **Procedimiento:** instrucciones paso a paso.
5. **Verificación:** comandos para comprobar la configuración.
6. **Prueba final:** validación funcional del resultado.
7. **Solución de problemas:** errores frecuentes y alternativas de diagnóstico.
8. **Referencias:** documentación oficial y recursos complementarios, cuando corresponda.

> **Nota:** Las secciones de verificación y prueba final se incluyen cuando resultan aplicables al procedimiento documentado.

### Convención de nombres

Los archivos utilizan nombres descriptivos en minúsculas, separados por guiones y con numeración secuencial.

Ejemplo:

```text
01-networkmanager-nmcli-persistent-nic.md
02-tetruststores-pkcs12-java-openssl.md
```

Esta convención facilita la navegación, el mantenimiento y la incorporación de nuevas guías.

---

## Recomendaciones de uso

Antes de ejecutar los procedimientos documentados:

- Verifica la distribución y versión del sistema operativo.
- Comprueba los permisos necesarios para ejecutar cada comando.
- Revisa los posibles efectos sobre servicios y configuraciones existentes.
- Realiza respaldos antes de modificar archivos críticos.
- Prueba los cambios en un entorno de laboratorio cuando sea posible.
- Evita incorporar contraseñas, claves privadas, tokens o información sensible en archivos y ejemplos.

**Importante:** Los procedimientos pueden requerir ajustes dependiendo de la versión de Linux, la configuración del sistema y las políticas de seguridad del entorno.

---

## Contribuciones

Las mejoras, correcciones y nuevas guías son bienvenidas.

Para mantener la consistencia del repositorio, se recomienda:

- Respetar la organización por distribución y categoría.
- Utilizar nombres de archivo descriptivos.
- Documentar los comandos y su propósito.
- Incorporar pasos de verificación cuando corresponda.
- Utilizar ejemplos reproducibles y evitar información sensible.
- Priorizar procedimientos claros y respaldados por documentación técnica.

---

## Alcance

Este repositorio está orientado a documentación técnica práctica sobre Linux, incluyendo:

- Administración del sistema operativo.
- Redes y conectividad.
- Seguridad y criptografía.
- Servicios y procesos.
- Diagnóstico y resolución de problemas.
- Herramientas de línea de comandos.
- Configuración de entornos de desarrollo e infraestructura.

La documentación crecerá progresivamente conforme se incorporen nuevos procedimientos y escenarios técnicos.

---

**Linux Configuration Guides** — Documentación técnica práctica, verificable y reutilizable.
