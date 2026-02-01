# Módulo 4: Almacenamiento y Networking Avanzado

KubeShip crece. Necesitamos recibir tráfico real de internet (Ingress) y guardar datos de paquetes (Persistent Volumes).

## 4.1 Conceptos (Concepts)

### Persistent Volume (PV) & Claim (PVC)
Los Pods son efímeros. Si guardas un archivo en `/tmp` y el pod muere, adiós archivo.
Para guardar datos, usamos PVs.
*   **PVC (Claim):** Es el ticket de petición. "Quiero 10GB de disco rápido".
*   **PV (Volume):** Es el disco real. K8s busca un disco que cumpla el ticket y se lo asigna (Bind).

### Ingress
Es el portero de la discoteca.
El Service `LoadBalancer` es caro (una IP pública por servicio).
El **Ingress** te permite tener UNA sola IP pública y enrutar por nombre de dominio (`api.kubeship.com`, `web.kubeship.com`).

> **Analogía: El Conserje del Hotel**
> *   **Service:** Es tener una puerta directa a la calle para cada habitación. Inseguro y caro.
> *   **Ingress:** Es la recepción. Entras por la puerta principal y el conserje te dice: "Habitación 101 a la derecha, Restaurante a la izquierda".

## 4.2 Laboratorio: Ingress Nginx

*Nota: Necesitas activar Ingress en Minikube: `minikube addons enable ingress`.*

### Paso 1: Manifiesto Ingress (`ingress.yaml`)
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: kubeship-ingress
spec:
  rules:
  - host: kubeship.local # Dominio falso que mapearemos en /etc/hosts
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: portal-svc # Apunta a nuestro servicio del Modulo 2
            port:
              number: 80
```
`kubectl apply -f ingress.yaml`

### Paso 2: Truco de DNS (/etc/hosts)
Averigua la IP de tu Ingress Controller: `minikube ip` o `kubectl get ingress`.
Edita tu archivo hosts (Windows: `C:\Windows\System32\drivers\etc\hosts`) y añade:
`192.168.x.x  kubeship.local`

### Paso 3: Probar
Abre el navegador en `http://kubeship.local`.
Deberías ver tu Nginx del Módulo 2. ¡Entrando por dominio!

## 🏗️ Gestión en Producción (Production Management)

1.  **StorageClass:**
    *   No crees PVs a mano. Usa **StorageClasses** (gp3 en AWS, standard en GKE).
    *   Solo crea el PVC (`pvc.yaml`) y la nube te creará el disco automáticamente (Dynamic Provisioning).
2.  **Cert-Manager:**
    *   Para HTTPS automático, instala **cert-manager**. Detecta tus objetos Ingress y pide certificados gratuitos a Let's Encrypt automáticamente. Magia pura.

## 🚫 Errores Comunes (Common Errors)

1.  **"Address: <empty>" en Ingress**
    *   El Ingress no obtiene IP.
    *   **Causa:** Falta el Ingress Controller (Nginx, Traefik, ALB). En la nube lo gestiona el proveedor, en local necesitas instalarlo.

2.  **PVC "Pending"**
    *   **Causa:** Pides una StorageClass que no existe, o pediste 1000GB y no hay espacio.
    *   **Solución:** `kubectl describe pvc <nombre>`.
