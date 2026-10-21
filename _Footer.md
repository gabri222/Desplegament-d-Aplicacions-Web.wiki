## Passos a seguir

### 1. Generar el directori de treball
Primer de tot, crearem la ruta on s'emmagatzemaran els arxius de configuració del servei:
```bash
sudo mkdir -p /opt/portainer
```

### 2. Navegar a l'interior de la carpeta
Accedeix al directori creat recentment:
```bash
cd /opt/portainer
```

### 3. Crear i configurar el document de definició
Obre l'editor de text per crear l'arxiu de configuració de Docker Compose:
```bash
sudo nano docker-compose.yml
```

Enganxa la següent estructura dins del fitxer (pots utilitzar `Ctrl + C` i clic dret per copiar i enganxar):

```yaml
services:
  portainer:
    image: portainer/portainer-ce:latest
    container_name: portainer
    restart: always
    ports:
      - "8000:8000"
      - "9000:9000"
      - "9443:9443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data

volumes:
  portainer_data:
```

> **Consell de l'editor:** Desa els canvis prement **Ctrl + O**, confirma amb **Enter** i surt del editor amb **Ctrl + X**.

### 4. Engegar el contenidor
Executa el següent comandament per aixecar el servei en segon pla:
```bash
sudo docker compose up -d
```

### 5. Comprovar l'estat d'execució
Verifica que el contenidor s'està executant correctament:
```bash
sudo docker ps
```

### 6. Accés a la interfície web
Un cop iniciat, pots accedir a Portainer a través dels següents protocols:
* **HTTPS:** `https://localhost:9443`
* **HTTP:** `http://localhost:9000`
