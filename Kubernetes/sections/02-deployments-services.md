# Módulo 2: Deployments y Servicios

Desplegar pods a mano es peligroso. Si el trabajador se enferma, nadie reemplaza al pod. KubeShip necesita automatización y redundancia.

## 2.1 Conceptos (Concepts)

### Deployment (ReplicaSet)
Es el capataz. Tú le dices: "Quiero 3 copias de Nginx siempre".
Si un pod muere, el Deployment crea otro instantáneamente. **Auto-healing**.

### Service (Servicio)
Es la operadora telefónica. Los Pods nacen y mueren, sus IPs cambian cada minuto.
El **Service** te da una IP fija y estable. Reparte el tráfico (Load Balancing) entre todos los Pods vivos.

> **Analogía: El Call Center**
> *   **Pods:** Los agentes telefónicos. Unos van al baño, otros se van a casa. Cambian de silla.
> *   **Service:** El número único 900-KUBESHIP. El cliente llama ahí, y la centralita pasa la llamada a cualquier agente disponible. Al cliente no le importa qué agente contesta.

## 2.2 Laboratorio: Escalando KubeShip

### Paso 1: El Deployment (`deployment.yaml`)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kubeship-deploy
spec:
  replicas: 3 # ¡Quiero 3 clones!
  selector:
    matchLabels:
      app: portal # Vigila a los pods con esta etiqueta
  template: # Plantilla para crear nuevos pods
    metadata:
      labels:
        app: portal
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
```
Aplícalo: `kubectl apply -f deployment.yaml`.
Mira cómo nacen 3 pods: `kubectl get pods`.

### Paso 2: El Servicio (`service.yaml`)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: portal-svc
spec:
  type: ClusterIP # Solo accesible desde dentro del cluster
  selector:
    app: portal # Envía tráfico a los pods etiquetados 'app: portal'
  ports:
    - port: 80 # Puerto del servicio
      targetPort: 80 # Puerto del pod
```
Aplícalo: `kubectl apply -f service.yaml`.

### Paso 3: Probar Resiliencia
1.  Borra un pod a mano: `kubectl delete pod <nombre-de-uno-de-los-3>`.
2.  Rápidamente ejecuta `kubectl get pods`.
3.  ¡Verás que el Deployment ya ha creado uno nuevo (Age: 5s) para volver a tener 3!

## 🏗️ Gestión en Producción (Production Management)

1.  **Rolling Updates:**
    *   Cambia la imagen en el YAML de `nginx:alpine` a `nginx:latest` y reaplica.
    *   Observa `kubectl rollout status deployment/kubeship-deploy`. K8s cambia los pods uno a uno. Sin tiempo de inactividad.
2.  **Resource Limits:**
    *   ¡CRÍTICO! Siempre pon `resources.limits` (CPU/RAM). Si no, un pod con un bug puede comerse toda la RAM del nodo y matar a todos los demás vecinos (Noisy Neighbor).

## 🚫 Errores Comunes (Common Errors)

1.  **Selectores incorrectos**
    *   Si el `selector` del Service no coincide exactamente con las `labels` del Pod, el tráfico no llega a ningún lado (Endpoints: <none>).
    *   **Debug:** `kubectl get endpoints portal-svc`. Si está vacío, tus etiquetas están mal.

2.  **CrashLoopBackOff**
    *   El contenedor arranca y muere inmediatamente, en bucle.
    *   **Causa:** Error en el código de la app o falta de configuración.
    *   **Solución:** `kubectl logs <nombre-pod> --previous`.
