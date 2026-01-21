# LibreTime Server (Docker)

Este repositorio contiene la base para levantar LibreTime usando Docker
en un servidor Linux (Ubuntu 20.04 / 22.04).

## Requisitos
- VPS / servidor Linux
- Puertos abiertos:
  - 80 (HTTP)
  - 443 (HTTPS)
  - 8000, 8001 (Icecast)
- Acceso SSH
- Docker + Docker Compose

## Instalación rápida

```bash
# 1. Instalar Docker
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
newgrp docker

# 2. Clonar repo
git clone https://github.com/USUARIO/libretime-server.git
cd libretime-server/docker/libretime

# 3. Configurar variables
cp .env.example .env
nano .env

# 4. Levantar LibreTime
docker compose up -d
