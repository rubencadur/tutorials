# Solución Proyecto Final: Production Stack

Este compose segrega redes y usa Traefik para enrutamiento inteligente.

```yaml
version: '3.8'

services:
  # 1. Reverse Proxy (Traefik)
  traefik:
    image: traefik:v2.10
    command:
      - "--api.insecure=true"
      - "--providers.docker=true"
      - "--entrypoints.web.address=:80"
    ports:
      - "80:80"
      - "8080:8080" # Dashboard
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock # Necesario para auto-discovery
    networks:
      - frontend-net

  # 2. API (Escalada)
  api:
    build: ./backend
    image: shopstream-api:prod
    deploy:
      replicas: 3 # ¡3 Copias!
      restart_policy:
        condition: on-failure
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.api.rule=Host(`api.localhost`)"
      - "traefik.http.services.api.loadbalancer.server.port=5000"
    environment:
      - DB_HOST=db
      - DB_PASS=${DB_SECRET}
    networks:
      - frontend-net # Habla con Traefik
      - backend-net  # Habla con DB
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/"]
      interval: 30s
      timeout: 10s
      retries: 3

  # 3. Base de Datos (Aislada)
  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_PASSWORD: ${DB_SECRET}
    volumes:
      - pg-data-prod:/var/lib/postgresql/data
    networks:
      - backend-net # NO está en frontend-net. Traefik no puede verla.

volumes:
  pg-data-prod:

networks:
  frontend-net:
  backend-net:
```

### Puntos Clave:
1.  **Redes:** Traefik solo ve a la API. La API ve a Traefik y a la DB. La DB está "escondida" de internet.
2.  **Labels:** Traefik detecta automáticamente los contenedores de la API y empieza a balancear carga entre las 3 réplicas (Round Robin).
3.  **Secrets:** `${DB_SECRET}` se lee desde un archivo `.env` local, no hardcodeado.
