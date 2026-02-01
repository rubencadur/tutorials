# Módulo 1: Introducción a Docker

## 1.1 Conceptos (Concepts)

### Contenedores vs Máquinas Virtuales (VMs)
*   **VM:** Virtualiza el Hardware. Pesada (GBs). Lenta de arrancar. Trae su propio Sistema Operativo (OS).
*   **Contenedor:** Virtualiza el Sistema Operativo. Ligero (MBs). Arranca en milisegundos. Comparte el Kernel (corazón) del anfitrión.

> **Analogía: La Casa vs El Apartamento**
> *   **VM (Casa):** Tienes tu propia estructura, tuberías, calefacción y muros perimetrales. Aislamiento total, pero caro de construir.
> *   **Contenedor (Apartamento):** Tienes tus propias paredes y muebles (Librerías/Código), pero compartes los cimientos, tuberías y electricidad (Kernel) con el resto del edificio. Es eficiente.

### Imagen vs Contenedor
*   **Imagen:** La clase, el molde, el plano. (Solo lectura).
*   **Contenedor:** El objeto, la instancia, el edificio vivo. (Ejecución).

## 1.2 Laboratorio: Hello ShopStream

Vamos a ejecutar un servidor web simple para la página de "Próximamente" de ShopStream.

### Paso 1: Ejecutar tu primer contenedor
```bash
docker run --name shop-landing -d -p 8080:80 nginx:alpine
```
*   `--name`: Nombre amigable.
*   `-d`: Detached (Segundo plano).
*   `-p 8080:80`: Mapeo de puertos (Puerto PC : Puerto Contenedor).
*   `nginx:alpine`: La imagen a usar (versión ligera).

### Paso 2: Verificar
Abre tu navegador en `http://localhost:8080`. ¡Verás la página de bienvenida de Nginx!

### Paso 3: Interactuar
Entra dentro del contenedor ("Matrix style"):
```bash
docker exec -it shop-landing sh
# Ahora estás dentro de Linux Alpine
ls /usr/share/nginx/html
exit
```

### Paso 4: Limpieza
```bash
docker stop shop-landing
docker rm shop-landing
```

## 🏗️ Gestión en Producción (Production Management)

1.  **Rootless Mode:**
    *   Por defecto, el demonio de Docker corre como `root`. Si un hacker escapa del contenedor, tiene control total del servidor.
    *   En producción, instala Docker en modo **Rootless** o usa Podman para mitigar riesgos.
2.  **Tags Específicos:**
    *   Nunca uses `nginx:latest`. Mañana podría actualizarse a una versión que rompa tu config.
    *   Usa `nginx:1.25.3-alpine`. Inmutabilidad = Estabilidad.

## 🚫 Errores Comunes (Common Errors)

1.  **"Bind for 0.0.0.0:8080 failed: port is already allocated"**
    *   **Causa:** Ya tienes otro programa (u otro contenedor) usando el puerto 8080.
    *   **Solución:** Cambia el puerto izquierdo: `-p 8081:80`.

2.  **"Exited with code 137"**
    *   **Causa:** Out Of Memory (OOM). El contenedor consumió más RAM de la permitida.
    *   **Solución:** Revisa fugas de memoria en tu app o aumenta los límites.
