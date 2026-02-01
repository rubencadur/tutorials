# Laboratorio 3: Diseño de Resiliencia (Doom's Day)

> "La esperanza no es una estrategia de recuperación de desastres."

En este laboratorio, te enfrentarás al peor escenario posible para un arquitecto Cloud.

## 1. El Estado Actual (Antes del Desastre)

Tienes una aplicación web "Standard" de 3 capas para una tienda online, desplegada en **AWS (Región us-east-1)**.

### Arquitectura Actual:
1.  **DNS:** Route53 (AWS Managed).
2.  **Frontend/Backend:** EC2 Instances en un Auto Scaling Group (en 1 sola Región).
3.  **Base de Datos:** RDS MySQL (Single AZ).
4.  **Almacenamiento:** S3 Buckets para imágenes.

Costo Mensual Aproximado: **$1,000 USD**.

---

## 2. El Incidente: "La Gran Oscuridad"

Es Martes, 10:00 AM. Black Friday.
De repente, **Route53 cae globalmente**. Nadie puede resolver tus dominios. Al mismo tiempo, reportes indican que la región `us-east-1` tiene problemas graves de conectividad.

Tu tienda está 100% caída. Estás perdiendo $10,000 USD por minuto.

## 3. Tu Misión: Rediseño de Supervivencia

Debes proponer una nueva arquitectura que pueda sobrevivir a este escenario en el futuro. Tienes dos caminos posibles, pero un presupuesto limitado.

### Opciones de Estrategia:

#### Opción A: Multi-Región Nativa (AWS)
*   Desplegar réplicas en `eu-west-1`.
*   Usar DynamoDB Global Tables (replicación activa-activa).
*   Usar un DNS secundario fuera de AWS (ej: Cloudflare).

#### Opción B: Cloud-Agnostic (Híbrido)
*   Tener una copia de la "infraestructura mínima" corriendo en Google Cloud (GCP) o en un servidor On-Premise.
*   Esto requiere no usar servicios propietarios (adios a DynamoDB/Lambda, hola a Kubernetes/Postgres).

### Restricción de Presupuesto
Tu nuevo presupuesto mensual máximo es **$2,500 USD** (2.5x el actual). No puedes gastar infinito.

## 4. Entregables

### 1. Diagrama de la Nueva Arquitectura
Dibuja (o describe textualmente) los nuevos componentes.
*   ¿Dónde está el DNS ahora?
*   ¿Cómo se sincronizan los datos entre regiones/nubes?

### 2. Análisis Costo-Beneficio
Completa esta tabla para justificar tu elección ante el CFO.

| Ítem | Arquitectura Antigua | Arquitectura Nueva | Diferencia |
| :--- | :--- | :--- | :--- |
| **Complejidad Operativa (1-10)** | 3 (Baja) | [Tu Calificación] | ¿Vale la pena? |
| **Costo Mensual** | $1,000 | $[Tu Estimación] | +$X |
| **RTO (Tiempo de Recuperación)** | Indefinido (Hasta que AWS arregle Route53) | [Tu tiempo estimado, ej: 15 mins] | |

### Reflexión
¿Vale la pena triplicar la complejidad para protegerse de un evento que ocurre una vez cada 5 años? ¿Por qué sí o por qué no?
