# Solución Proyecto Final: Globex Enterprise Pipeline

Esta arquitectura demuestra el uso avanzado de matrices y workflows reutilizables.

## 1. El Workflow Reutilizable (`.github/workflows/reusable-deploy.yml`)
Este archivo actúa como una "función" que puede ser llamada por otros workflows.

```yaml
name: Reusable Deploy Ticket
on:
  workflow_call:
    inputs:
      environment_name:
        required: true
        type: string
      port:
        required: true
        type: string
    secrets:
      API_KEY:
        required: true

jobs:
  deploy-job:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment_name }} # Usa el input para definir el entorno
    steps:
      - name: Desplegando
        run: |
          echo "Conectando a entorno: ${{ inputs.environment_name }}"
          echo "Puerto servicio: ${{ inputs.port }}"
          echo "Usando API KEY Secreta: ${API_KEY:0:3}***"
        env:
          API_KEY: ${{ secrets.API_KEY }}
```

## 2. El Orquestador Maestro (`.github/workflows/main-orchestrator.yml`)
Este workflow combina la matriz de pruebas con la llamada al despliegue.

```yaml
name: Capstone-Master-Orchestrator

on:
  push:
    branches: [ "main" ]

jobs:
  # PARTE 1: La Matriz de Pruebas
  test-matrix:
    runs-on: ${{ matrix.os }} # Dinámico!
    strategy:
      fail-fast: false # Si falla Node 20, sigue probando Node 14
      matrix:
        os: [ubuntu-latest, windows-latest]
        node-version: [14.x, 18.x, 20.x]

    steps:
      - uses: actions/checkout@v4
      - name: Use Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      
      - run: npm ci
      - run: npm test

  # PARTE 2: Llamada al Reusable Workflow
  deploy-production:
    needs: test-matrix # Espera a que termine la matriz completa
    uses: ./.github/workflows/reusable-deploy.yml # Llama al archivo local
    with:
      environment_name: production
      port: "8080"
    secrets:
      API_KEY: ${{ secrets.PROD_API_KEY }} # Pasa el secreto real
```
