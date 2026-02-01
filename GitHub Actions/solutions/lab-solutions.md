# Soluciones de Laboratorios: GitHub Actions

Aquí tienes el código de referencia para los ejercicios de cada módulo.

---

## Módulo 1: Hello Globex (`.github/workflows/hello.yml`)

```yaml
name: 01-Hello-Globex
on: [push]
jobs:
  saludo-inicial:
    runs-on: ubuntu-latest
    steps:
      - name: Paso 1 - Saludar
        run: echo "¡Hola Globex Games! El sistema está arrancando..."
      - name: Paso 2 - Info
        run: uname -a
```

---

## Módulo 2: CI Pipeline (`.github/workflows/ci-backend.yml`)
*Nota: Asegúrate de tener el `package.json` creado como se indica en el módulo.*

```yaml
name: 02-Globex-CI
on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  validate-code:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-node@v4
      with:
        node-version: 18
        cache: 'npm'
    # npm ci es mejor que npm install para CI (Clean Install)
    - run: npm ci 
    - run: npm run lint
    - run: npm test
```

---

## Módulo 3: Docker Build (`.github/workflows/docker-publish.yml`)

Este workflow asume que el `Dockerfile` existe en la raíz.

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
      packages: write

    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}

      - uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

---

## Módulo 4: Deploy Staging (`.github/workflows/deploy-staging.yml`)

```yaml
name: 04-Deploy-Staging
on:
  workflow_run:
    workflows: ["03-Docker-Build"]
    types:
      - completed

jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    environment: staging
    steps:
      - run: echo "Desplegando versión ${{ github.sha }} a Staging..."
```
