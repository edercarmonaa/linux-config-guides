# linux-config-guides
Linux Cheat Sheets: Networking, Services &amp; Troubleshooting. Guías rápidas de configuración y diagnóstico.

## Contenido

- [Guías](#guías)
- [Estructura del repositorio](#estructura-del-repositorio)

---

## Guías

### RHEL
- **Networking**
  - [01 — NetworkManager: levantar NIC y dejarla persistente con `nmcli`](guides/rhel/network/01-networkmanager-nmcli-persistent-nic.md)
### Debian
- **Security**
  - [01 — Sudo: instalar y  habilitar sudo para un usuario](guides/debian/security/01-install-sudo-add-user.md)
  - [02 — Generación, administración y validación de TrustStores PKCS12 con Java y OpenSSL](guides/debian/security/02-tetruststores-pkcs12-java-openssl.md)
> Nota: cada guía incluye secciones de **Verificación** y **Prueba final**  cuando aplique.

---

## Estructura del repositorio

```text
linux-config-guides/
├─ README.md
├─ guides/
│  ├─ rhel/
│  │  ├─ network/
│  ├─ Debian/
│  │  ├─ security/
│  ├─ ubuntu/
└─ assets/
   └─ images/
