# Módulo 3: Configuración y Secretos

En KubeShip tenemos entornos de DEV, QA y PROD. No podemos "quemar" (hardcode) las contraseñas de la base de datos en la imagen Docker.

## 3.1 Conceptos (Concepts)

### ConfigMap
Objeto para guardar configuración no confidencial (URLs, colores, variables de entorno).

### Secret
Objeto para guardar datos sensibles (Passwords, Tokens API). K8s los almacena en base64 (y encriptados en etcd si se configura bien).

> **Analogía: La Mochila del Viajero**
> *   **La Persona (Pod):** Es la misma (mismo código).
> *   **El Entorno:** Si viaja al Polo Norte, le das una mochila (ConfigMap) con abrigo. Si viaja al Caribe, le das una con bañador.
> *   La persona no cambia, solo lo que le inyectas desde fuera.

## 3.2 Laboratorio: Inyección de Configuración

Vamos a hacer que nuestro Nginx salude en diferentes idiomas usando ConfigMaps.

### Paso 1: Crear ConfigMap (`config.yaml`)
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-idioma
data:
  SALUDO: "¡Hola KubeShip desde España!"
  COLOR: "blue"
```
`kubectl apply -f config.yaml`

### Paso 2: Crear Secret (`secret.yaml`)
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-credenciales
type: Opaque
data:
  # echo -n "secreto123" | base64 -> c2VjcmV0bzEyMw==
  DB_PASS: c2VjcmV0bzEyMw== 
```
`kubectl apply -f secret.yaml`

### Paso 3: Modificar Deployment para usar Variables
Edita tu `deployment.yaml`:

```yaml
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        env: # Inyectamos variables de entorno
        - name: MENSAJE_BIENVENIDA
          valueFrom:
            configMapKeyRef:
              name: app-idioma
              key: SALUDO
        - name: PASSWORD_BD
          valueFrom:
            secretKeyRef:
              name: app-credenciales
              key: DB_PASS
```
(Como Nginx no usa estas variables por defecto, tendríamos que entrar al pod y hacer `env` para verlas, o usar una imagen custom que imprima variables).

**Verificación:**
`kubectl exec -it <nombre-pod> -- env | grep MENSAJE`
Deberías ver: `MENSAJE_BIENVENIDA=¡Hola KubeShip desde España!`

## 🏗️ Gestión en Producción (Production Management)

1.  **Secretos Externos:**
    *   Los Secrets de K8s son base64 (fáciles de decodificar). No los subas a Git.
    *   Usa herramientas como **Sealed Secrets** (Bitnami) o **External Secrets Operator** (para leer de AWS Secrets Manager / Azure Vault) en entornos corporativos.
2.  **Configmap Inmutable:**
    *   Si cambias un ConfigMap, el Pod *no* se entera automáticamente (a menos que uses volúmenes montados).
    *   Lo mejor es crear un ConfigMap nuevo (`app-config-v2`) y actualizar el Deployment. Eso fuerza un Rolling Update limpio.

## 🚫 Errores Comunes (Common Errors)

1.  **"CreateContainerConfigError"**
    *   **Causa:** El Deployment intenta leer un ConfigMap o Secret que NO existe (error tipográfico en el nombre).
    *   **Solución:** Revisa `kubectl get cm` y asegura que el nombre coincide.

2.  **Base64 con salto de línea**
    *   Al crear secrets a mano: `echo "pass" | base64` a veces mete un `\n` al final que rompe la contraseña.
    *   **Solución:** Usa `echo -n "pass" | base64`.
