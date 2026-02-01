# Módulo 4: Despliegue Continuo (CD)

Ya testeamos (CI) y empaquetamos (Docker). Ahora toca desplegar a los servidores de "Globex".

## 4.1 Conceptos (Concepts)

### Entornos (Environments)
GitHub permite definir "Environments" (ej: `production`, `staging`). Esto permite:
*   **Protection Rules:** "Requerir aprobación de Manolo antes de desplegar a Producción".
*   **Secrets específicos:** La clave de la DB de producción es diferente a la de staging.

> **Analogía: Las Esclusas de Seguridad**
> *   Pasar de Desarollo a Producción no es abrir una puerta. Es pasar por una esclusa. Debes identificarte, esperar aprobación y solo entonces se abre la compuerta.

## 4.2 Laboratorio: Simulación de Despliegue

Como no tenemos una nube real (AWS/Azure) conectada ahora mismo, simularemos el despliegue usando un script SSH.

### Paso 1: Definir el Workflow de CD (Staging)
Crea `.github/workflows/deploy-staging.yml`.
Observa la cláusula `needs`: esto crea dependencias.

```yaml
name: 04-Deploy-Staging

on:
  workflow_run:
    workflows: ["03-Docker-Build"] # Se dispara cuando el Build de Docker termina OK
    types:
      - completed

jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'success' }} # Solo si el anterior fue verde
    environment: staging # ¡Ojo a esto!
    
    steps:
      - name: Simular Despliegue SSH
        run: |
          echo "Conectando al servidor staging.globex.com..."
          echo "Descargando imagen Docker..."
          echo "Reiniciando servicios..."
          sleep 5 # Simular tiempo
          echo "✅ ¡Despliegue completado!"
```

### Paso 2: Configurar Environment (Solo Repos Públicos o Pro)
*Nota: Si estás en un repo privado gratuito, Environments no funciona igual. Puedes saltar la parte de "environment: staging" en el YAML.*

1.  Ve a *Settings -> Environments*.
2.  Crea `staging`.
3.  (Opcional) Añade "Required reviewers" y ponte a ti mismo.

### Paso 3: Ejecutar
1.  Haz un cambio en el código y sube (Push).
2.  Esto disparará `03-Docker-Build`.
3.  Cuando `03` termine, GitHub disparará automáticamente `04-Deploy-Staging`.
4.  Si configuraste aprobación manual, el workflow se pausará esperando tu "OK".

## 🏗️ Gestión en Producción (Production Management)

1.  **OIDC (OpenID Connect):**
    *   No guardes claves de AWS (`AWS_ACCESS_KEY`) en GitHub Secrets. Son difíciles de rotar y peligrosas.
    *   Usa **OIDC**. Permite que GitHub "se presente" ante AWS diciendo "Soy el repo Globex, déjame entrar". AWS le da un token temporal. Es mucho más seguro (Keyless).
2.  **Concurrency Groups:**
    *   Si haces 5 commits seguidos, no quieres 5 despliegues simultáneos peleándose.
    *   Usa `concurrency: production` en el workflow para que GitHub cancele los despliegues viejos o los ponga en cola.

## 🚫 Errores Comunes (Common Errors)

1.  **"Resource not accessible by integration"**
    *   **Causa:** El evento `workflow_run` ocurre en el contexto de la rama por defecto, a veces causa problemas de permisos si intentas tocar PRs.
    
2.  **El workflow deploy no salta**
    *   **Causa:** Asegúrate de que el nombre en `workflows: ["03-Docker-Build"]` coincide EXACTAMENTE con el `name:` dentro del archivo YAML del módulo 3 (no el nombre del archivo).
