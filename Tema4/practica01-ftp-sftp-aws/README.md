## Tarea 10. Comparativa entre FTP y SFTP

### 1. ¿Qué protocolo cifra tanto las credenciales como los datos transferidos?

SFTP cifra tanto las credenciales como los archivos transferidos, ya que funciona sobre una conexión SSH. En cambio, FTP tradicional transmite la información sin cifrar.

### 2. ¿Sobre qué servicio y puerto funciona SFTP por defecto?

SFTP funciona sobre el servicio SSH (OpenSSH en nuestra instancia Ubuntu) y utiliza por defecto el puerto TCP 22.

### 3. ¿Qué riesgos de seguridad presenta FTP tradicional?

FTP transmite las contraseñas y los datos en texto claro, por lo que un atacante que consiga interceptar el tráfico podría obtener información confidencial. Además, no protege por sí mismo la integridad ni la autenticidad de las comunicaciones.

### 4. ¿Qué diferencias existen entre el modo activo y el pasivo de FTP?

En el modo activo, el cliente establece la conexión de control al puerto 21 y el servidor inicia la conexión de datos hacia el cliente. En nuestra práctica utilizamos este modo desde CMD de Windows y conseguimos ejecutar `ls`, `put` y `get` correctamente.

En el modo pasivo, el cliente inicia tanto la conexión de control como la de datos. El servidor indica un puerto disponible para la transferencia.

En AWS EC2 configuramos los puertos `40000-40100` y la directiva `pasv_address=54.81.253.133` porque la instancia se encuentra detrás de NAT y necesita comunicar su dirección IP pública a los clientes.

### 5. ¿Qué ventajas ofrece SFTP frente a FTP en producción y en la nube?

SFTP ofrece mayor seguridad porque cifra las comunicaciones, permite autenticación mediante claves SSH y utiliza normalmente un único puerto, el 22. Esto facilita la configuración de los firewalls y reduce la exposición de puertos.

Por estas razones, SFTP es una opción más adecuada que FTP tradicional para transferir archivos sensibles en entornos de producción.