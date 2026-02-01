# 🏆 Proyecto Final (Capstone): "Production-Ready Stack"

ShopStream va a salir a producción. El cliente VIP exige alta disponibilidad, seguridad y monitoreo.
No podemos usar el `docker-compose.yml` de desarrollo.

## El Escenario
Necesitamos un stack que incluya:
1.  **Reverse Proxy (Traefik):** Para gestionar dominios y SSL automáticamente.
2.  **API Réplicas:** Queremos 3 instancias de la API para soportar carga.
3.  **Healthchecks:** Si una API se cuelga, debe reiniciarse sola.
4.  **Redes Aisladas:** El Proxy habla con internet y con la API. La API habla con la DB. Pero el Proxy **NO** debe poder hablar con la DB directamente.

## Requisitos del Desafío

### 1. Traefik como Edge Router
Configura Traefik para exponer el dashboard en `traefik.localhost` y la API en `api.localhost`.

### 2. Segmentación de Red
Crea dos redes:
*   `frontend-net`: Traefik <-> API
*   `backend-net`: API <-> DB

### 3. Healthchecks
Añade un `healthcheck` al servicio de API (curl a `/health`) y configura Traefik para no enviarle tráfico si está "unhealthy".

### 4. Escalado
Usa `deploy: replicas: 3` (compatible con Swarm o con Compose V2 `--scale`).

## Entregables
1.  Archivo `docker-compose.prod.yml` completo.

---
¿Atascado? Las soluciones están en `../solutions/capstone-solution.md`. ¡Inténtalo tú primero!
