# Soluciones de Laboratorios: Docker

Aquí tienes el código de referencia para los ejercicios de cada módulo.

---

## Módulo 2: Dockerfile API (`backend/Dockerfile`)

```dockerfile
FROM python:3.9-slim

WORKDIR /app

# Optimización de caché: Primero deps, luego código
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Buena práctica: Usuario no root
RUN useradd -m appuser && chown -R appuser /app
USER appuser

EXPOSE 5000
CMD ["python", "app.py"]
```

---

## Módulo 4: Docker Compose Dev (`docker-compose.yml`)

```yaml
version: '3.8'

services:
  api:
    build: ./backend
    ports:
      - "5000:5000"
    environment:
      - DB_HOST=db
      - DB_PASS=example
    depends_on:
      - db
    networks:
      - shop-net

  db:
    image: postgres:15-alpine
    restart: always
    environment:
      POSTGRES_PASSWORD: example
    volumes:
      - pg-data:/var/lib/postgresql/data
    networks:
      - shop-net

volumes:
  pg-data:

networks:
  shop-net:
```
