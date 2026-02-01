# Módulo 2: Integración Continua (CI Pipeline)

Ahora que sabemos saludar, vamos a hacer trabajo real para "Globex Games". Vamos a proteger el código.

## 2.1 Conceptos (Concepts)

La **Integración Continua (CI)** consiste en validar automáticamente cada cambio de código. Si un desarrollador sube código que no compila o rompe tests, el CI debe fallar y avisar.

### Actions del Marketplace
No tienes que escribir scripts para todo. GitHub tiene un **Marketplace** con acciones pre-construidas por la comunidad (ej: `actions/checkout` para descargar código, `actions/setup-node` para instalar Node).

> **Analogía: Piezas de LEGO**
> *   En lugar de fabricar tu propio ladrillo de plástico (escribir un script complejo de instalación), usas ladrillos LEGO estándar (Actions oficiales) para construir tu castillo (Pipeline) más rápido.

## 2.2 Laboratorio: Validando el Backend

Vamos a simular una app de Node.js y crear un pipeline de pruebas.

### Paso 1: Crear la App (Simulada)
En la raíz de tu repo, crea `package.json` para simular un proyecto:

```json
{
  "name": "globex-backend",
  "version": "1.0.0",
  "scripts": {
    "test": "echo 'Ejecutando tests...' && exit 0",
    "lint": "echo 'Revisando sintaxis...' && exit 0"
  }
}
```
*(Nota profesional: En un proyecto real, aquí irían comandos de Jest o ESLint).*

### Paso 2: Crear el Workflow de CI
Crea `.github/workflows/ci-backend.yml`:

```yaml
name: 02-Globex-CI

# Evento: Disparar en Pull Requests hacia la rama main
on:
  pull_request:
    branches: [ "main" ]
  push:
    branches: [ "main" ]

jobs:
  validate-code:
    runs-on: ubuntu-latest
    
    steps:
    # 1. Bajar el código (Checkout) - Imprescindible
    - name: Checkout del repositorio
      uses: actions/checkout@v4

    # 2. Instalar Node.js usando una Action oficial
    - name: Instalar Node.js 18
      uses: actions/setup-node@v4
      with:
        node-version: 18
        cache: 'npm' # Automáticamente cachea dependencias (optimización)

    # 3. Instalar dependencias
    - name: Instalar dependencias
      run: npm install

    # 4. Validar calidad (Lint)
    - name: Linting
      run: npm run lint

    # 5. Ejecutar Tests
    - name: Unit Tests
      run: npm test
```

### Paso 3: Probar el Fallo
1.  Sube el código. Debería pasar en verde.
2.  Edita `package.json` y cambia el script de test a `exit 1` (simular error).
3.  Sube el cambio.
4.  Observa cómo GitHub marca el commit con una ❌ roja. ¡El CI te ha protegido!

## 🏗️ Gestión en Producción (Production Management)

1.  **Pinning Versions (Fijar Versiones):**
    *   Usa siempre versiones específicas de las acciones: `actions/checkout@v4` en lugar de `master`. Mejor aún, usa el hash del commit (`actions/checkout@f43a...`) para inmutabilidad total y seguridad contra ataques a la cadena de suministro.
2.  **Caché de Dependencias:**
    *   Fíjate que usamos `cache: 'npm'`. En proyectos reales, `npm install` puede tardar 5 minutos. Con caché, tarda 10 segundos. Esto ahorra dinero (GitHub cobra por minutos de ejecución).

## 🚫 Errores Comunes (Common Errors)

1.  **"npm command not found"**
    *   **Causa:** Olvidaste el paso `actions/setup-node` o intentaste ejecutar npm antes de hacer el checkout.
    *   **Solución:** El orden importa. 1º Checkout, 2º Setup Node, 3º npm install.
    
2.  **El Workflow corre dos veces**
    *   **Causa:** Tienes configurado `on: push` y `on: pull_request` al mismo tiempo, y cuando haces push a una rama abierta con PR, se disparan ambos.
    *   **Solución:** Revisa los filtros de ramas en el `on:`.
