# Guía paso a paso: Instalar PHP-FPM con Docker y conectarlo a Nginx en Ubuntu

Esta guía explica cómo levantar un contenedor de **PHP-FPM** con soporte para bases de datos MySQL (`PDO` y `mysqli`) y conectarlo a un servidor **Nginx** existente dentro de una red compartida de Docker.

---

## Estructura final de carpetas

Al terminar toda la configuración, el directorio `/opt` de tu servidor quedará organizado de esta manera:

```text
/opt/
├── nginx-server/
│   ├── docker-compose.yml   <-- Configuración del contenedor Nginx
│   ├── default.conf         <-- Reglas de rutas para frontend y PHP
│   └── html/                <-- Archivos del frontend (HTML, CSS, JS)
├── mysql/
│   └── docker-compose.yml   <-- Configuración de tu base de datos MySQL
└── php/
    ├── Dockerfile           <-- Instrucciones para instalar PDO y mysqli
    ├── docker-compose.yml   <-- Configuración del contenedor PHP-FPM
    ├── .env                 <-- Credenciales de la base de datos
    └── src/                 <-- Carpeta donde irá tu código PHP (Backend)
        └── includes/
```

---

## Antes de empezar: ¿Cómo usar el editor `nano`?

Durante esta guía crearás y editarás varios archivos desde la terminal usando el editor **nano**. Siempre que veas un comando como `sudo nano nombre_archivo`:

1. Se abrirá una pantalla en la terminal donde puedes escribir o pegar el código (en muchas terminales se pega con **clic derecho** o **Ctrl + Shift + V**).
2. Para **guardar** los cambios: pulsa **`Ctrl + O`** y luego **`Enter`**.
3. Para **salir** del editor: pulsa **`Ctrl + X`**.

---

## Paso 1: Crear las carpetas para PHP

Conéctate a tu servidor Ubuntu y crea la estructura de directorios necesaria dentro de `/opt`:

```bash
sudo mkdir -p /opt/php/src/includes
cd /opt/php
```

* `mkdir -p` crea toda la ruta de carpetas de golpe (`php`, `src` e `includes`).
* `cd /opt/php` te sitúa dentro de la carpeta principal de PHP para empezar a trabajar.

---

## Paso 2: Crear el `Dockerfile` (Extensiones de base de datos)

Por defecto, la imagen oficial de PHP no trae activadas las herramientas para conectarse a MySQL. El `Dockerfile` sirve para instalarlas automáticamente al crear el contenedor.

1. Crea y abre el archivo:
   ```bash
   sudo nano /opt/php/Dockerfile
   ```
2. Escribe o pega estas dos líneas dentro del archivo:
   ```dockerfile
   FROM php:8.3-fpm
   RUN docker-php-ext-install pdo pdo_mysql mysqli
   ```
3. Guarda (**`Ctrl + O`**, **`Enter`**) y sal (**`Ctrl + X`**).

> **⚠️ Error común: `FROM: command not found`**
> No pegues las líneas `FROM` y `RUN` directamente en la terminal de Ubuntu. Esas instrucciones no son comandos de Linux, sino órdenes que Docker leerá desde dentro del archivo `Dockerfile`.

---

## Paso 3: Crear el archivo `.env` (Credenciales)

Aquí guardarás los datos de conexión a tu base de datos para no escribir contraseñas dentro del código PHP.

1. Crea y abre el archivo:
   ```bash
   sudo nano /opt/php/.env
   ```
2. Pega el siguiente contenido y **cambia los valores por los de tu base de datos**:
   ```env
   DB_HOST=mysql-container
   DB_NAME=my_database
   DB_USER=usuario_app
   DB_PASS=cambia_esta_contraseña
   ```
   *(Nota: `DB_HOST` debe coincidir exactamente con el nombre de tu contenedor de MySQL).*
3. Guarda y sal de `nano`.
4. Protege el archivo para que solo el administrador pueda leerlo:
   ```bash
   sudo chmod 600 /opt/php/.env
   ```

---

## Paso 4: Averiguar el nombre de tu red de Docker

Para que **Nginx**, **PHP-FPM** y **MySQL** puedan hablar entre ellos, deben estar conectados a la misma red interna de Docker.

1. Lista las redes disponibles en tu servidor:
   ```bash
   sudo docker network ls
   ```
2. Si no sabes cuál están usando tus otros contenedores, consulta directamente la red de Nginx con este comando:
   ```bash
   sudo docker inspect nginx-web --format='{{range $k, $v := .NetworkSettings.Networks}}{{$k}} {{end}}'
   ```
   En nuestro caso, la red compartida se llama **`mi_red`** (si la tuya tiene otro nombre, úsalo en los siguientes pasos).

> **⚠️ Error común: Confundir la IP del servidor con la red de Docker**
> En la configuración de Docker **no** se pone la IP de la máquina virtual (por ejemplo `192.168.248.129`), sino el **nombre de la red interna** (`mi_red`). Docker traduce automáticamente los nombres de los contenedores dentro de esa red.

---

## Paso 5: Crear el `docker-compose.yml` de PHP y levantar el contenedor

1. Crea el archivo de composición dentro de `/opt/php`:
   ```bash
   sudo nano /opt/php/docker-compose.yml
   ```
2. Pega esta configuración (fíjate en que ya dejamos conectada `mi_red` al final):
   ```yaml
   services:
     php:
       build:
         context: .
       container_name: php-fpm
       restart: always
       env_file:
         - .env
       volumes:
         - ./src:/var/www/backend
       networks:
         - mi_red

   networks:
     mi_red:
       external: true
   ```
3. Guarda y sal de `nano`.
4. Construye la imagen y arranca el contenedor en segundo plano:
   ```bash
   cd /opt/php
   sudo docker compose up -d --build
   ```

---

## Paso 6: Configurar Nginx para que entienda PHP

Ahora hay que indicarle a Nginx dónde están los archivos `.php` y cómo enviárselos al contenedor `php-fpm` para que los procese.

### 6.1. Editar el `docker-compose.yml` de Nginx

1. Entra en la carpeta de Nginx y abre su archivo de configuración:
   ```bash
   cd /opt/nginx-server
   sudo nano /opt/nginx-server/docker-compose.yml
   ```
2. Asegúrate de que tenga montados los tres volúmenes (`html`, `backend` y `default.conf`) y la red `mi_red`:
   ```yaml
   services:
     web:
       image: nginx:latest
       container_name: nginx-web
       ports:
         - "80:80"
         - "443:443"
       restart: always
       volumes:
         - ./html:/usr/share/nginx/html:ro
         - ../php/src:/var/www/backend:ro
         - ./default.conf:/etc/nginx/conf.d/default.conf:ro
       networks:
         - mi_red

   networks:
     mi_red:
       external: true
   ```
   *(El sufijo `:ro` significa **Read-Only** o solo lectura, por seguridad).*
3. Guarda y sal de `nano`.

### 6.2. Crear el archivo `default.conf` de Nginx

1. Crea o edita el archivo de rutas:
   ```bash
   sudo nano /opt/nginx-server/default.conf
   ```
2. Pega el siguiente bloque de configuración:
   ```nginx
   server {
       listen 80;
       root /usr/share/nginx/html;
       index index.html;

       # Ruta principal para el frontend (HTML, CSS, JS)
       location / {
           try_files $uri $uri/ =404;
       }

       # Ruta /api/ conectada al contenedor php-fpm
       location /api/ {
           alias /var/www/backend/;
           try_files $uri =404;

           location ~ \.php$ {
               fastcgi_pass php-fpm:9000;
               include fastcgi_params;
               fastcgi_param SCRIPT_FILENAME $request_filename;
           }
       }
   }
   ```
3. Guarda y sal de `nano`.

### 6.3. Reiniciar Nginx aplicando los cambios

Ejecuta este comando dentro de `/opt/nginx-server` para recrear el contenedor con la nueva configuración:

```bash
sudo docker compose up -d --force-recreate
```

---

## Paso 7: Comprobar que todo funciona y limpiar

1. Crea un archivo PHP de prueba dentro de `/opt/php/src`:
   ```bash
   echo "<?php phpinfo(); ?>" | sudo tee /opt/php/src/test.php
   ```
2. Averigua la IP de tu servidor Ubuntu si no la recuerdas:
   ```bash
   hostname -I
   ```
3. Abre tu navegador y entra en:
   ```text
   http://TU_IP_DEL_SERVIDOR/api/test.php
   ```
   *(Por ejemplo: `http://192.168.248.129/api/test.php`)*.

Si todo está bien, verás una página morada y gris con toda la información de **PHP 8.3**, donde aparecerán cargados los módulos **`mysqli`** y **`pdo_mysql`**.

4. **¡Muy importante!** Una vez comprobado que funciona, borra el archivo de prueba para no exponer información interna de tu servidor:
   ```bash
   sudo rm /opt/php/src/test.php
   ```

---

## Resumen de errores ocurridos y cómo se solucionaron

| Error | Causa | Solución |
| :--- | :--- | :--- |
| **`FROM: command not found`** | Se escribieron las líneas del `Dockerfile` directamente en la terminal de Linux. | Abrir el archivo con `sudo nano Dockerfile`, pegar las líneas dentro y guardar antes de ejecutar `docker compose`. |
| **`permission denied while trying to connect to the docker API`** | El usuario actual no tiene permisos directos para ejecutar Docker sin ser administrador. | Añadir siempre `sudo` delante de los comandos `docker` y `docker compose`. |
| **`ERR_CONNECTION_REFUSED`** en el navegador al entrar a `/api/test.php` | El contenedor `nginx-web` estaba reiniciándose en bucle (`Restarting`) debido a un fallo interno. | Revisar el estado con `sudo docker ps -a` y leer el motivo exacto del fallo con `sudo docker logs nginx-web`. |
| **`host not found in upstream "php-fpm"`** en los logs de Nginx | Al recrear Nginx con `--force-recreate`, volvió a su red por defecto y perdió la conexión con `mi_red`, por lo que no encontraba el contenedor `php-fpm`. | Añadir el bloque `networks: - mi_red` (`external: true`) de forma permanente dentro de `/opt/nginx-server/docker-compose.yml` y recrear el contenedor. |