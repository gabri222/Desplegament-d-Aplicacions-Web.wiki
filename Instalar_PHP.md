# Instalación de PHP-FPM

Al acabar la instalación del servidor PHP, deberíamos tener una estructura de carpetas y archivos como la siguiente[cite: 3]:

```text
/opt
├── nginx-server/
│   ├── docker-compose.yml
│   ├── default.conf
│   └── html/                 ← frontend (html, css, js)
├── mysql/
│   └── docker-compose.yml
└── php/
    ├── docker-compose.yml
    ├── Dockerfile
    ├── .env                  ← credenciales de la BD (chmod 600, no subir a Git)
    └── src/                  ← backend (código PHP)
        └── includes/
            └── bootstrap.php
```

## 1. Configuración del contenedor PHP

El archivo `/opt/php/Dockerfile` nos sirve para instalar las dependencias que nos hagan falta para nuestro contenedor[cite: 4]. En este caso **PDO** y **mysqli**[cite: 4].

```dockerfile
FROM php:8.3-fpm
RUN docker-php-ext-install pdo pdo_mysql mysqli
```

Cread también las carpetas `/php` y `/php/src`, y dentro de la carpeta `/php` cread el siguiente archivo **docker-compose.yml**[cite: 4]:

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
```

Para el archivo **.env**, es necesario adaptar los nombres a los vuestros[cite: 4]:

```env
DB_HOST=mysql-container
DB_NAME=my_database
DB_USER=usuario_app
DB_PASS=cambia_esta_contraseña
```

## 2. Configuración de NGINX

**Recordad:** Una vez creado el contenedor lo debéis añadir a la misma red que el resto de contenedores (nginx, mysql, phpmyadmin)[cite: 5].

Seguidamente, es necesario que modifiquéis el docker-compose de nginx, para que pueda acceder a los archivos php y llamar a las funciones[cite: 5].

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
```

## 3. Configuración del archivo `default.conf`

Cread el archivo de configuración **default.conf** con el siguiente código que le dirá a nginx hacia dónde lanzar las llamadas del servidor[cite: 6]:

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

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

Finalmente, volved a levantar el contenedor de nginx con los nuevos cambios ejecutando `docker compose up -d`[cite: 6]. Si hace falta, utilizad el flag `--force-recreate`[cite: 6].