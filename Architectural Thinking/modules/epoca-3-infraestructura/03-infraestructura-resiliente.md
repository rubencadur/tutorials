# Módulo 3: Infraestructura y Diseño para el Fallo (Design for Failure)

> "Todo falla, todo el tiempo." - Werner Vogels, CTO de Amazon.

Como arquitectos, no diseñamos para *evitar* el fallo (eso es imposible). Diseñamos para *sobrevivir* a él.

## 1. Conceptos de Alta Disponibilidad (HA)

La **Disponibilidad** es la probabilidad de que el sistema funcione en un momento dado.

### Redundancia
La regla de oro: `N+1`. Si necesitas 1 servidor para soportar la carga, ten 2. Si necesitas 2, ten 3.
*   **Componentes sin estado (Stateless):** Fácil. Pon un Balanceador de Carga y 3 servidores detrás. Si uno muere, el balanceador deja de enviarle tráfico.
*   **Componentes con estado (Stateful):** Difícil (Bases de Datos). Requiere replicación (Maestro-Esclavo o Multi-Master).

### Single Point of Failure (SPOF)
Es un cuello de botella arquitectónico. Un componente que, si muere, tumba TODO el sistema.
*   *Ejemplo clásico:* Una base de datos única sin réplica. Un balanceador de carga no configurado en HA.

## 2. Estrategias de Despliegue: Zona vs Región

Para ser resilientes, debemos distribuir físicamente las cosas.

### Zonas de Disponibilidad (Availability Zones - AZ)
Dentro de una **Región** (ej: `us-east-1` en Virginia), existen múltiples **Zonas** (edificios de data centers separados por km, con electricidad y red independientes).
*   **Estrategia Multi-AZ:** Desplegar tu app en al menos 2 AZs. Si se inunda el data center "A", el "B" sigue funcionando.
*   *Latencia:* Muy baja (<1ms) entre zonas. Se siente como una red local.

### Regiones (Regions)
Zonas geográficas separadas por miles de km (ej: Virginia, Frankurt, Tokyo).
*   **Estrategia Multi-Región:** Protección contra desastres naturales masivos (huracanes, guerras) o cortes globales de fibra.
*   *Latencia:* Alta. Diseñar para Multi-Región es un orden de magnitud más caro y complejo que Multi-AZ.

### Patrones de Disaster Recovery (DR)
1.  **Pilot Light:** La base de datos se replica a otra región, pero los servidores de la app están apagados (se encienden solo en emergencia). Barato, recuperación lenta (RTO - Recovery Time Objective alto).
2.  **Warm Standby:** Una versión reducida de la app corre siempre en la segunda región. Recuperación media.
3.  **Active-Active:** Ambas regiones reciben tráfico real simultáneamente. Muy caro, recuperación instantánea (RTO cero).

---

## 🧪 Laboratorio 3: El Desafío "Apocalipsis de Región"

### Contexto
Recuperamos el diseño de **"NeoGlobal Fintech"** del laboratorio anterior. Tu diseño actual funciona bien en la región `eu-west-1` (Irlanda).

### El Incidente
Un evento catastrófico (fallo masivo de proveedores de red) ha desconectado completamente Irlanda de internet. La región entera es inaccesible.

### Tarea
Adapta tu diseño para sobrevivir a este escenario **sin perder datos bancarios**.

1.  **Base de Datos (Cuentas):**
    *   ¿Qué tipo de replicación necesitas tener configurada *antes* del desastre? (Síncrona vs Asíncrona entre regiones).
    *   *Trade-off:* Si es síncrona, cada pago en Europa espera a que se confirme en América (latencia horrible). Si es asíncrona, podrías perder los últimos 5 segundos de transacciones si Irlanda explota. ¿Qué eliges?

2.  **Tráfico de Entrada:**
    *   ¿Cómo diriges a los usuarios de la App Móvil hacia la nueva región (ej: `us-east-1`) si `eu-west-1` no responde? (Pista: DNS Global / GSLB).

### Entregable del Laboratorio

Debes producir un **Diagrama de Despliegue Cloud (Alto Nivel)** usando iconos de AWS, Azure o GCP.

**Requisitos del Diagrama:**
*   Mostrar **2 Regiones**.
*   Mostrar **Bases de Datos** y la flecha de replicación entre ellas.
*   Mostrar el componente de **DNS / Traffic Manager** global.
*   Indicar qué componentes están "Activos" y cuáles en "Standby".

Puedes usar herramientas como Draw.io, Excalidraw o PlantUML.
