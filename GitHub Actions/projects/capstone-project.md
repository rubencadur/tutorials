# 🏆 Proyecto Final (Capstone): "Globex Enterprise Pipeline"

Has automatizado lo básico, pero el CTO de Globex Games quiere profesionalización.
Necesitamos soportar múltiples versiones del juego y estandarizar cómo desplegamos.

## El Escenario
El juego ahora tiene 3 versiones vivas:
1.  **Legacy:** Node.js 14 (A punto de morir).
2.  **Stable:** Node.js 18.
3.  **Next:** Node.js 20.

Además, tenemos 5 microservicios diferentes. No queremos copiar y pegar el archivo de "Deploy" 5 veces.

## Requisitos del Desafío

### 1. Matrix Build Strategy
Debes modificar el workflow de CI para que ejecute los tests **en paralelo** para las 3 versiones de Node.js (14, 18, 20).
*   Si falla la versión 20, no debe cancelar las otras.
*   Debe ejecutarse en Ubuntu y Windows (simultáneamente).

### 2. Reusable Workflow (DRY)
Crea una plantilla de workflow llamada `.github/workflows/reusable-deploy.yml`.
*   Debe aceptar **Inputs**: `environment_name` (string) y `port` (number).
*   Debe aceptar **Secrets**: `API_KEY`.
*   Debe imprimir: "Desplegando a [environment] en puerto [port] con key [***]".

### 3. Workflow Maestro
Crea un workflow final que:
1.  Use la **Matriz** para testear.
2.  Si todo pasa, llame al **Reusable Workflow** para desplegar a "Production".

## Entregables
1.  Archivo `matrix-ci.yml`.
2.  Archivo `reusable-deploy.yml`.
3.  Archivo `main-orchestrator.yml`.

---
¿Atascado? Las soluciones están en `../solutions/capstone-solution.md`, ¡pero inténtalo tú primero!
