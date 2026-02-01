# Módulo 1: Introducción y Pods

## 1.1 Conceptos (Concepts)

### Kubernetes (K8s)
Es un orquestador. Docker gestiona contenedores en *una* máquina. Kubernetes gestiona contenedores en *mil* máquinas como si fueran una sola.

### El Pod
En K8s, no manejamos contenedores directamente. Manejamos **Pods**.
Un Pod es un envoltorio que puede contener uno o más contenedores (normalmente uno) que comparten IP y almacenamiento.

> **Analogía: El Guisante en la Vaina**
> *   **Contenedor:** El guisante.
> *   **Pod:** La vaina.
> *   K8s es el granjero. El granjero no cuenta guisantes sueltos, mueve vainas enteras. Si la vaina se pudre, la tira y pone una nueva.

### Arquitectura (Control Plane vs Worker Node)
*   **Control Plane (Cerebro):** Toma decisiones (API Server, Scheduler).
*   **Worker Node (Músculo):** Donde corren tus Pods.

## 1.2 Laboratorio: Hello KubeShip

Vamos a desplegar el portal de bienvenida para los conductores de KubeShip.

### Paso 1: Verificar tu Cluster
Asegúrate de que `minikube start` o tu Docker Desktop K8s esté corriendo.
```bash
kubectl get nodes
# Debería decir "Ready"
```

### Paso 2: Tu Primer Manifiesto (`pod.yaml`)
K8s es **Declarativo**. Pedimos lo que queremos en YAML.

Crea un archivo `pod.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: kubeship-web
  labels:
    app: portal
spec:
  containers:
    - name: nginx-container
      image: nginx:alpine
      ports:
        - containerPort: 80
```

### Paso 3: Aplicar y Verificar
```bash
# Enviar la "Carta a los Reyes Magos" al API Server
kubectl apply -f pod.yaml

# Ver si el Scheduler hizo su trabajo
kubectl get pods

# Ver detalles (IP, Nodo, Eventos)
kubectl describe pod kubeship-web
```

### Paso 4: Port Forwarding (Acceso temporal)
Por defecto, el Pod está aislado en la red interna del clúster. Para verlo desde tu PC local (localhost):
```bash
kubectl port-forward kubeship-web 8080:80
```
Abre `http://localhost:8080`. ¡Ahí está Nginx!

## 🏗️ Gestión en Producción (Production Management)

1.  **Nunca despliegues Pods "desnudos" (Naked Pods):**
    *   Si creas un Pod manualmente como acabamos de hacer y el nodo muere, **el Pod muere para siempre**. K8s no lo resucita.
    *   En producción siempre usaremos **Deployments** (Módulo 2) que gestionan los Pods.
2.  **Health Probes:**
    *   Siempre define `livenessProbe` (¿Estoy vivo?) y `readinessProbe` (¿Puedo recibir tráfico?). Sin esto, K8s enviará tráfico a un Pod que está arrancando y dará error 500.

## 🚫 Errores Comunes (Common Errors)

1.  **"ErrImagePull" o "ImagePullBackOff"**
    *   **Causa:** Escribiste mal el nombre de la imagen (`nginxxx`) o necesitas credenciales para un registro privado.
    *   **Solución:** Usa `kubectl describe pod <nombre>` y mira la sección `Events` al final.

2.  **"Connection Refused" en Port Forward**
    *   **Causa:** El contenedor no escucha en el puerto que crees, o el pod crasheó.
    *   **Solución:** Revisa `kubectl logs kubeship-web`.
