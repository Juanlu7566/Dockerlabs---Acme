# DockerLabs · Acme

Desplegué Acme en DockerLabs, identifiqué dos servicios expuestos y obtuve las dos flags del laboratorio. El ejercicio puso de manifiesto dos fallos de configuración: credenciales visibles antes de autenticarse por SSH y una shell con el bit SUID habilitado.

## 1. Despliegue y conectividad

Descargué el paquete de Acme y desplegué el contenedor. En mi entorno, DockerLabs le asignó la IP privada `172.17.0.2`. Desde Kali comprobé la conectividad con cuatro solicitudes ICMP: las cuatro recibieron respuesta.

![Salida del despliegue con la IP del contenedor](capturas/01-despliegue.png)

![Cuatro respuestas ICMP y cero paquetes perdidos](capturas/02-conectividad.png)

## 2. Reconocimiento de servicios

El escaneo de servicios y versiones detectó dos puertos TCP abiertos.

| Puerto | Servicio | Versión detectada |
| --- | --- | --- |
| 22/tcp | SSH | OpenSSH 8.9p1 Ubuntu 3ubuntu0.16 |
| 80/tcp | HTTP | Apache httpd 2.4.52 (Ubuntu) |

![Resultado del escaneo con los puertos 22 y 80 abiertos](capturas/03-servicios.png)

## 3. Credenciales expuestas y acceso de usuario

El portal web estaba en modo mantenimiento y remitía al aviso de bienvenida de SSH. El banner mostraba credenciales temporales antes de la autenticación. La cuenta aceptó esas credenciales y la sesión quedó asociada al UID 1000. En el directorio personal encontré la primera flag, en `user.txt`.

![Portal de Acme en modo mantenimiento](capturas/04-portal.png)

![Banner SSH previo a la autenticación, con las credenciales ocultas](capturas/05-banner-ssh.png)

![La sesión SSH muestra el UID 1000](capturas/06-identidad-usuario.png)

![Lectura de user.txt con la flag visible](capturas/07-flag-usuario.png)

## 4. Escalada de privilegios y segunda flag

Al revisar los ejecutables con el bit SUID, encontré que Bash lo tenía habilitado. La escalada dio lugar a una **shell con UID efectivo de root**. La salida de `id` mostraba que el UID real seguía siendo 1000, mientras que el UID efectivo era 0. La segunda flag estaba en `/root/root.txt`.

![La salida de id muestra UID real 1000 y UID efectivo 0](capturas/08-identidad-efectiva.png)

![Lectura de root.txt con la flag visible](capturas/09-flag-root.png)

## Mitigaciones

- **SSH.** Retirar las credenciales del banner y rotar la contraseña expuesta. Usar el aviso previo a la autenticación para información que se pueda divulgar.
- **Permisos locales.** Retirar el bit SUID de Bash y auditar los ejecutables SUID para conservar únicamente los que lo necesiten.
