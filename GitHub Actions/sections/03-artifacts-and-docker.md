# Módulo 3: Artefactos y Docker

En Globex Games, el código compilado debe empaquetarse para distribuirse.

## 3.1 Conceptos (Concepts)

### Artefactos (Artifacts)
Los Jobs corren en máquinas limpias que se destruyen al terminar. Si el "Job A" compila un binario `.exe` y termina, ese archivo se borra.
Para pasar archivos del Job A al Job B (o para descargarlos tú), usamos **Artefactos**.

> **Analogía: La Cinta Transportadora**
> *   Un job es una estación de trabajo. Si terminas una pieza y la dejas en la mesa, al apagar la luz (fin del job), la limpieza la tira.
> *   Subir un **Artefacto** es poner la pieza en la **Cinta Transportadora** central para que la siguiente estación (o el cliente) la recoja.

### GitHub Container Registry (GHCR)
GitHub te regala un registro de Docker (como Docker Hub) integrado. Es ideal para guardar tus imágenes privadas.

## 3.2 Laboratorio: Build & Push Docker

Vamos a construir la imagen Docker de Globex y subirla a GHCR.

### Paso 1: Crear Dockerfile (Dummy)
Crea un `Dockerfile` en la raíz:
```dockerfile
FROM alpine:latest
RUN echo "Construyendo Globex Game Server..." > /app_info.txt
CMD ["cat", "/app_info.txt"]
```

### Paso 2: Workflow de Build
Crea `.github/workflows/docker-publish.yml`:

```yaml
name: 03-Docker-Build

on:
  push:
    branches: [ "main" ]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write  # ¡Necesario para subir a GHCR!

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      # 1. Login contra el registro de Docker de GitHub
      - name: Log in to the Container registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }} # Token automático de GitHub

      # 2. Extraer metadatos (tags, labels)
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}

      # 3. Construir y Subir (Build & Push)
      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

### Paso 3: Verificar
1.  Haz push.
2.  Cuando termine el workflow, ve a la página principal de tu repositorio en GitHub.
3.  En la barra lateral derecha, verás una sección **Packages**. ¡Ahí está tu imagen Docker lista para usarse!

## 🏗️ Gestión en Producción (Production Management)

1.  **Secretos (Secrets):**
    *   Nunca pongas contraseñas en el YAML. Aquí usamos `GITHUB_TOKEN`, que es un "secreto mágico" y temporal que GitHub genera para cada ejecución. Es seguro.
    *   Si usas Docker Hub, deberías añadir `DOCKER_USERNAME` y `DOCKER_PASSWORD` en *Settings -> Secrets and variables -> Actions*.
2.  **Mult-Architecture Builds:**
    *   En producción, usa `docker/setup-qemu-action` para construir imágenes que funcionen tanto en Intel (amd64) como en Apple Silicon/Raspberry (arm64).

## 🚫 Errores Comunes (Common Errors)

1.  **"denied: installation not allowed to Create Package"**
    *   **Causa:** El token no tiene permisos de escritura en paquetes.
    *   **Solución:** Asegúrate de poner el bloque `permissions: packages: write` en el job, o revisa la configuración del repositorio en *Settings -> Actions -> General -> Workflow permissions*.

2.  **Tag 'latest' sobrescrito**
    *   Si no gestionas bien los tags, cada push sobrescribe el anterior. La acción `docker/metadata-action` ayuda a generar tags como `:sha-a1b2c3` o `:v1.0.0` automáticamente.
