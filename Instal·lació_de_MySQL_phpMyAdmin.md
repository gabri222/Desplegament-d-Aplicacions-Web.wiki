# 🐳 Instalación y configuración de MySQL + phpMyAdmin en Docker

Guía paso a paso para desplegar **MySQL** y **phpMyAdmin** usando **Docker Compose**, conectarlos junto a **NGINX** mediante una red virtual creada en **Portainer**, y resolver los errores más comunes durante el proceso.

---

## 📋 Requisitos previos

- Tener instalado **Docker** y **Docker Compose**.
- Tener **Portainer** y un contenedor de **NGINX** (`nginx-web`) ya desplegados.
- Acceso a la terminal del servidor con permisos de administrador (`sudo`).

---

## 🚀 1. Instalar y arrancar MySQL

1. Crea una carpeta para el servicio de MySQL dentro de `/opt` y accede a ella:
   ```bash
   sudo mkdir -p /opt/mysql
   cd /opt/mysql
   ```

2. Crea y abre el archivo `docker-compose.yml`:
   ```bash
   sudo nano docker-compose.yml
   ```

3. Copia y pega la siguiente configuración (puedes cambiar `1234` por la contraseña que prefieras):
   ```yaml
   services:
     mysql:
       image: mysql:latest
       container_name: mysql-container
       restart: always
       environment:
         MYSQL_ROOT_PASSWORD: 1234
         MYSQL_DATABASE: my_database
       ports:
         - "3306:3306"
       volumes:
         - mysql_data:/var/lib/mysql

   volumes:
     mysql_data:
   ```
   > **Nota:** Dejar `mysql_data:` vacío hace que Docker cree y gestione el volumen persistente de forma automática.

4. Guarda los cambios y sal de `nano` pulsando **`Ctrl + O`**, **`Enter`** y **`Ctrl + X`**.

5. Levanta el contenedor en segundo plano:
   ```bash
   sudo docker compose up -d
   ```

---

## 🌐 2. Crear la red virtual desde Portainer

Una red virtual (*bridge*) permite que los contenedores se comuniquen entre sí de forma interna usando sus nombres o alias.

1. Abre tu navegador y accede a Portainer usando la IP de tu servidor (por ejemplo: `https://192.168.248.129:9443`).
2. En la pantalla principal (**Home**), haz clic en tu entorno **`local`** (o en **Live connect**) para abrir el menú de Docker.
3. En el menú lateral izquierdo, entra en **Networks** y pulsa **+ Add network**.
4. En el campo **Name**, escribe `mi_red`.
5. Deja el **Driver** en `bridge` y el resto de campos con sus valores por defecto.
6. Baja hasta el final y haz clic en **Create the network**.
   ```bash
   sudo docker logs portainer
   ```
###si no te deja entras usa 
   ```bash
   cd /opt/portainer   
   sudo docker compose down -v
   sudo docker compose up -d
   ```
---

## 🛠️ 3. Instalar y arrancar phpMyAdmin

1. Crea una carpeta independiente para phpMyAdmin y entra en ella:
   ```bash
   sudo mkdir -p /opt/phpmyadmin
   cd /opt/phpmyadmin
   ```

2. Crea su archivo `docker-compose.yml`:
   ```bash
   sudo nano docker-compose.yml
   ```

3. Pega el siguiente contenido:
   ```yaml
   services:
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

4. Guarda el archivo, sal del editor y arranca el contenedor:
   ```bash
   sudo docker compose up -d
   ```

---

## 🔗 4. Conectar los contenedores a la red

Para que MySQL, NGINX y phpMyAdmin puedan comunicarse entre sí, conéctalos a `mi_red` desde la terminal:

1. **Conectar MySQL** añadiendo `--alias mysql` (esto permite que phpMyAdmin encuentre el servidor cuando busque `PMA_HOST: mysql`):
   ```bash
   sudo docker network connect --alias mysql mi_red mysql-container
   ```

2. **Conectar NGINX** (puedes verificar el nombre exacto de tu contenedor con `sudo docker ps`):
   ```bash
   sudo docker network connect mi_red nginx-web
   ```

3. **Conectar phpMyAdmin**:
   ```bash
   sudo docker network connect mi_red phpmyadmin
   ```

---

## ✅ 5. Comprobar que todo funciona

### Desde Portainer
Ve a **Networks > `mi_red`** y baja hasta la sección **Containers in network**. Deberían aparecer listados los tres contenedores (`mysql-container`, `nginx-web` y `phpmyadmin`) con sus respectivas direcciones IP internas.

También puedes comprobarlo desde la terminal con:
```bash
sudo docker network inspect mi_red
```

### Desde phpMyAdmin
1. Abre el navegador y entra en `http://<IP_DEL_SERVIDOR>:8080` (por ejemplo: `http://192.168.248.129:8080`).
2. Inicia sesión con las credenciales configuradas:
   - **Usuario:** `root` *(en minúsculas)*
   - **Contraseña:** `1234` *(el valor de `MYSQL_ROOT_PASSWORD`)*
3. Si accedes al panel principal y ves la base de datos **`my_database`** en el menú lateral izquierdo, la instalación se ha completado con éxito.

---

## ⚠️ 6. Errores comunes y cómo solucionarlos

| Error / Problema | Causa | Solución |
| :--- | :--- | :--- |
| **`Your Portainer instance timed out for security purposes`** | Portainer se bloquea por seguridad si pasan unos minutos desde su instalación sin crear el usuario administrador. | Reinicia el contenedor con `sudo docker restart portainer` y recarga la página en el navegador (`F5`). |
| **Solicita un `Setup token` al crear el usuario en Portainer** | Medida de seguridad de Portainer para verificar acceso al servidor. | Ejecuta `sudo docker logs portainer`, busca la línea `Setup token:`, copia el código y pégalo en el navegador. |
| **No aparece `Networks` en el menú lateral de Portainer** | Estás en la vista general (como *GitOps Workflows*) en lugar de dentro del entorno Docker. | Haz clic en el icono de la casa (**Home**) arriba y entra en **`local`**. |
| **`Access denied for user 'root'@'172.21.0.4'`** | Contraseña incorrecta, o bien se modificó `MYSQL_ROOT_PASSWORD` tras el primer arranque (el volumen persistente conserva la contraseña inicial). | Revisa la contraseña con `sudo docker inspect mysql-container \| grep MYSQL_ROOT_PASSWORD`. Si sigue fallando, borra el contenedor y el volumen desde `/opt/mysql` con `sudo docker compose down -v`, vuelve a arrancarlo con `sudo docker compose up -d` y reconéctalo a `mi_red`. |
| **`Access denied for user 'Root'@'172.21.0.4'`** | MySQL distingue entre mayúsculas y minúsculas; el usuario `Root` no existe. *(La IP `172.21.x.x` es normal, corresponde a la IP interna de phpMyAdmin).* | Escribe el usuario **`root`** completamente en minúsculas. |
| **`network 192.168.248.129 not found`** | Se introdujo la IP del servidor en lugar del nombre de la red de Docker. | Usa el nombre de la red (`mi_red`). Puedes listar tus redes con `sudo docker network ls`. |
| **`endpoint with name ... already exists in network mi_red`** | No es un error crítico: indica que el contenedor ya estaba conectado a esa red previamente. | No requiere ninguna acción adicional. |