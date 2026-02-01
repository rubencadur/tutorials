# Módulo 2: Imágenes y Dockerfiles

ShopStream no es solo Nginx. Tenemos una API Python personalizada. Necesitamos empaquetar NUESTRO código.

## 2.1 Conceptos (Concepts)

### Dockerfile
Es la receta de cocina para crear una imagen.
*   `FROM`: Ingrediente base (Python, Node).
*   `COPY`: Añadir tus archivos.
*   `RUN`: Procesar (Instalar dependencias).
*   `CMD`: Servir el plato (Comando de inicio).

### Capas (Layers)
Una imagen es como una cebolla. Cada instrucción crea una capa. Las capas se **cachean**.
Si cambias tu código pero no tus dependencias, Docker reutiliza la capa de dependencias (Rápido).

> **Analogía: El Sandwich Multicapa**
> *   Base: Pan (Sistema Operativo).
> *   Capa 1: Queso (Python instalado).
> *   Capa 2: Jamón (Librerías pip).
> *   Capa 3: Lechuga (Tu código fuente).
> *   Si quieres cambiar la lechuga, no necesitas hornear el pan ni comprar jamón de nuevo. Solo cambias la capa superior.

## 2.2 Laboratorio: Empaquetando la API

Vamos a crear una mini API de Python (Flask).

### Paso 1: Archivos de la App
Crea una carpeta `backend` y dentro:

**app.py**
```python
from flask import Flask
import os

app = Flask(__name__)

@app.route('/')
def hello():
    return f"Hola ShopStream! Host: {os.environ.get('HOSTNAME')}"

if __name__ == "__main__":
    app.run(host='0.0.0.0', port=5000)
```

**requirements.txt**
```text
flask==3.0.0
```

### Paso 2: El Dockerfile
En la misma carpeta `backend`:

```dockerfile
# 1. Base Ligera
FROM python:3.9-slim

# 2. Directorio de trabajo
WORKDIR /app

# 3. Copiar dependencias (Capa separada para caché)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 4. Copiar código fuente
COPY . .

# 5. Exponer puerto y comando
EXPOSE 5000
CMD ["python", "app.py"]
```

### Paso 3: Build & Run
```bash
# Construir (Build)
docker build -t shopstream-api:v1 .

# Ejecutar
docker run -d -p 5000:5000 shopstream-api:v1
```
Verifica en `http://localhost:5000`.

## 🏗️ Gestión en Producción (Production Management)

1.  **Imágenes Multi-Stage:**
    *   Para lenguajes compilados (Go, Java), no lleves el compilador a producción. Usa una etapa `BUILD` para compilar y copia solo el binario a una etapa `FINAL` (scratch o alpine). Reduce el tamaño de 1GB a 20MB.
2.  **.dockerignore:**
    *   ¡CRÍTICO! Crea siempre un `.dockerignore`. Excluye `.git`, `node_modules`, `venv`, claves secretas. Si no, `COPY . .` meterá basura y secretos en tu imagen.

## 🚫 Errores Comunes (Common Errors)

1.  **"Connection Refused" (Localhost)**
    *   **Causa:** Tu app escucha en `127.0.0.1` dentro del contenedor. Eso es "localhost del contenedor", no accesible desde fuera.
    *   **Solución:** Configura tu app para escuchar en `0.0.0.0` (Todas las interfaces).
    
2.  **Reconstrucción lenta**
    *   Si pones `COPY . .` antes del `RUN pip install`, cada vez que cambias una línea de código, Docker invalida la caché e instala todo de nuevo.
    *   **Solución:** Orden correcto: COPY requirements -> RUN install -> COPY code.
