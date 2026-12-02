# Práctica: HTTPS con Let's Encrypt, Docker y Docker Compose

**Repositorio:** https://github.com/adas198780/practica-https-docker  
**Sitio web con HTTPS:** https://adas198780.duckdns.org

## Descripción del docker-compose.yml

El archivo `docker-compose.yml` define 4 servicios:

- **mysql** (`mysql:9.1`): base de datos de PrestaShop. Usa el volumen `mysql_data` para guardar los datos y solo está en la red `backend-network`. No expone puertos al exterior.
- **phpmyadmin** (`phpmyadmin:5.2.1`): administración web de la base de datos.
- **prestashop** (`prestashop/prestashop:8`): la tienda online. Se conecta a MySQL por la red `backend-network` y recibe las peticiones por `frontend-network`.
- **https-portal** (`steveltn/https-portal:1`): proxy inverso con Nginx que obtiene y renueva automáticamente el certificado de Let's Encrypt. Es el único servicio que publica los puertos 80 y 443.
  - `DOMAINS`: indica el dominio y a qué servicio se redirigen las peticiones (`adas198780.duckdns.org -> http://prestashop:80`).
  - `STAGE`: primero se usó `staging` para probar y después `production` para obtener el certificado válido.

Las variables (contraseñas y dominio) están en un archivo `.env`. En el repositorio se incluye `.env.example` sin las contraseñas reales.

## Acciones realizadas

1. Creación de una instancia EC2 (Ubuntu, 20 GB) con una IP elástica y el grupo de seguridad con los puertos 22, 80 y 443 abiertos.
2. Registro del dominio gratuito `adas198780.duckdns.org` en DuckDNS apuntando a la IP de la instancia.
3. Instalación de Docker y Docker Compose.
4. Creación de los archivos `.env` y `docker-compose.yml` y despliegue con `docker compose up -d`.
5. Problemas resueltos:
   - El puerto 80 estaba ocupado por un Apache de una práctica anterior. Se detuvo con `sudo systemctl stop apache2` y `sudo systemctl disable apache2`.
   - PrestaShop no detectaba HTTPS porque recibe las peticiones por HTTP desde https-portal. Se añadió `SetEnvIf X-Forwarded-Proto https HTTPS=on` al `.htaccess` de PrestaShop.
6. Prueba con `STAGE: 'staging'` y después cambio a `STAGE: 'production'` para obtener el certificado válido de Let's Encrypt.
7. Instalación de PrestaShop y activación de SSL en *Parámetros de la tienda → General*.

## Capturas

![Captura 1](brave_Sxz72m207d.png)
![Captura 2](brave_m6x48l01xQ.png)
![Captura 3](6wwd4n4Mdt.png)
![Captura 4](brave_pdxBhF3Tdw.png)
![Captura 5](brave_RP6jQO2ZuY.png)
