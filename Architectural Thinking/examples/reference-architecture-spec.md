# Especificación de Arquitectura: Pasarela de Pagos Móvil "PayFast"

**Versión:** 1.0.0
**Estado:** Aprobado
**Autor:** Equipo de Arquitectura Principal

---

## 1. Resumen Ejecutivo

"PayFast" es una pasarela de pagos middleware diseñada para procesar transacciones de alto volumen desde dispositivos móviles (iOS/Android). Su objetivo principal es abstraer la complejidad de múltiples procesadores de pago (Stripe, PayPal, bancos locales) ofreciendo una API unificada a nuestras aplicaciones cliente.

**Drivers Principales:**
*   **Seguridad:** Cumplimiento estricto PCI-DSS Nivel 1.
*   **Latencia:** Procesamiento de autorización < 500ms.
*   **Disponibilidad:** 99.99% (Active-Active Multi-Region).

---

## 2. Diagrama de Contexto del Sistema (C4 Nivel 1)

El siguiente diagrama muestra a PayFast en su entorno.

```mermaid
C4Context
    title Diagrama de Contexto - Sistema PayFast

    Person(customer, "Cliente Móvil", "Usuario final con la App iOS/Android")
    System(payfast, "PayFast Gateway", "Orquesta pagos, tokenización y prevención de fraude")
    
    System_Ext(stripe, "Stripe API", "Procesador Global de Tarjetas")
    System_Ext(fraud_engine, "RiskScanner", "Motor de IA para detección de fraude")
    System_Ext(ledger, "Core Bancario", "Sistema interno de registro contable")

    Rel(customer, payfast, "Inicia pago / Ve historial", "HTTPS/JSON")
    Rel(payfast, stripe, "Autoriza cargos", "HTTPS/TLS 1.2")
    Rel(payfast, fraud_engine, "Valida riesgo de transacción", "gRPC")
    Rel(payfast, ledger, "Asienta transacción finalizada", "Kafka Topic")
```

---

## 3. Flujos de Datos Críticos

### Flujo de "Autorización de Pago"

1.  **Inicio:** App Móvil envía `POST /charges` con el Token de la tarjeta (previamente tokenizada en el cliente) y el monto.
2.  **Validación:** PayFast valida el formato y consulta al `RiskScanner` (Síncrono). Si Score < 50, se rechaza.
3.  **Enrutamiento:** PayFast decide qué proveedor usar (Stripe vs PayPal) basándose en la moneda y el país.
4.  **Ejecución:** PayFast llama a `Stripe API`.
5.  **Persistencia:** PayFast guarda el resultado en su BD operativa (DynamoDB).
6.  **Evento:** Se emite un evento `PaymentAuthorized` al bus de eventos (para el Core Bancario).
7.  **Respuesta:** Se devuelve `200 OK` al cliente.

---

## 4. Postura de Seguridad

La seguridad no es una característica, es la base del diseño.

### A. Encriptación
*   **En Tránsito:** Todo el tráfico es TLS 1.3 estricto. Se usa **Mutual TLS (mTLS)** para la comunicación con el Core Bancario.
*   **En Reposo:** Bases de datos encriptadas con llaves rotativas gestionadas por AWS KMS (Key Management Service).
*   **Datos Sensibles (PAN):** PayFast **NUNCA** toca el número de tarjeta real (PAN). Solo maneja Tokens opacos generados por el SDK del cliente. Esto reduce el alcance de PCI-DSS.

### B. Autenticación y Autorización
*   **OpenID Connect / OAuth2:** Todas las peticiones deben llevar un Bearer Token (JWT).
*   **Scopes:** El token debe tener el scope `payment:write`.
*   **API Gateway:** La validación de firma del JWT y Rate Limiting ocurre en el borde (Edge), antes de tocar los microservicios.

---

## 5. Estrategia de Observabilidad

Si no podemos verlo, no podemos arreglarlo.

### A. Trazabilidad Distribuida (Distributed Tracing)
*   **Standard:** OpenTelemetry.
*   **Propagación:** Cada petición entrante recibe un `X-Trace-ID`. Este ID se pasa a todas las llamadas downstream (Redis, SQL, Stripe, Kafka).
*   **Visualización:** Jaeger / Datadog.

### B. Métricas (Metodología RED)
Cada microservicio exporta automáticamente:
*   **Rate:** Peticiones por segundo.
*   **Errors:** Tasa de respuestas 5xx.
*   **Duration:** Histograma de latencia (p50, p95, p99).

### C. Logs Estructurados
Nada de `System.out.println`.
*   **Formato:** JSON.
*   **Campos Obligatorios:** `trace_id`, `service_name`, `level`, `user_id` (anonimizado).
*   **Centralización:** Ingesta directa a Elasticsearch / Splunk.
