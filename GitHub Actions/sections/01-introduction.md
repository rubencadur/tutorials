# Módulo 1: Introducción a GitHub Actions

## 1.1 Conceptos (Concepts)

GitHub Actions es la plataforma de automatización integrada en GitHub. No solo sirve para CI/CD, sino para reaccionar a cualquier evento en tu repositorio.

### Workflows, Jobs y Steps
La estructura es jerárquica:
1.  **Workflow (Flujo de Trabajo):** El proceso completo (ej: "Desplegar a Producción"). Se dispara por un **Evento** (ej: `git push`).
2.  **Job (Trabajo):** Una tarea grande que corre en una máquina virtual (**Runner**). Los Jobs corren en paralelo por defecto.
3.  **Step (Paso):** Una instrucción individual dentro de un Job (ej: "Bajar código", "Ejecutar Tests").

> **Analogía: La Cocina del Restaurante**
> *   **Workflow:** "Servir una Cena". Se dispara cuando llega un cliente (Evento).
> *   **Job 1 (Cocinero A):** Prepara el plato principal.
> *   **Job 2 (Cocinero B):** Prepara el postre. (Trabajan en paralelo/al mismo tiempo).
> *   **Step:** Cortar cebolla, Encender fuego, Emplatar. Son instrucciones secuenciales que hace un cocinero.

## 1.2 Laboratorio: Hello Globex

Vamos a configurar el repositorio y crear nuestro primer workflow.

### Paso 1: Configurar el Repo
1.  Crea un nuevo repositorio en GitHub llamado `globex-backend`.
2.  Clónalo en tu máquina.
3.  Crea la carpeta mágica donde viven las acciones: `.github/workflows`.

### Paso 2: El Fichero YAML
Crea el archivo `.github/workflows/hello.yml`:

```yaml
name: 01-Hello-Globex

# Trigger: ¿Cuándo se ejecuta?
on: [push] 

jobs:
  # Mi primer trabajo
  saludo-inicial:
    runs-on: ubuntu-latest  # La máquina virtual (Runner)
    
    steps:
      - name: Paso 1 - Saludar
        run: echo "¡Hola Globex Games! El sistema está arrancando..."
        
      - name: Paso 2 - Ver información del sistema
        run: |
          echo "Corriendo en:"
          uname -a
          node --version
```

### Paso 3: Ejecutar
1.  Haz `git add`, `git commit` y `git push`.
2.  Ve a la pestaña **Actions** en tu repositorio en GitHub.
3.  Verás el workflow `01-Hello-Globex` ejecutándose (círculo amarillo) o completado (check verde).
4.  Haz clic en él y explora los logs del job `saludo-inicial`.

## 🏗️ Gestión en Producción (Production Management)

1.  **Nombres Claros:**
    *   No llames a tus archivos `test.yml` o `action.yml`. Usa nombres descriptivos como `ci-backend-main.yml` o `daily-security-scan.yml`.
2.  **Ramas Protegidas:**
    *   En producción, los workflows críticos suelen dispararse solo en ramas protegidas (`main`, `develop`) o mediante Pull Requests, no en cada commit de una rama temporal.

## 🚫 Errores Comunes (Common Errors)

1.  **"Workflow not picking up" (No aparece en Actions)**
    *   **Causa:** Carpeta mal nombrada. A veces la gente escribe `.github/workflow` (singular) en lugar de `.github/workflows` (plural).
    *   **Solución:** Renombra la carpeta a plural.
    
2.  **Errores de indentación YAML**
    *   **Mensaje:** `syntax error: ...`
    *   **Solución:** YAML es estricto con los espacios. Usa un linter en VS Code. Nunca uses tabuladores (Tabs), usa espacios.
