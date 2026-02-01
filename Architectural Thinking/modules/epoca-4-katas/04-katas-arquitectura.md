# Módulo 4: Katas de Arquitectura y Restricciones del Caos

> "Ningún plan de batalla sobrevive al primer contacto con el enemigo (o con el presupuesto)."

En este último módulo, no aprenderemos teoría nueva. Pondremos a prueba tu diseño final sometiéndolo a situaciones de presión realistas.

## El Dojo del Arquitecto

Has diseñado un sistema ideal. Ahora, el negocio cambia las reglas del juego. Debes seleccionar UNA de las siguientes "Restricciones del Caos" y modificar tu arquitectura actual para sobrevivir a ella.

### 🎭 Restricción A: El Hachazo Presupuestario (FinOps)
**Escenario:** El CFO entra en la sala. La ronda de inversión no salió como se esperaba. Se ha decretado un recorte del **40% en costos de infraestructura** inmediato.

**Tu Desafío:**
*   **Adiós a los servidores inactivos:** No podemos pagar por CPU que no usamos.
*   **Adiós a las licencias caras:** Reemplazar servicios gestionados premium (ej: Oracle, SQL Server Enterprise) por alternativas Open Source o Serverless.
*   **Objetivo:** Rediseñar la solución utilizando **Serverless (FaaS)** o contenedores "Scale-to-Zero" (como Cloud Run o Azure Container apps) para pagar solo por milisegundo de ejecución.
*   *Pregunta clave:* ¿Cómo afecta el "Cold Start" (arranque en frío) de Serverless a tu latencia? ¿Es aceptable?

### 🎭 Restricción B: La Ley de Soberanía de Datos (Legal)
**Escenario:** Se aprueba una nueva ley en el país donde operamos. Los datos "Sensibles" (PII) de los ciudadanos **NO pueden salir físicamente de las fronteras nacionales** ni residir en nubes públicas extranjeras. Sin embargo, los datos "Anonimizados" sí pueden estar en la nube para análisis.

**Tu Desafío:**
*   **Arquitectura Híbrida:** Diseñar una solución **Híbrida**.
    *   Una parte (On-Premise / Datacenter Local) para guardar la base de datos de usuarios cifrada.
    *   Otra parte (Nube Pública) para el procesamiento masivo y la app web.
*   *Pregunta Clave:* ¿Cómo conectas ambos mundos de forma segura (VPN? DirectConnect?)? ¿Cómo afecta la latencia de esa conexión a la experiencia de usuario?

### 🎭 Restricción C: El Legado Inmortal (Integración)
**Escenario:** Nuestra empresa acaba de adquirir a un competidor antiguo. Tienen un Mainframe (AS/400) de hace 20 años que gestiona el inventario central. Es imposible migrarlo o apagarlo en los próximos 5 años.

**Tu Desafío:**
*   **Integración:** Tu moderno sistema de microservicios debe leer y escribir en ese sistema legado en tiempo real.
*   **Protección:** El legado es lento y frágil. Si tu app moderna le envía 1000 peticiones por segundo, el legado explotará.
*   **Objetivo:** Diseñar un patrón de **Anti-Corruption Layer (ACL)** y mecanismos de **Rate Limiting** o **Colas (Buffering)** para proteger al legado.

---

## 🛡️ La Defensa de Arquitectura

Una vez hayas modificado tu diseño, debes preparar tu defensa ante el "Comité de Arquitectura" (Stakeholders simulados).

### Estructura de la Presentación (15 mins)

1.  **El Contexto (2 mins):** Resumen de la arquitectura original y la Restricción elegida.
2.  **La Decisión (5 mins):** Muestra el diagrama del "Después". ¿Qué cambió?
    *   *"Cambiamos la base de datos SQL por DynamoDB..."*
    *   *"Introdujimos una cola RabbitMQ entre el frontend y el legacy..."*
3.  **Los Trade-offs (5 mins - LO MÁS IMPORTANTE):**
    *   Sé honesto brutalmente.
    *   *"Al pasar a Serverless, ahorramos dinero, PERO introdujimos 200ms de latencia en la primera petición."*
    *   *"Al dividir la base de datos en Híbrida, aumentamos la complejidad de mantenimiento del equipo DevOps."*
4.  **Conclusión (3 mins):** ¿Por qué esta solución es la "menos mala" dadas las circunstancias?

### Plantilla de Evaluación (Rubro)

| Criterio | Pobre | Aceptable | Excelente |
| :--- | :--- | :--- | :--- |
| **Claridad del Diagrama** | Garabatos confusos. | Diagrama legible. | Diagrama estándar (C4/UML) bien etiquetado. |
| **Manejo de Trade-offs** | Ignora las desventajas. | Menciona 1-2 desventajas obvias. | Analiza profundamente (costo vs latencia vs complejidad). |
| **Justificación Negocio** | Habla solo de tecnología. | Menciona costos/tiempo. | Conecta la tecnología con los KPIs del negocio. |
