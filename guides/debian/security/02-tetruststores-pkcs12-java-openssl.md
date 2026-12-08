---
title: "Generación, administración y validación de TrustStores PKCS12 con Java y OpenSSL"
date: "2026-12-07"
category: "Desarrollo"
summary: "Guía técnica para inspeccionar cadenas TLS, generar TrustStores PKCS12 por ambiente, validar conexiones Java y mTLS, automatizar tareas y realizar despliegues seguros con mecanismos de reversión."
tags:
  - Seguridad
  - Criptografía
  - TLS
  - PKI
  - Java
  - OpenSSL
  - Keytool
  - TrustStore
  - PKCS12
  - Linux
  - Bash
  - mTLS
draft: false
canonical_url: null
---

## 1. Introducción

Las aplicaciones empresariales que consumen servicios HTTPS, REST, SOAP o integraciones entre organizaciones requieren mecanismos que permitan verificar la identidad de los servidores remotos.

En Java, esta responsabilidad recae generalmente en un almacén de confianza denominado *TrustStore*, utilizado por la infraestructura JSSE (*Java Secure Socket Extension*).

Una administración incorrecta de estos almacenes puede provocar interrupciones durante la renovación de certificados digitales, especialmente cuando la aplicación depende directamente de certificados finales.

Esta guía establece un procedimiento técnico para obtener, inspeccionar, verificar, importar y administrar certificados digitales, así como para comprobar su funcionamiento dentro de una aplicación Java.

| Clasificación | Descripción |
|---|---|
| Área | Seguridad informática |
| Especialidad | Criptografía aplicada y PKI |
| Nivel | Intermedio – avanzado |
| Plataforma | Linux |
| Tecnologías | Java, OpenSSL, Keytool, Bash y JSSE |
| Formato | PKCS12 |

---

## 2. Arquitectura general del laboratorio

Utilizaremos dos ambientes independientes para representar una integración empresarial.

```mermaid
flowchart TD
    A[Estación Linux: OpenSSL, Java y Keytool]
    A --> P[PROD: api.example.com:443]
    A --> T[TEST: test-api.example.com:443]
    P --> PC[Certificados PEM de PROD]
    T --> TC[Certificados PEM de TEST]
    PC --> PS[TrustStore PROD]
    TC --> TS[TrustStore TEST]
    PS --> J[Aplicación Java]
    TS --> J
    J --> V[Validación TLS y mTLS]
```

Los dominios, usuarios y rutas de esta guía son ilustrativos. Sustituirlos por endpoints autorizados o servidores de laboratorio. Los ejemplos no contienen información de una infraestructura real.

---

## 3. M00 — Preparación del entorno

### 3.1. Herramientas requeridas

| Herramienta | Función |
|---|---|
| OpenSSL | Inspección y validación de certificados |
| Java JDK | Ejecución de pruebas TLS |
| Keytool | Administración de almacenes PKCS12 |
| Bash | Ejecución y automatización |
| Curl | Descarga de certificados CA oficiales |
| AWK | Extracción de certificados |

En Debian, Ubuntu y distribuciones derivadas:

```bash
sudo apt update
sudo apt install openssl curl default-jdk gawk -y
```

En RHEL y distribuciones compatibles, utilizando Java 17 como ejemplo:

```bash
sudo dnf install openssl curl java-17-openjdk-devel gawk -y
```

Si la aplicación utiliza Java 8, generar y probar los almacenes preferentemente con el mismo proveedor y versión de Java utilizados por la aplicación.

### 3.2. Verificar las herramientas

```bash
openssl version
java -version
javac -version
command -v java
command -v keytool
command -v openssl
```

### 3.3. Crear la estructura de directorios

```bash
umask 077
mkdir -p tls-lab/{prod,test,ca,backup,scripts,logs,java}
cd tls-lab
```

```text
tls-lab/
├── prod/      # Certificados y TrustStore de producción
├── test/      # Certificados y TrustStore de pruebas
├── ca/        # Autoridades certificadoras verificadas
├── backup/    # Respaldos
├── scripts/   # Automatización Bash
├── logs/      # Diagnóstico
└── java/      # Programas de validación TLS y mTLS
```

---

## 4. M01 — Inspección de certificados remotos

Antes de modificar un TrustStore, debemos conocer los certificados que presenta actualmente el servidor.

### 4.1. Consultar el certificado final

```bash
openssl s_client \
  -connect api.example.com:443 \
  -servername api.example.com </dev/null 2>/dev/null |
openssl x509 -noout -subject -issuer -dates -serial -fingerprint -sha256
```

### 4.2. Interpretar el resultado

```text
subject=CN=api.example.com
issuer=CN=Example Intermediate CA
notBefore=...
notAfter=...
serial=...
SHA256 Fingerprint=...
```

| Campo | Descripción |
|---|---|
| `subject` | Identidad del titular |
| `issuer` | Autoridad emisora |
| `notBefore` | Inicio de vigencia |
| `notAfter` | Vencimiento |
| `serial` | Número de serie |
| `SHA256 Fingerprint` | Huella digital del certificado |

### 4.3. Consultar la cadena completa

```bash
openssl s_client -connect api.example.com:443 \
  -servername api.example.com -showcerts </dev/null
```

| Parámetro | Función |
|---|---|
| `-connect` | Dominio y puerto |
| `-servername` | Nombre utilizado para SNI |
| `-showcerts` | Certificados enviados por el servidor |

No incluir rutas REST, SOAP, parámetros HTTP ni el prefijo `https://` en `-connect`. La opción `-showcerts` permite inspeccionar la cadena enviada, pero no demuestra que sea válida o confiable. Si no se obtiene un certificado, repetir sin ocultar stderr para investigar el error.

---

## 5. M02 — Descargar las cadenas TLS

### 5.1. Producción

```bash
openssl s_client -connect api.example.com:443 \
  -servername api.example.com -showcerts </dev/null \
  > prod/chain.txt 2> logs/prod-tls.log
```

### 5.2. Pruebas

```bash
openssl s_client -connect test-api.example.com:443 \
  -servername test-api.example.com -showcerts </dev/null \
  > test/chain.txt 2> logs/test-tls.log
```

Los archivos `chain.txt` contienen la salida de OpenSSL y los certificados presentados. Los archivos `.log` permiten consultar errores de conexión y validación. Una descarga puede contener certificados aunque el handshake no se complete, por ejemplo cuando falta la identidad de cliente.

---

## 6. M03 — Extracción de certificados PEM

Un certificado PEM está delimitado por los siguientes marcadores:

```text
-----BEGIN CERTIFICATE-----
...
-----END CERTIFICATE-----
```

Extraer únicamente los bloques completos. Trabajar sobre directorios nuevos para evitar conservar certificados obsoletos de descargas anteriores.

### 6.1. Producción

```bash
awk '
/-----BEGIN CERTIFICATE-----/ {
    n++
    p=1
    f="prod/cert-" n ".pem"
}
p { print > f }
/-----END CERTIFICATE-----/ {
    p=0
    close(f)
}
' prod/chain.txt
```

### 6.2. Pruebas

```bash
awk '
/-----BEGIN CERTIFICATE-----/ {
    n++
    p=1
    f="test/cert-" n ".pem"
}
p { print > f }
/-----END CERTIFICATE-----/ {
    p=0
    close(f)
}
' test/chain.txt
```

### 6.3. Verificar los archivos generados

```bash
ls -lh prod/*.pem test/*.pem
for cert in prod/*.pem test/*.pem; do
    echo "Archivo: $cert"
    head -n 1 "$cert"
    tail -n 1 "$cert"
    openssl x509 -in "$cert" -noout -subject || break
done
```

```mermaid
flowchart TD
    A[chain.txt: salida de OpenSSL] --> B[AWK: extraer bloques PEM]
    B --> C[cert-1.pem: certificado final]
    B --> D[cert-2.pem: posible CA intermedia]
    B --> E[Otros certificados, si existen]
```

No asumir que todas las cadenas contienen dos certificados. Identificar las entradas por sus atributos y no exclusivamente por su posición.

---

## 7. M04 — Inspección de certificados X.509

### 7.1. Información básica y completa

```bash
openssl x509 -in prod/cert-1.pem -noout -subject -issuer -dates -serial
openssl x509 -in prod/cert-1.pem -text -noout
```

### 7.2. Inspeccionar todos los certificados

```bash
for cert in prod/*.pem test/*.pem; do
    echo "========================================"
    echo "Archivo: $cert"
    openssl x509 -in "$cert" -noout \
        -subject -issuer -dates -serial -fingerprint -sha256 || break
done
```

### 7.3. Identificar el tipo de certificado

```bash
openssl x509 -in prod/cert-1.pem -text -noout |
grep -A 2 'Basic Constraints'
```

| Valor | Interpretación |
|---|---|
| `CA:FALSE` | Certificado final |
| `CA:TRUE` | Certificado autorizado para actuar como CA, sujeto a otras restricciones |

Una CA raíz normalmente tiene el mismo `Subject` e `Issuer`, pero esto no demuestra por sí mismo que sea legítima. Inspeccionar también Key Usage, Extended Key Usage y Subject Alternative Name.

---

## 8. M05 — Verificación de vigencia

### 8.1. Consultar fechas y comprobar vencimiento

```bash
openssl x509 -in prod/cert-1.pem -noout -dates
openssl x509 -in prod/cert-1.pem -noout -checkend 0
```

Algunas versiones de OpenSSL solamente devuelven el código de salida. Mostrar el resultado explícitamente:

```bash
for cert in prod/*.pem test/*.pem; do
    echo "========================================"
    echo "Archivo: $cert"
    openssl x509 -in "$cert" -noout -dates
    if openssl x509 -in "$cert" -noout -checkend 0; then
        echo "Estado: NO VENCIDO"
    else
        echo "Estado: VENCIDO O ERROR DE LECTURA"
    fi
done
```

### 8.2. Comprobar vencimientos próximos

```bash
DAYS=30
openssl x509 -in prod/cert-1.pem -noout -checkend "$((DAYS * 86400))"
```

| Periodo | Segundos |
|---|---:|
| 7 días | 604800 |
| 15 días | 1296000 |
| 30 días | 2592000 |
| 60 días | 5184000 |
| 90 días | 7776000 |
| 180 días | 15552000 |
| 365 días | 31536000 |

`-checkend` comprueba el vencimiento, no el inicio de vigencia ni la autenticidad de la cadena. Verificar el reloj del sistema, `notBefore` y la ruta de certificación.

---

## 9. M06 — Verificación de huellas digitales

Una huella digital es el resultado de aplicar una función hash criptográfica al certificado.

```bash
openssl x509 -in prod/cert-2.pem -noout -fingerprint -sha256
openssl x509 -in test/cert-2.pem -noout -fingerprint -sha256
```

### Comparación automatizada

```bash
PROD=$(openssl x509 -in prod/cert-2.pem -noout -fingerprint -sha256) || exit 1
TEST=$(openssl x509 -in test/cert-2.pem -noout -fingerprint -sha256) || exit 1
if [ "$PROD" = "$TEST" ]; then
    echo "Los certificados son identicos"
else
    echo "Los certificados son diferentes"
fi
```

```mermaid
flowchart LR
    A[Certificado PROD] --> H[SHA-256]
    B[Certificado TEST] --> I[SHA-256]
    H --> C{¿Coinciden?}
    I --> C
    C -->|Sí| D[Mismo certificado]
    C -->|No| E[Investigar diferencias]
```

Una coincidencia demuestra identidad del certificado, no que sea una entidad de confianza autorizada. Dos certificados distintos pueden tener el mismo Subject e Issuer.

---

## 10. M07 — Obtención de autoridades certificadoras oficiales

Obtener certificados CA desde el repositorio oficial de la autoridad, documentación oficial del proveedor, una PKI interna aprobada o un almacén de confianza previamente autorizado.

### 10.1. Descargar una CA oficial

```bash
curl --fail --location https://pki.example.com/root-ca.crt -o ca/root-ca.crt
```

La URL es ilustrativa: sustituirla por el repositorio oficial correspondiente.

### 10.2. Convertir DER a PEM

```bash
openssl x509 -inform DER -in ca/root-ca.crt -out ca/root-ca.pem
```

Si el archivo ya está en PEM:

```bash
openssl x509 -in ca/root-ca.crt -out ca/root-ca.pem
```

### 10.3. Verificar la autoridad

```bash
openssl x509 -in ca/root-ca.pem -noout -subject -issuer -dates -serial -fingerprint -sha256
```

Comparar la huella con la publicada por una fuente confiable independiente de la conexión diagnosticada. No aceptar automáticamente la raíz suministrada por un servidor desconocido.

---

## 11. M08 — Validación criptográfica de la cadena

### 11.1. Producción

```bash
openssl verify -CAfile ca/root-ca.pem \
  -untrusted prod/cert-2.pem -purpose sslserver \
  -verify_hostname api.example.com prod/cert-1.pem
```

### 11.2. Pruebas

```bash
openssl verify -CAfile ca/root-ca.pem \
  -untrusted test/cert-2.pem -purpose sslserver \
  -verify_hostname test-api.example.com test/cert-1.pem
```

Resultado esperado (ejemplo):

```text
prod/cert-1.pem: OK
test/cert-1.pem: OK
```

```mermaid
flowchart BT
    S[Certificado final: identidad del servidor] --> I[CA intermedia: cadena no confiable por sí misma]
    I --> R[CA raíz oficial: ancla de confianza]
    R --> V[Validación de ruta, vigencia, propósito e identidad]
```

Si hay varias CA intermedias, combinar las necesarias en un PEM para `-untrusted`. Las opciones dependen de la versión de OpenSSL; utilizar una versión mantenida. La comprobación de revocación requiere una política y configuración específicas; estos comandos no la habilitan automáticamente.

---

## 12. M09 — Generación de TrustStores PKCS12

Keytool administra certificados y almacenes criptográficos. PKCS12 permite almacenar certificados y claves; aquí se utilizará exclusivamente para entradas de confianza. Java 8 admite este tipo de almacén, pero existen diferencias de compatibilidad entre proveedores y actualizaciones.

### Sintaxis general

```bash
keytool -importcert -alias nombre-del-certificado \
  -file certificado.pem -keystore truststore.p12 -storetype PKCS12
```

| Parámetro | Función |
|---|---|
| `-importcert` | Importar certificado |
| `-alias` | Identificador de la entrada |
| `-file` | Certificado de origen |
| `-keystore` | Almacén de destino |
| `-storetype` | Formato del almacén |

Si el archivo no existe, keytool lo crea. Introducir la contraseña interactivamente y confirmar la confianza únicamente después de verificar la autenticidad y la huella. Antes de ejecutar, comprobar que el archivo de destino no exista o que la modificación sea intencional.

```mermaid
flowchart TD
    A[Modelos de TrustStore] --> B[Directo: certificado final]
    A --> C[Intermedio: CA intermedia]
    A --> D[Raíz: CA raíz]
    A --> E[Mixto: final e intermedio]
```

### 12.1. Modelo A — Certificado final

```bash
keytool -importcert -alias server-certificate \
  -file prod/cert-1.pem -keystore prod/truststore-direct.p12 -storetype PKCS12
```

Modelo comparativo: puede requerir actualización cuando el certificado cambia.

### 12.2. Modelo B — CA intermedia

```bash
keytool -importcert -alias intermediate-ca \
  -file prod/cert-2.pem -keystore prod/truststore-intermediate.p12 -storetype PKCS12
```

La CA intermedia debe estar expresamente autorizada como ancla de confianza.

### 12.3. Modelo C — CA raíz

```bash
keytool -importcert -alias root-ca \
  -file ca/root-ca.pem -keystore prod/truststore-root.p12 -storetype PKCS12
```

### 12.4. Modelo D — Configuración mixta

```bash
keytool -importcert -alias server-certificate \
  -file prod/cert-1.pem -keystore prod/truststore-mixed.p12 -storetype PKCS12
keytool -importcert -alias intermediate-ca \
  -file prod/cert-2.pem -keystore prod/truststore-mixed.p12 -storetype PKCS12
```

Una configuración mixta no exige necesariamente que ambas entradas coincidan durante cada conexión. Evitar `-noprompt` mientras no exista un procedimiento automatizado de verificación de autenticidad.

---

## 13. M10 — Generación de TrustStores independientes por ambiente

### 13.1. Producción — CA-only

```bash
keytool -importcert -alias root-ca \
  -file ca/root-ca.pem -keystore prod/truststore.p12 -storetype PKCS12
```

### 13.2. Pruebas — CA-only

```bash
keytool -importcert -alias root-ca \
  -file ca/root-ca.pem -keystore test/truststore.p12 -storetype PKCS12
```

Se supone que ambas cadenas han sido verificadas contra la misma raíz y que esa raíz está autorizada en ambos ambientes. Si utilizan autoridades distintas, cada almacén debe contener las CA correspondientes.

```mermaid
flowchart LR
    P[TrustStore PROD: CA autorizada] --> S[api.example.com]
    T[TrustStore TEST: CA autorizada] --> U[test-api.example.com]
```

La separación administrativa no sustituye la validación del hostname. Si se usa la misma CA en ambos almacenes, la confianza criptográfica no queda restringida al ambiente únicamente por el nombre del archivo.

---

## 14. M11 — Administración de TrustStores

### Consultar entradas e información detallada

```bash
keytool -list -keystore prod/truststore.p12 -storetype PKCS12
keytool -list -v -keystore prod/truststore.p12 -storetype PKCS12
```

### Mostrar información relevante

```bash
keytool -J-Duser.language=en -J-Duser.country=US -list -v \
  -keystore prod/truststore.p12 -storetype PKCS12 |
grep -E 'Alias name:|Entry type:|Owner:|Issuer:|Valid from:|SHA256:'
```

El TrustStore no tiene vencimiento propio: vencen sus certificados. La fecha `Creation date` de una entrada PKCS12 puede depender de la implementación del proveedor; no equivale necesariamente a la fecha de modificación del archivo.

### Consultar un alias y exportarlo

```bash
keytool -list -v -alias root-ca -keystore prod/truststore.p12 -storetype PKCS12
keytool -exportcert -rfc -alias root-ca -keystore prod/truststore.p12 \
  -storetype PKCS12 -file ca/exported-root.pem
```

### Cambiar alias, eliminar certificado y cambiar contraseña

```bash
keytool -changealias -alias root-ca -destalias trusted-root-ca \
  -keystore prod/truststore.p12 -storetype PKCS12
```

```bash
keytool -delete -alias server-certificate \
  -keystore prod/truststore-mixed.p12 -storetype PKCS12
```

```bash
keytool -storepasswd -keystore prod/truststore.p12 -storetype PKCS12
```

Estas operaciones son ejemplos independientes. Ejecutarlas sobre copias de trabajo o después de generar un respaldo; adaptar los alias y comprobar que las entradas esperadas continúan presentes. No son pasos obligatorios de la creación inicial.

---

## 15. M12 — Propietarios, permisos e integridad

### Configurar propietario y permisos

```bash
sudo chown appsvc:appsvc prod/truststore.p12
sudo chmod 600 prod/truststore.p12
```

Resultado esperado:

```text
-rw------- 1 appsvc appsvc ... truststore.p12
```

| Permisos | Propietario | Grupo | Otros |
|---|---|---|---|
| 600 | Lectura y escritura | Ninguno | Ninguno |

El usuario `appsvc` es ficticio. Cuando la política requiera separación de privilegios, utilizar propiedad administrativa y acceso de solo lectura para la aplicación.

### Verificar acceso y metadatos

```bash
sudo -u appsvc test -r prod/truststore.p12 && echo 'TrustStore accesible'
stat prod/truststore.p12
sha256sum prod/truststore.p12
```

Verificar también permisos de recorrido de los directorios superiores. La huella del archivo PKCS12 no es la misma que la de sus certificados individuales.

---

## 16. M13 — Configuración de aplicaciones Java

### 16.1. Propiedades JVM

```bash
java -Djavax.net.ssl.trustStore=/opt/app/security/truststore.p12 \
  -Djavax.net.ssl.trustStoreType=PKCS12 \
  -jar application.jar
```

Este comando ilustra la selección del almacén; la aplicación debe proporcionar también la contraseña cuando corresponda mediante un mecanismo seguro. Evitar contraseñas en argumentos visibles, scripts versionados o registros. Un almacén personalizado puede reemplazar las CA predeterminadas para todas las conexiones que utilizan el contexto SSL global.

### 16.2. SSLContext personalizado

```java
KeyStore trustStore = KeyStore.getInstance("PKCS12");
try (InputStream input = new FileInputStream("truststore.p12")) {
    trustStore.load(input, password);
}
TrustManagerFactory tmf = TrustManagerFactory.getInstance(
    TrustManagerFactory.getDefaultAlgorithm());
tmf.init(trustStore);
SSLContext context = SSLContext.getInstance("TLS");
context.init(null, tmf.getTrustManagers(), null);
```

El fragmento supone imports y gestión de contraseña existentes. Es necesario conectar el contexto al cliente HTTP y mantener habilitada la verificación de identidad. En un socket TLS de bajo nivel, configurar explícitamente el algoritmo de identificación HTTPS cuando sea aplicable.

```mermaid
flowchart TD
    A[Aplicación Java] --> B[SSLContext global: propiedades JVM]
    A --> C[SSLContext dedicado: configuración programática]
    B --> D[TrustStore global]
    C --> E[TrustManagerFactory]
    E --> F[TrustStore específico]
```

Un contexto dedicado facilita el aislamiento entre integraciones externas. Comprobar cuál es el TrustStore efectivo antes de modificar archivos.

---

## 17. M14 — Prueba TLS mediante Java

Utilizaremos un programa independiente, compatible en sintaxis con Java 8, que no realiza operaciones de negocio ni presenta una identidad de cliente.

### 17.1. Crear `java/TestTLS.java`

```java
import javax.net.ssl.*;
import java.io.Console;
import java.io.FileInputStream;
import java.net.InetSocketAddress;
import java.net.Socket;
import java.security.KeyStore;
import java.util.Arrays;

public class TestTLS {
    public static void main(String[] args) throws Exception {
        if (args.length != 3) {
            System.err.println("Uso: java TestTLS HOST PORT TRUSTSTORE");
            System.exit(1);
        }
        String host = args[0];
        int port = Integer.parseInt(args[1]);
        String path = args[2];
        Console console = System.console();
        if (console == null) {
            throw new IllegalStateException("Ejecutar desde una terminal interactiva");
        }
        char[] password = console.readPassword("TrustStore password: ");
        KeyStore trustStore = KeyStore.getInstance("PKCS12");
        try {
            try (FileInputStream input = new FileInputStream(path)) {
                trustStore.load(input, password);
            }
        } finally {
            Arrays.fill(password, '\0');
        }
        TrustManagerFactory tmf = TrustManagerFactory.getInstance(
            TrustManagerFactory.getDefaultAlgorithm());
        tmf.init(trustStore);
        SSLContext context = SSLContext.getInstance("TLS");
        context.init(new KeyManager[0], tmf.getTrustManagers(), null);
        SSLSocketFactory factory = context.getSocketFactory();
        try (Socket tcp = new Socket()) {
            tcp.connect(new InetSocketAddress(host, port), 10000);
            try (SSLSocket socket = (SSLSocket) factory.createSocket(tcp, host, port, true)) {
                socket.setSoTimeout(15000);
                SSLParameters parameters = socket.getSSLParameters();
                parameters.setEndpointIdentificationAlgorithm("HTTPS");
                socket.setSSLParameters(parameters);
                socket.startHandshake();
                SSLSession session = socket.getSession();
                System.out.println("Conexion TLS exitosa");
                System.out.println("Protocol: " + session.getProtocol());
                System.out.println("Cipher: " + session.getCipherSuite());
                System.out.println("Peer: " + session.getPeerPrincipal());
            }
        }
    }
}
```

### 17.2. Compilar y ejecutar

```bash
javac java/TestTLS.java
java -cp java TestTLS api.example.com 443 prod/truststore.p12
java -cp java TestTLS test-api.example.com 443 test/truststore.p12
```

Resultado ilustrativo para un servidor que no exige certificado de cliente:

```text
Conexion TLS exitosa
Protocol: TLSv1.2
Cipher: TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
Peer: CN=api.example.com
```

El protocolo y la suite dependen de las capacidades y políticas de ambas partes. No considerar completada una prueba mTLS si no se presentó la identidad de cliente.

---

## 18. M15 — Diagnóstico TLS con Java JSSE

### Activar registros

```bash
java -Djavax.net.debug=ssl,handshake,trustmanager \
  -cp java TestTLS test-api.example.com 443 test/truststore.p12 \
  2> logs/java-tls-test.log
```

### Filtrar mensajes relevantes

```bash
grep -iE 'CertificateRequest|Found trusted certificate|No X.509|bad_certificate|PKIX' logs/java-tls-test.log
```

| Mensaje | Interpretación |
|---|---|
| `Found trusted certificate` | Se encontró un certificado de confianza; no demuestra por sí solo que el handshake finalizó |
| `CertificateRequest` | El servidor solicita autenticación de cliente |
| `No X.509 cert selected` | No se seleccionó una identidad local adecuada |
| `PKIX path building failed` | Falló la construcción de la ruta de confianza |
| `bad_certificate` | Alerta relacionada con certificados; interpretar según emisor y etapa |
| `handshake_failure` | No pudo completarse la negociación |

```mermaid
flowchart TD
    A[Inicio de negociación TLS] --> B{¿Validación del servidor correcta?}
    B -->|No| C[Revisar TrustStore, cadena e identidad]
    B -->|Sí| D{¿Solicita certificado de cliente?}
    D -->|Sí| E[Revisar KeyStore y selección de identidad]
    D -->|No| F[Continuar handshake]
    E --> F
    F --> G{¿Handshake completo?}
    G -->|Sí| H[Prueba TLS satisfactoria]
    G -->|No| I[Analizar alerta y registros]
```

Los registros detallados deben protegerse y desactivarse después del diagnóstico. Pueden contener información de infraestructura y certificados de identidad.

---

## 19. M16 — Prueba completa de autenticación mTLS

La autenticación mutua requiere que el cliente confíe en el servidor y que el servidor pueda autenticar al cliente.

| KeyStore de identidad | TrustStore de confianza |
|---|---|
| Certificado de cliente | CA raíz autorizada |
| Clave privada | CA intermedia autorizada, si aplica |
| Cadena de identidad | Entradas de confianza |

### 19.1. Inspeccionar el KeyStore existente

```bash
keytool -list -v -keystore client-keystore.p12 -storetype PKCS12
```

Debe existir una entrada `PrivateKeyEntry` con certificado vigente y autorizado por el proveedor. Revisar su cadena y propósito de autenticación de cliente.

### 19.2. Cargar el KeyStore en Java

El siguiente fragmento complementa `TestTLS.java`. Las variables de ruta y contraseñas deben obtenerse de forma segura; no son valores literales de ejemplo. Reemplazar la inicialización original del contexto por esta variante y conservar el timeout y la verificación HTTPS del programa anterior.

```java
KeyStore keyStore = KeyStore.getInstance("PKCS12");
try (FileInputStream input = new FileInputStream(keyStorePath)) {
    keyStore.load(input, keyStorePassword);
}
KeyManagerFactory kmf = KeyManagerFactory.getInstance(
    KeyManagerFactory.getDefaultAlgorithm());
kmf.init(keyStore, keyPassword);
SSLContext context = SSLContext.getInstance("TLS");
context.init(kmf.getKeyManagers(), tmf.getTrustManagers(), null);
```

Limpiar las matrices de contraseña con `Arrays.fill` después de utilizarlas. La contraseña de la clave puede depender de la configuración del proveedor PKCS12.

### 19.3. Arquitectura mTLS

```mermaid
flowchart LR
    subgraph C[Cliente Java]
        CT[TrustStore: CA del servidor]
        CK[KeyStore: identidad del cliente]
    end
    subgraph S[Servidor TLS]
        SK[KeyStore: identidad del servidor]
        ST[TrustStore: CA del cliente]
    end
    SK -->|Certificado y prueba de identidad| CT
    CK -->|Certificado y prueba de identidad| ST
```

La clave privada nunca se transmite. Durante TLS se utiliza para producir una prueba criptográfica de posesión. La validación mTLS debe completarse antes de considerar exitosa la conexión; después se requiere una prueba funcional autorizada.

---

## 20. M17 — Resolución de errores frecuentes

| Error | Causa posible | Acción recomendada |
|---|---|---|
| `unable to load certificate` | Archivo o formato inválido | Inspeccionar contenido y formato |
| `PEM_read_bio:no start line` | Falta el bloque PEM | Corregir extracción o conversión |
| `alias already exists` | Entrada previamente registrada | Comparar huellas antes de sustituir |
| `Keystore was tampered with` | Contraseña incorrecta o integridad | Verificar contraseña, formato y archivo |
| `PKIX path building failed` | Ruta de confianza inválida | Revisar cadena y TrustStore efectivo |
| `certificate_expired` | Certificado vencido | Identificar certificado afectado |
| `bad_certificate` | Certificado rechazado o identidad ausente | Revisar registros TLS y mTLS |
| `Permission denied` | Permisos insuficientes | Revisar propietario y directorios |
| `Read timed out` | Tiempo de espera agotado | Identificar etapa del fallo |
| `Connection refused` | Puerto o servicio inaccesible | Revisar conectividad y disponibilidad |

### Matriz de diagnóstico rápido

| Problema | Comando inicial |
|---|---|
| PKIX | `keytool -list -v -keystore truststore.p12 -storetype PKCS12` |
| bad_certificate | `java -Djavax.net.debug=ssl,handshake,trustmanager -cp java TestTLS HOST 443 truststore.p12` |
| PEM inválido | `openssl x509 -in cert.pem -noout -text` |
| Alias duplicado | `keytool -list -v -alias ALIAS -keystore truststore.p12 -storetype PKCS12` |
| Permisos | `stat truststore.p12` |

Sustituir `HOST`, `ALIAS` y rutas por valores del entorno autorizado. No desactivar la validación TLS para resolver estos errores.

---

## 21. M18 — Renovación y actualización de certificados

La renovación de un certificado final no implica necesariamente actualizar el TrustStore, especialmente cuando la confianza se establece mediante CA autorizadas.

```mermaid
flowchart TD
    A[Renovación del certificado remoto] --> B{¿La nueva cadena termina en una CA autorizada?}
    B -->|Sí| C[Validar identidad, vigencia y restricciones]
    C --> D[Posiblemente no requiere cambio de TrustStore]
    B -->|No| E[Evaluar nueva CA con el proveedor]
    E --> F[Actualizar confianza solo tras autorización]
    D --> G[Pruebas TLS, mTLS y funcionales]
    F --> G
```

La fecha `notBefore` no demuestra cuándo se instaló o activó un certificado. Comparar cadenas anteriores y actuales, huellas digitales, claves y configuración efectiva para identificar qué cambió realmente. No atribuir automáticamente un error PKIX a la renovación del certificado final si existe una CA válida en el almacén.

---

## 22. M19 — Automatización mediante Bash

### Script `scripts/download-certificates.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

if [ "$#" -ne 3 ]; then
    echo "Uso: $0 HOST PORT DIRECTORIO"
    exit 1
fi
HOST="$1"
PORT="$2"
DEST="$3"
umask 077
mkdir -p "$DEST"
WORK=$(mktemp -d)
trap 'rm -rf "$WORK"' EXIT

echo "Consultando $HOST:$PORT"
TLS_STATUS=0
openssl s_client -connect "$HOST:$PORT" -servername "$HOST" \
    -showcerts </dev/null > "$WORK/chain.txt" 2> "$WORK/tls.log" || TLS_STATUS=$?

awk -v dir="$WORK" '
/-----BEGIN CERTIFICATE-----/ {
    n++
    p=1
    f=dir "/cert-" n ".pem"
}
p { print > f }
/-----END CERTIFICATE-----/ {
    p=0
    close(f)
}
' "$WORK/chain.txt"

shopt -s nullglob
CERTS=("$WORK"/cert-*.pem)
if [ "${#CERTS[@]}" -eq 0 ]; then
    echo "No se obtuvieron certificados"
    cat "$WORK/tls.log" >&2
    exit 1
fi
for cert in "${CERTS[@]}"; do
    echo "=================================="
    echo "Archivo: $(basename "$cert")"
    openssl x509 -in "$cert" -noout -subject -issuer -dates -fingerprint -sha256
done
OUT=$(mktemp -d "$DEST/$(date +%Y%m%d-%H%M%S)-XXXXXX")
cp "${CERTS[@]}" "$OUT/"
cp "$WORK/chain.txt" "$WORK/tls.log" "$OUT/"
echo "Certificados guardados en: $OUT"
if [ "$TLS_STATUS" -ne 0 ]; then
    echo "Advertencia: OpenSSL devolvio un estado distinto de cero"
    echo "Revisar el archivo tls.log"
fi
echo "Pendiente: validar autenticidad y cadena de confianza"
```

### Configurar permisos y ejecutar

```bash
chmod 700 scripts/download-certificates.sh
./scripts/download-certificates.sh api.example.com 443 prod
./scripts/download-certificates.sh test-api.example.com 443 test
```

El script conserva cada descarga en un directorio con marca temporal y sufijo único para no sobrescribir evidencias. No importa automáticamente certificados. Un código de salida cero de `s_client` no implica necesariamente confianza válida; la validación debe hacerse por separado.

---

## 23. M20 — Respaldo, despliegue y reversión

### 23.1. Respaldar el TrustStore existente

```bash
STAMP=$(date +%Y%m%d-%H%M%S)
cp -p /opt/app/security/truststore.p12 "backup/truststore-$STAMP.p12"
sha256sum "backup/truststore-$STAMP.p12"
```

Ejecutar con los permisos administrativos necesarios y proteger los respaldos. Registrar también la configuración y referencia segura a la contraseña, sin copiar secretos a la documentación.

### 23.2. Preparar el archivo para despliegue

```bash
sudo install -o appsvc -g appsvc -m 600 \
  prod/truststore.p12 /opt/app/security/truststore.p12.new
```

Comprobar la legibilidad, huella, configuración de contraseña y compatibilidad del archivo preparado antes de sustituir el original.

### 23.3. Sustitución controlada

Después de completar las pruebas en TEST y obtener autorización:

```bash
sudo mv -f /opt/app/security/truststore.p12.new /opt/app/security/truststore.p12
```

Al mantener el archivo temporal en el mismo directorio se facilita una sustitución atómica en el mismo sistema de archivos. Si el `SSLContext` está en memoria, recargar o reiniciar de forma controlada según la aplicación. Verificar también políticas de seguridad del sistema, como SELinux, cuando apliquen.

### 23.4. Reversión

Sustituir `FECHA` por el respaldo previamente identificado y verificado:

```bash
sudo install -o appsvc -g appsvc -m 600 \
  backup/truststore-FECHA.p12 /opt/app/security/truststore.p12.new
sudo mv -f /opt/app/security/truststore.p12.new /opt/app/security/truststore.p12
```

Restaurar también la configuración anterior si cambió, recargar la aplicación y repetir las pruebas funcionales.

```mermaid
flowchart TD
    A[TrustStore actual] --> B[Respaldo e inventario]
    B --> C[Nuevo TrustStore]
    C --> D[Validación TEST]
    D --> E[Despliegue autorizado PROD]
    E --> F{¿Validación funcional correcta?}
    F -->|Sí| G[Confirmar y documentar]
    F -->|No| H[Revertir y validar nuevamente]
```

---

## 24. Referencia rápida de comandos

| Actividad | Herramienta y operación |
|---|---|
| Consultar servidor remoto | `openssl s_client` |
| Inspeccionar certificado | `openssl x509 -text -noout` |
| Consultar vigencia | `openssl x509 -noout -dates` |
| Verificar vencimiento | `openssl x509 -checkend 0` |
| Obtener SHA-256 | `openssl x509 -fingerprint -sha256` |
| Validar cadena | `openssl verify` |
| Crear TrustStore | `keytool -importcert` |
| Consultar TrustStore | `keytool -list -v` |
| Exportar certificado | `keytool -exportcert` |
| Eliminar certificado | `keytool -delete` |
| Cambiar alias | `keytool -changealias` |
| Cambiar contraseña | `keytool -storepasswd` |
| Cambiar propietario | `chown` |
| Cambiar permisos | `chmod` |
| Consultar metadatos | `stat` |
| Verificar integridad | `sha256sum` |
| Diagnóstico Java | `-Djavax.net.debug` |

---

## 25. Checklist operativo

- [ ] Identificar el endpoint y puerto correctos.
- [ ] Identificar la JVM efectiva de la aplicación.
- [ ] Descargar la cadena TLS.
- [ ] Extraer correctamente los certificados PEM.
- [ ] Comprobar la identidad de cada certificado.
- [ ] Verificar las fechas de vigencia.
- [ ] Comparar huellas digitales SHA-256.
- [ ] Obtener autoridades certificadoras oficiales.
- [ ] Validar criptográficamente la cadena y el hostname.
- [ ] Generar TrustStores independientes.
- [ ] Verificar alias y tipos de entrada.
- [ ] Configurar propietarios y permisos.
- [ ] Calcular huellas de integridad.
- [ ] Realizar pruebas TLS con Java.
- [ ] Realizar pruebas mTLS cuando corresponda.
- [ ] Respaldar los almacenes anteriores.
- [ ] Implementar y validar en TEST.
- [ ] Autorizar el despliegue en PROD.
- [ ] Validar las operaciones funcionales.
- [ ] Documentar el cambio y procedimiento de reversión.

---

## 26. Conclusiones

La administración de TrustStores debe considerarse un proceso integral de ingeniería y seguridad, no únicamente una actividad de importación de certificados.

Un procedimiento adecuado requiere verificar la procedencia y autenticidad de los certificados, seleccionar correctamente las autoridades de confianza, separar los almacenes de identidad y confianza, validar mediante la misma tecnología utilizada por la aplicación y mantener mecanismos de respaldo y reversión.

La utilización de autoridades certificadoras como anclas de confianza permite construir integraciones más mantenibles, siempre que se conserve la validación de identidad del servidor y se respeten las políticas de seguridad correspondientes.

**El objetivo no es únicamente conseguir que una conexión funcione, sino garantizar que funcione de manera segura, verificable, mantenible y reproducible.**

Nota de alcance: los comandos y ejemplos utilizan dominios ficticios y deben adaptarse a un entorno autorizado. La guía no constituye evidencia de una prueba integral de una infraestructura real. El fragmento mTLS requiere integrar la gestión de identidad y secretos de la aplicación.

---

## 27. Referencias técnicas

| Referencia | Documentación |
|---|---|
| Java Keytool | [Oracle — Keytool Reference](https://docs.oracle.com/javase/8/docs/technotes/tools/unix/keytool.html) |
| Java JSSE | [Java Secure Socket Extension Reference Guide](https://docs.oracle.com/javase/8/docs/technotes/guides/security/jsse/JSSERefGuide.html) |
| OpenSSL | [Documentación oficial](https://docs.openssl.org/) |
| OpenSSL s_client | [Referencia de comandos](https://docs.openssl.org/3.0/man1/openssl-s_client/) |
| OpenSSL verify | [Referencia de validación](https://docs.openssl.org/3.0/man1/openssl-verify/) |
| PKI y X.509 | [RFC 5280](https://www.rfc-editor.org/info/rfc5280/) |
| PKCS12 | [RFC 7292](https://www.rfc-editor.org/info/rfc7292/) |
| Identidad de servicios TLS | [RFC 9525](https://www.rfc-editor.org/info/rfc9525/) |
