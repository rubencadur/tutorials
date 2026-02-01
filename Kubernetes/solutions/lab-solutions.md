# Soluciones de Laboratorios: Kubernetes

Aquí tienes el código de referencia para los ejercicios de cada módulo.

---

## Módulo 1: Primer Pod (`pod.yaml`)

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

---

## Módulo 2: Deployment y Service

**deployment.yaml**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kubeship-deploy
spec:
  replicas: 3
  selector:
    matchLabels:
      app: portal
  template:
    metadata:
      labels:
        app: portal
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        resources: # Best Practice: Límites
          limits:
            memory: "128Mi"
            cpu: "500m"
        ports:
        - containerPort: 80
```

**service.yaml**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: portal-svc
spec:
  selector:
    app: portal
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
```

---

## Módulo 4: Ingress (`ingress.yaml`)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: kubeship-ingress
spec:
  rules:
  - host: kubeship.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: portal-svc
            port:
              number: 80
```
