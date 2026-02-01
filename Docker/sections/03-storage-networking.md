# Módulo 3: Persistencia y Redes

La API de ShopStream necesita guardar usuarios. Pero los contenedores son efímeros (amnésicos).

## 3.1 Conceptos (Concepts)

### Volúmenes (Volumes)
Son carpetas gestionadas por Docker que sobreviven a la muerte del contenedor.
*   **Bind Mount:** Enlazas una carpeta de tu PC (`./src`) al contenedor. Ideal para desarrollo (Hot Reload).
*   **Named Volume:** Docker gestiona la carpeta en un lugar oculto. Ideal para Bases de Datos (`postgres-data`).

### Redes (Networks)
Por defecto, los contenedores no se ven por nombre DNS.
Si creas una **User-Defined Network**, Docker les da un DNS mágico.
Si el contenedor se llama `api` y el otro `db`, la API puede conectar a `postgres://db:5432`.

> **Analogía: El Disco Duro Externo y el WiFi**
> *   **Volumen:** Es tu disco USB. Si tu portátil explota, tus fotos siguen en el USB. Te compras otro portátil, enchufas el USB y listo.
> *   **Red:** Es el WiFi de la oficina. Todos los empleados (contenedores) conectados pueden chatear entre ellos por su nombre ("Juan", "Maria") sin saber su IP exacta.

## 3.2 Laboratorio: Conectando la Base de Datos

Vamos a levantar Postgres y conectar nuestra API manualmente (para entender el dolor antes de usar Compose).

### Paso 1: Crear Red y Volumen
```bash
docker network create shop-net
docker volume create pg-data
```

### Paso 2: Levantar Postgres
```bash
docker run -d \
  --name shop-db \
  --network shop-net \
  -v pg-data:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=secret \
  postgres:15-alpine
```

### Paso 3: Lanzar API conectada
(Asumiendo que modificaste `app.py` para hablar SQL, o simplemente para probar red con `ping`).
```bash
# Lanzamos un contenedor temporal para probar conexión
docker run --rm -it --network shop-net alpine ping shop-db
```
¡Funciona! El DNS `shop-db` resuelve a la IP interna del contenedor.

## 🏗️ Gestión en Producción (Production Management)

1.  **Backups:**
    *   Tener un volumen no es tener un backup.
    *   Automatiza un contenedor `cron` que monte el volumen, haga `pg_dump` y lo suba a S3 cada noche. "Un volumen RAID no te salva de un `DROP TABLE` accidental".
2.  **Drivers de Red:**
    *   En un solo host, usamos `bridge`. En múltiples hosts (Swarm/K8s), usamos `overlay`. Entiende la diferencia para no perder conectividad al escalar.

## 🚫 Errores Comunes (Common Errors)

1.  **"Role root does not exist"**
    *   Arrancas Postgres sin configurar usuario/pass en variables.
    *   **Solución:** Lee la documentación de la imagen (`hub.docker.com`). Siempre requieren `-e POSTGRES_PASSWORD=...`.

2.  **Datos desaparecidos en Windows**
    *   Si usas Bind Mounts (`-v C:/data:/data`) en Docker Desktop con WSL2, a veces hay problemas de permisos o lentitud extrema.
    *   **Solución:** Usa Named Volumes (`-v midata:/data`) para BDs siempre. Es 100x más rápido.
