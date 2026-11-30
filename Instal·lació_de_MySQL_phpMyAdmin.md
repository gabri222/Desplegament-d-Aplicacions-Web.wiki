[Skip to content](https://github.com/gabri222/Desplegament-d-Aplicacions-Web/wiki/Instal%C2%B7laci%C3%B3_de_MySQL_phpMyAdmin/_edit#start-of-content)
[gabri222](https://github.com/gabri222)
[Desplegament-d-Aplicacions-Web](https://github.com/gabri222/Desplegament-d-Aplicacions-Web)
Repository navigation
[Code](https://github.com/gabri222/Desplegament-d-Aplicacions-Web)
[Issues](https://github.com/gabri222/Desplegament-d-Aplicacions-Web/issues)
[Pull requests](https://github.com/gabri222/Desplegament-d-Aplicacions-Web/pulls)
[Actions](https://github.com/gabri222/Desplegament-d-Aplicacions-Web/actions)
[Projects](https://github.com/gabri222/Desplegament-d-Aplicacions-Web/projects)
[Wiki](https://github.com/gabri222/Desplegament-d-Aplicacions-Web/wiki)
[Security and quality](https://github.com/gabri222/Desplegament-d-Aplicacions-Web/security)
[Insights](https://github.com/gabri222/Desplegament-d-Aplicacions-Web/pulse)
[Settings](https://github.com/gabri222/Desplegament-d-Aplicacions-Web/settings)
Editing Instal·lació_de_MySQL_phpMyAdmin
 
 
Title *
Instal·lació_de_MySQL_phpMyAdmin
Write
Preview
Edit mode: 
Markdown
Page content *
# Práctica: Configuración de MySQL y phpMyAdmin con Docker Compose

En esta práctica solo se proporcionará el archivo **docker-compose.yml** y unas pocas indicaciones:

## Indicaciones iniciales

* Una vez que hayáis creado el contenedor de MySQL, tendréis que crear desde Portainer una red donde ubicar NGINX y MySQL.
* Una vez que hayáis instalado MySQL, os tocará instalar phpMyAdmin.
* Para poder añadir un contenedor a la red, tendréis que hacer servir el comando `docker network...`

## Archivo `docker-compose.yml`

Puedes combinar los bloques de código proporcionados en un único archivo. A continuación se detallan los servicios:

### 1. Servicio MySQL
Esta es la definición para levantar el contenedor de la base de datos y sus volúmenes:

```yaml
services:
  mysql:
    image: mysql:latest
    container_name: mysql-container
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: la_teva_contrasenya_root_molt_segura
      MYSQL_DATABASE: my_database
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

volumes:
  mysql_data:
```

### 2. Servicio phpMyAdmin
Añade este bloque bajo la sección `services` para enlazar la interfaz web con la base de datos:

```yaml
  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    container_name: phpmyadmin
    restart: always
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
    ports:
      - "8080:80"
```

## Anotaciones y configuración

* **`mysql_data`**: Si se deja en blanco, el volumen se crea automáticamente.
Ningún archivo seleccionado
Attach files by dragging & dropping, selecting or pasting them.
Edit message
Write a small message here explaining this change. (Optional)
Footer
© 2026 GitHub, Inc.
Footer navigation
[Terms](https://docs.github.com/site-policy/github-terms/github-terms-of-service)
[Privacy](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
[Security](https://github.com/security)
[Status](https://www.githubstatus.com/)
[Community](https://github.community/)
[Docs](https://docs.github.com/)
[Contact](https://support.github.com/?tags=dotcom-footer)
Manage cookies
Do not share my personal information