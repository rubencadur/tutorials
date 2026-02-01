# Módulo 4: Orquestación con Docker Compose

Escribir 5 comandos `docker run` con parámetros larguísimos es insostenible. ShopStream necesita una partitura.

## 4.1 Conceptos (Concepts)

### Docker Compose
Es una herramienta para definir y ejecutar aplicaciones multi-contenedor.
Usas un archivo YAML para declarar servicios, redes y volúmenes. Con un solo comando `docker-compose up`, todo cobra vida.

> **Analogía: El Director de Orquesta**
> *   En el módulo anterior, tú eras el músico corriendo de un lado a otro tocando todos los instrumentos.
> *   **Compose** es la partitura maestra. Tú (el director) levantas la batuta, y toda la orquesta empieza a tocar en sincronía.

## 4.2 Laboratorio: El Stack Completo

Vamos a definir API, DB y un Admin de BD (PgAdmin).

### Paso 1: `docker-compose.yml`
En la raíz del proyecto:

```yaml
version: '3.8'

services:
  # 1. Nuestra API (Backend)
  api:
    build: ./backend # Construye la imagen al vuelo
    ports:
      - "5000:5000"
    environment:
      - DB_HOST=db
      - DB_PASS=secret
    depends_on:
      - db # Espera a que db arranque (pero no a que esté lista, ojo)
    networks:
      - shop-net

  # 2. Base de Datos
  db:
    image: postgres:15-alpine
    restart: always # Si falla, reinicia
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      - pg-data:/var/lib/postgresql/data
    networks:
      - shop-net

  # 3. Interfaz Visual para BD
  pgadmin:
    image: dpage/pgadmin4
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@shopstream.com
      PGADMIN_DEFAULT_PASSWORD: admin
    ports:
      - "8081:80"
    networks:
      - shop-net

volumes:
  pg-data: # Declaración del volumen nombrado

networks:
  shop-net: # Declaración de la red
```

### Paso 2: Ejecutar
```bash
docker-compose up -d --build
```
*   `-d`: Detached mode.
*   `--build`: Fuerza a reconstruir la imagen de la API si cambiaste código.

### Paso 3: Verificar
1.  API: `localhost:5000`
2.  PgAdmin: `localhost:8081` (Login admin/admin).
    *   Conéctalo al server: Hostname `db` (¡No localhost!), User `postgres`, Pass `secret`.

## 🏗️ Gestión en Producción (Production Management)

1.  **Profiles:**
    *   No quieres levantar `pgadmin` en producción. Usa perfiles.
    *   Añade `profiles: ["tools"]` al servicio pgadmin.
    *   Arranca con `docker-compose --profile tools up` solo cuando necesites debuggear.
2.  **Secretos (Docker Swarm/Compose):**
    *   No pongas `secret` en texto plano en el YAML (comiteado a Git).
    *   Usa archivos `.env` (no comiteados) para variables: `POSTGRES_PASSWORD=${DB_PASS}`.

## 🚫 Errores Comunes (Common Errors)

1.  **"db host not found"**
    *   A veces la API intenta conectar antes de que Postgres haya creado el socket.
    *   **Solución:** Implementar un script `wait-for-it.sh` en la API o código de reintento ("Exponential Backoff").

2.  **YAML Hell**
    *   Tabuladores en vez de espacios.
    *   **Solución:** Usa un buen editor y linter.
