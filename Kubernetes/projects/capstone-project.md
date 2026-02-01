# 🏆 Proyecto Final (Capstone): "The HA Logistics Platform"

KubeShip lanza su sistema de seguimiento de paquetes en tiempo real.
El tráfico es impredecible. Necesitamos que el sistema "respire" (escale) solo.

## El Escenario
La arquitectura requerida es:
1.  **Frontend (Stateless):** Nginx sirviendo HTML estático. Debe escalar si la CPU supera el 50%.
2.  **Backend (Stateful):** Redis para guardar el caché de los paquetes. Debe tener persistencia.
3.  **Acceso:** Todo accesible vía `tracking.kubeship.local`.

## Requisitos del Desafío

### 1. StatefulSet para Redis
No uses Deployment para bases de datos. Usa **StatefulSet**.
Configura un PVC para que cada réplica tenga su propio disco de 1GB.

### 2. Horizontal Pod Autoscaler (HPA)
El Frontend necesita un HPA.
*   Mínimo réplicas: 1
*   Máximo réplicas: 5
*   Target CPU: 50%
*   *Nota: Necesitas Metrics Server activado (`minikube addons enable metrics-server`).*

### 3. Ingress Path Routing
Configura un Ingress que:
*   `/` vaya al Frontend.
*   `/api` vaya al Backend (simulado).

## Entregables
1.  Archivo `redis-statefulset.yaml`.
2.  Archivo `frontend-hpa.yaml`.
3.  Archivo `ingress-rules.yaml`.

---
¿Atascado? Las soluciones están en `../solutions/capstone-solution.md`.
