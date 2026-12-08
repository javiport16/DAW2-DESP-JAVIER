# Práctica 02: Nextcloud sobre AWS EC2 con Docker Compose

## 1. Datos del alumno

- **Nombre:** Javier Portela Cárdenas
- **GitHub:** javiport16
- **Módulo:** Despliegue de Aplicaciones Web
- **IP pública utilizada:** 18.232.129.125

## 2. Infraestructura desplegada

He reutilizado la instancia EC2 de la Práctica 01 para desplegar una plataforma de almacenamiento y compartición de archivos mediante Nextcloud.

| Elemento | Configuración |
|---|---|
| Proveedor | AWS Academy |
| Instancia | tema4-pract01-ec2-ftp-javiport16 |
| Sistema operativo | Ubuntu Server 24.04 |
| Tipo de instancia | t3a.medium |
| Hostname | ftp-javiport16 |
| IP pública | 18.232.129.125 |
| Contenedores | Nextcloud y MariaDB |
| Orquestación | Docker Compose |

### Security Group

He configurado las reglas de entrada necesarias:

| Puerto TCP | Servicio |
|---|---|
| 22 | SSH |
| 80 | HTTP / Nextcloud |
| 443 | HTTPS (puerto permitido, servicio no configurado) |

También se conservaron los puertos 21 y 40000-40100 de la práctica anterior de FTP.

## 3. Instalación de Docker y Docker Compose

He instalado Docker en Ubuntu mediante el siguiente comando:

```bash
curl -fsSL https://get.docker.com | sh
```

He comprobado la instalación utilizando:

```bash
docker --version
docker compose version
```

Docker permite ejecutar las aplicaciones en contenedores aislados, mientras que Docker Compose facilita la configuración y administración conjunta de varios servicios.

## 4. Configuración de Nextcloud y MariaDB

He creado el directorio `/home/ubuntu/nextcloud` y el archivo `docker-compose.yml`.

La configuración incluye dos servicios:

- **MariaDB:** almacena la información de la base de datos de Nextcloud.
- **Nextcloud:** proporciona la interfaz web para gestionar, subir, descargar y compartir archivos.

He configurado el puerto `80:80` para permitir el acceso desde el navegador y dos volúmenes persistentes:

- `db_data`: datos de MariaDB.
- `nextcloud_data`: archivos y configuración de Nextcloud.

Las contraseñas de la base de datos se almacenan en un archivo `.env`, que no se incluye en el repositorio por seguridad.

El archivo `docker-compose.yml` está disponible en este repositorio.

## 5. Despliegue de los contenedores

He arrancado los servicios con:

```bash
sudo docker compose up -d
```

Después he comprobado los contenedores mediante:

```bash
sudo docker compose ps
```

He accedido a la aplicación desde el navegador utilizando:

`http://18.232.129.125`

Durante la instalación inicial he creado una cuenta de administrador para gestionar Nextcloud.

## 6. Gestión de usuarios

He creado un grupo llamado `alumnos` y dos cuentas de usuario:

| Usuario | Nombre mostrado | Grupo |
|---|---|---|
| javiport16_1 | Javier 1 | alumnos |
| javiport16_2 | Javier 2 | alumnos |

Los usuarios permiten acceder de forma individual a la plataforma y controlar los permisos sobre los archivos compartidos.

## 7. Gestión de archivos

Desde la interfaz web de Nextcloud he creado las siguientes carpetas:

```text
Backups/
Documentacion/
Practica02/
```

En la carpeta `Practica02` he subido el archivo `prueba_javiport16.txt`, utilizado anteriormente en la Práctica 01.

He comprobado que es posible visualizar y gestionar los archivos directamente desde el navegador.

## 8. Compartición de archivos

He probado dos métodos de compartición:

### Compartición interna

He compartido `prueba_javiport16.txt` con el usuario `javiport16_1`, utilizando permisos de solo lectura.

### Enlace público

He generado un enlace público para permitir el acceso al archivo desde el navegador sin iniciar sesión.

He comprobado que el enlace permite visualizar su contenido.

## 9. Análisis de Nextcloud

### 1. ¿Qué ventajas presenta Nextcloud frente a FTP?

Nextcloud ofrece una interfaz web que permite gestionar archivos de manera más sencilla, sin necesitar un cliente FTP específico.

Además, permite compartir archivos mediante enlaces, organizar carpetas y administrar usuarios y permisos desde una misma plataforma.

### 2. ¿Qué ventajas presenta frente a SFTP?

Aunque SFTP permite transferir archivos de forma segura, Nextcloud incorpora funciones adicionales, como la compartición de archivos, la gestión de permisos, la sincronización y la colaboración entre usuarios.

SFTP está más orientado a transferencias de archivos, mientras que Nextcloud funciona como una plataforma completa de almacenamiento y colaboración.

Para que Nextcloud ofrezca comunicaciones seguras por Internet es necesario configurar HTTPS.

### 3. ¿Qué aporta el acceso web?

El acceso web permite utilizar Nextcloud desde un navegador sin instalar un programa de transferencia de archivos.

Facilita subir, descargar, organizar y compartir documentos desde diferentes dispositivos y sistemas operativos.

### 4. ¿Qué ventajas aporta la gestión de usuarios?

La gestión de usuarios permite crear cuentas individuales, organizarlas en grupos y establecer permisos diferentes.

En esta práctica he creado el grupo `alumnos` y los usuarios `javiport16_1` y `javiport16_2`.

Esto permite controlar quién puede acceder a cada archivo y compartir información con usuarios concretos.

## 10. Conclusiones

Durante esta práctica he aprendido a desplegar una plataforma de almacenamiento de archivos en AWS EC2 utilizando Docker Compose.

He configurado dos contenedores, Nextcloud y MariaDB, y he comprobado su funcionamiento mediante una interfaz web.

También he aprendido a crear usuarios y grupos, organizar archivos y compartir información mediante permisos internos y enlaces públicos.

Nextcloud ofrece más posibilidades de gestión y colaboración que un servidor FTP tradicional.

Para utilizar esta instalación en un entorno de producción sería necesario configurar HTTPS, proteger las credenciales, realizar copias de seguridad y aplicar medidas adicionales de seguridad.