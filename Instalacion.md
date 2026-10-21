## Instalacion de Docker "En Ubuntu Server"
### Primero 
Vemos si tenemos actualizado ubuntu 
```bash
sudo apt update
```
Una vez actualizado instalamos los siguiente
```
sudo apt install ca-certificates curl
```
```
sudo install -m 0755 -d /etc/apt/keyrings
```
```
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
```
```
sudo chmod a+r /etc/apt/keyrings/docker.asc
```
Luego nos dirigimos a crear un repositorio 
```
sudo tee /etc/apt/sources.list.d/docker.sources <<EOFT
ypes: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```
Comprova la instal·lació:
```bash
docker --version
docker compose version
```

Activar Docker:
```bash
sudo systemctl enable --now docker
```







