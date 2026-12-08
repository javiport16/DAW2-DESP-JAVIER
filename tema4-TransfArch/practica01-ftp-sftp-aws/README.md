# Práctica 01: FTP y SFTP sobre AWS EC2

## 1. Datos del alumno

- **Nombre:** Javier Portela Cárdenas
- **Usuario de GitHub:** javiport16
- **Módulo:** Despliegue de Aplicaciones Web
- **IP pública utilizada:** 54.81.253.133

## 2. Infraestructura AWS EC2

He desplegado una instancia EC2 en AWS Academy con las siguientes características:

| Elemento | Configuración |
|---|---|
| Nombre | tema4-pract01-ec2-ftp-javiport16 |
| Sistema operativo | Ubuntu Server 24.04 LTS |
| Tipo de instancia | t3a.medium |
| Hostname | ftp-javiport16 |
| IP pública | 54.81.253.133 |
| Servidor FTP | VSFTPD |
| Servidor SFTP | OpenSSH |

### Reglas del Security Group

| Protocolo | Puerto | Uso |
|---|---|---|
| TCP | 22 | SSH y SFTP |
| TCP | 21 | FTP |
| TCP | 40000-40100 | FTP pasivo |

Las reglas se configuraron para permitir las conexiones desde mi dirección IP pública.

## 3. Usuarios y grupos

He creado los siguientes elementos en Ubuntu:

- **Grupo:** `grupo_javiport16`
- **Usuario FTP/SFTP:** `ftp_javiport16`

He comprobado su creación utilizando los comandos `groups` e `id`.

## 4. Configuración de VSFTPD

He instalado VSFTPD y modificado el archivo `/etc/vsftpd.conf`.

### Acceso local y escritura

```ini
local_enable=YES
write_enable=YES
```

Estas directivas permiten que los usuarios locales inicien sesión y realicen operaciones de escritura.

### Banner personalizado

```ini
ftpd_banner=Servidor FTP de Javier Portela Cárdenas (javiport16)
```

### Configuración del modo pasivo

```ini
pasv_enable=YES
pasv_min_port=40000
pasv_max_port=40100
pasv_address=54.81.253.133
```

Esta configuración permite utilizar FTP pasivo detrás del NAT de AWS.

## 5. Pruebas realizadas

### FileZilla: FTP pasivo

He configurado FileZilla Client para conectarme mediante FTP al puerto 21, utilizando el usuario `ftp_javiport16`.

He comprobado el acceso al directorio remoto `/home/ftp_javiport16` y realizado pruebas de transferencia con el archivo `prueba_javiport16.txt`.

### Terminal Windows: FTP activo

He utilizado el cliente FTP de Windows desde CMD.

Las pruebas realizadas fueron:

- `ls`: listado correcto de archivos.
- `put`: subida correcta de 116 bytes.
- `get`: descarga correcta de 116 bytes.
- `bye`: cierre correcto de la sesión.

El servidor respondió con los mensajes `PORT command successful` y `226 Transfer complete`.

### SFTP: transferencia segura

He establecido una conexión SFTP mediante SSH y una clave privada.

He descargado correctamente los archivos:

- `config/vsftpd.conf`
- `evidencias/estado_servidor.txt`

## 6. Comparativa entre FTP y SFTP

### 1. ¿Qué protocolo cifra las credenciales y los datos?

SFTP cifra las credenciales y los archivos transferidos mediante SSH. FTP tradicional no proporciona cifrado.

### 2. ¿Sobre qué servicio y puerto funciona SFTP?

SFTP funciona sobre SSH y utiliza por defecto el puerto TCP 22.

### 3. ¿Qué riesgos presenta FTP tradicional?

FTP transmite las credenciales y los datos sin cifrar, por lo que pueden ser interceptados. Tampoco ofrece por sí mismo protección criptográfica de integridad ni autenticidad.

### 4. ¿Qué diferencia hay entre el modo activo y el pasivo?

En modo activo, el servidor FTP inicia la conexión de datos hacia el cliente. En modo pasivo, el cliente establece ambas conexiones.

En AWS es necesario configurar `pasv_address` para anunciar la IP pública del servidor, ya que la instancia utiliza una dirección privada detrás de NAT.

### 5. ¿Qué ventajas ofrece SFTP?

SFTP cifra las comunicaciones, admite autenticación mediante claves SSH y utiliza un único puerto por defecto. Por ello, es más adecuado para transferencias seguras en entornos de producción.

## 7. Incidencias y soluciones

Durante la práctica surgieron varios problemas:

- **Conexión SSH:** se solucionó revisando las reglas del Security Group.
- **Permisos de `vockey.pem`:** se corrigieron los permisos de la clave privada en Windows mediante `icacls`.
- **Conexión FileZilla:** se revisó el puerto 21 y se comprobó su accesibilidad con `Test-NetConnection`.
- **FTP detrás de NAT:** se configuraron los puertos pasivos y la IP pública del servidor.

## 8. Conclusiones

En esta práctica he aprendido a desplegar un servidor FTP en AWS EC2, configurar usuarios y grupos, administrar reglas de seguridad y realizar transferencias mediante FTP y SFTP.

He comprobado el funcionamiento de FTP en modo activo y pasivo, así como las diferencias de seguridad entre ambos protocolos.

SFTP resulta más adecuado para entornos reales porque cifra la comunicación y permite utilizar claves SSH para la autenticación.