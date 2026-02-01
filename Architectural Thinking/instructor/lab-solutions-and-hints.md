# Guía del Instructor: Soluciones, Pistas y Trampas Comunes

Este documento es confidencial para el facilitador. Contiene las "respuestas correctas" (o más bien, ideales) y preguntas para desafiar a los alumnos.

---

## 🧪 Lab 1: Análisis de Stakeholders (Conflicto CTO/CFO/PM)

### 1. El Camino Dorado (Solución Ideal)
El alumno debería identificar que **Time-to-Market (PM)** y **Costo (CFO)** son, en este escenario, más críticos para la supervivencia de la empresa que la Perfección Técnica (CTO).
*   **Decisión Ganadora:** Arquitectura Serverless o PaaS (Heroku/Vercel) o incluso un Monolito Modular rápido.
    *   *Satisface al CFO:* Pay-per-use (Serverless escala a cero).
    *   *Satisface al PM:* Despliegue muy rápido, sin configurar K8s.
    *   *Sacrifica al CTO:* Se acepta deuda técnica y "Vendor Lock-in".

### 2. Trampas Comunes (Errores de Alumno)
*   **El Pacificador:** Intentar contentar al CTO prometiendo Microservicios y Kubernetes en 4 semanas. Es imposible y lleva al fracaso del proyecto.
*   **Ignorar al CFO:** Proponer una arquitectura que requiere servidores encendidos 24/7 cuando el requisito explícito era "costo cero si nadie ve pelis".

### 3. Preguntas de Sondeo (Socráticas)
*   *"Has elegido Microservicios. ¿Cuánto tiempo tardarás en configurar el pipeline de CI/CD, el Service Mesh y la observabilidad antes de escribir la primera línea de código de negocio?"*
*   *"El PM dice que si no lanzamos en 4 semanas cerramos. ¿Tu arquitectura compleja cabe en 4 semanas?"*

---

## 🧪 Lab 2: Mapeo de Dominios (OmniShop)

### 1. El Camino Dorado
Separación clara entre al menos 3 contextos:
*   **Ventas/Catálogo:** (Carrito, Fotos, Recomendaciones). Define "Producto" por Marketing.
*   **Logística/Envíos:** (Etiquetas, Peso, Stock Físico). Define "Producto" por Dimensiones.
*   **Finanzas/Pagos:** (Impuestos, Tarjetas, Fraude).

### 2. Trampas Comunes
*   **El "Contexto Utils":** Crear una caja llamada "Varios" o "Common" donde meten "Enviar Email" y "Validar Usuario". Eso acopla todo.
*   **Duda de Impuestos:** Poner "Calcular Impuestos" en Ventas. *Corrección:* Los impuestos suelen ser complejos y cambiar por ley, mejor en Finanzas o un contexto de "Pricing".
*   **Ignorar la vuelta:** Poner "Devoluciones (RMA)" en Ventas. Una devolución es un proceso logístico inverso complejo, pertenece más a Logística/Post-venta.

### 3. Preguntas de Sondeo
*   *"Si cambio la librería de generación de PDFs de etiquetas de envío, ¿por qué debería enterarse el equipo que gestiona el Carrito de Compras?"* (Prueba de acoplamiento).
*   *"¿Tu servicio de 'Recomendaciones' necesita saber cuánto pesa el paquete?"*

---

## 🧪 Lab 3: Diseño de Resiliencia (Doom's Day)

### 1. El Camino Dorado
Reconocer que el presupuesto ($2.5k) **NO alcanza** para una arquitectura `Active-Active` real en dos nubes (Opción B completa).
*   **Mejor Solución:** **Pilot Light en Multi-Región (AWS).**
    *   Tener los datos replicados en `eu-west-1` (S3 Cross-Region Replication, RDS Read Replica asíncrona).
    *   Tener la infraestructura de cómputo (EC2) apagada o en mínima expresión (ASG min=0 o 1) en Europa.
    *   En caso de desastre, escalar Europa.
    *   Usar un DNS externo a Route53 (o asumir el riesgo de Route53 como servicio global muy fiable, aunque el escenario dice que falló).

### 2. Trampas Comunes
*   **Gastar infinito:** Proponer Kubernetes Federation sobre AWS y Google Cloud con bases de datos sincronizadas en tiempo real. Eso cuesta $10k+, no $2.5k.
*   **Olvidar los Datos:** Proponer levantar servidores en Europa pero no explicar cómo llegaron los datos de la base de datos hasta allí *antes* del desastre.

### 3. Preguntas de Sondeo
*   *"Has propuesto Multi-Cloud (AWS + GCP). ¿Has calculado el costo de transferencia de datos de salida (Egress) para replicar la base de datos constantemente?"*
*   *"Si tu DNS principal (Route53) está caído... ¿cómo se van a enterar tus usuarios de que deben ir a la IP de Google Cloud?"* (Apunta a la necesidad de DNS secundario o estrategia de cliente).
