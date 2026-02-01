# 🏆 Proyecto Final (Capstone): "The Golden Pipeline"

El Consejo de Administración de LegacyFin ha aprobado el presupuesto para modernizar el Core Bancario.
Quieren un pipeline que sea la envidia de Wall Street.

## El Escenario: La Auditoría de Seguridad
El equipo de seguridad ha impuesto tres reglas inquebrantables:
1.  **Nada se compila en local:** Todo debe ocurrir dentro de contenedores efímeros.
2.  **Trazabilidad Total:** Cada build debe generar un archivo `checksum.txt` que firme lo que se construyó.
3.  **Segregación de Responsabilidades:** El despliegue a PROD requiere aprobación manual Y solo ocurre si los tests pasaron.

## Requisitos del Desafío

Crea un `Jenkinsfile` que cumpla con lo siguiente:

1.  **Agente Dockerizado:** Usa una imagen de `maven:3-alpine` (o node) para la compilación.
2.  **Parallel Stages:** Ejecuta "Unit Tests" y "Static Analysis" (simulado con echo) en paralelo para ahorrar tiempo.
3.  **Artefactos:** Guarda el archivo compilado (simulado `app.jar`) y un `checksum.txt` usando `archiveArtifacts`.
4.  **Lógica de Ramas:**
    *   Si es rama `feature/*`: Solo compila y testea.
    *   Si es rama `main`: Compila, testea, pide aprobación manual, y despliega (echo "Deploying").
5.  **Notificación Final:** Usa el bloque `post` para imprimir un mensaje diferente si fue SUCCESS o FAILURE.

## Entregables
1.  Un archivo `Jenkinsfile` completo y comentado.

---
¿Atascado? Las soluciones están en `../solutions/capstone-solution.md`, ¡pero inténtalo tú primero!
