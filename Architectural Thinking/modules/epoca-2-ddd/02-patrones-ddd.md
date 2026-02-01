# Módulo 2: Diseño Estratégico y Patrones de Comunicación con DDD

## 1. Diseño Estratégico: Contextos Delimitados (Bounded Contexts)

En sistemas grandes, intentar crear un "Modelo Unificado de Datos" (una base de datos gigante para todo) es la receta para el fracaso.

**Domain-Driven Design (DDD)** nos enseña que el significado de una palabra cambia según el contexto.

### El Problema de la Polisemia
Imagina la palabra **"Producto"**:
*   Para **Ventas:** Tiene precio, descripción y fotos.
*   Para **Almacén:** Tiene dimensiones, peso y ubicación en estantería.
*   Para **Envíos:** Es una caja con un código de barras.

Si creamos una clase `Producto` con TODOS esos campos, terminamos con un objeto de 200 líneas que nadie entiende.

### La Solución: Bounded Contexts
Un Contexto Delimitado es una frontera lingüística y arquitectónica.
*   Dentro del Contexto "Ventas", existe `ProductoVenta`.
*   Dentro del Contexto "Almacén", existe `ProductoInventario`.
*   **Frontera Arquitectónica:** Cada contexto suele ser un microservicio o un módulo independiente con su propia base de datos.

> **Responsabilidad del Arquitecto:** Tu trabajo no es escribir las clases, sino definir **DÓNDE están las fronteras**. ¿Qué lógica pertenece a Ventas y cuál a Envíos?

## 2. Context Mapping: La Política del Sistema

Una vez dividimos el sistema, ¿cómo se relacionan las partes? Los patrones de **Context Mapping** definen la relación de poder y dependencia entre equipos.

1.  **Shared Kernel (Núcleo Compartido):** Dos equipos comparten un trozo de código (ej: librería de DTOs).
    *   *Pros:* Reutilización.
    *   *Contras:* Acoplamiento brutal. Si uno cambia la librería, rompe al otro. Evitar si es posible.

2.  **Customer-Supplier (Cliente-Proveedor):** El equipo "Abajo" (Supplier) provee al equipo de "Arriba" (Customer).
    *   Si el Supplier cambia su API sin avisar, el Customer sufre. Requiere mucha comunicación.

3.  **Anti-Corruption Layer (ACL):** El patrón más defensivo.
    *   Tu sistema "Moderno" necesita hablar con un sistema "Legado" horrible.
    *   En lugar de ensuciar tu código con los modelos del Legado, creas una capa intermedia (ACL) que traduce. Tu dominio permanece puro.

4.  **Conformist:** "No tengo poder de negociación". Adopto el modelo del proveedor tal cual (ej: usando la API de Amazon o PayPal).

## 3. Comparación: Comunicación Síncrona vs Asíncrona

Una de las decisiones más críticas entre contextos.

| Característica | Síncrona (REST / gRPC) | Asíncrona (Eventos / Message Bus) |
| :--- | :--- | :--- |
| **Comportamiento** | "Te pregunto y espero respuesta." | "Grito que algo pasó y me voy." |
| **Acoplamiento** | Alto (Temporal). Si B cae, A falla. | Bajo. Si B cae, A sigue funcionando (B procesará luego). |
| **Complejidad** | Baja. Fácil de debugear. | Alta. Requiere Broker (RabbitMQ, Kafka). Difícil de trazar. |
| **Uso Ideal** | Consultas UI directas (Query). | Procesos de negocio desacoplados (Ej: Enviar email tras registro). |

---

## 🧪 Laboratorio 2: Global Fintech Platform

### Escenario
Estás diseñando la arquitectura para "NeoGlobal", un banco digital. El sistema debe manejar:
1.  **Onboarding:** Registro de usuarios, subir DNI, validación biométrica (servicio externo).
2.  **Cuentas:** Saldo actual, historial de movimientos, cálculo de intereses.
3.  **Tarjetas:** Emisión de plásticos, bloqueo/desbloqueo, autorización de pagos en tiempo real.
4.  **Marketing:** Envío de promos si el usuario gasta mucho.

### Ejercicio
1.  **Define los Bounded Contexts:** ¿Cuántos ves? ¿Cómo los llamarías?
2.  **Context Map:**
    *   ¿Cómo se hablan "Tarjetas" y "Cuentas"? (Cuando pago con tarjeta, el saldo debe bajar). ¿Es síncrono o asíncrono?
    *   La relación con el "Validador Biométrico" (Externo), ¿qué patrón de mapa usarías?

#### Plantilla de Solución

**1. Bounded Contexts Propuestos:**
*   [Nombre Contexto]: [Responsabilidad]
*   ...

**2. Relaciones Críticas:**
*   **Tarjetas -> Cuentas:**
    *   *Tipo:* [Síncrono/Asíncrono]
    *   *Justificación:* (Piensa: ¿Puedo autorizar un pago si el servicio de Cuentas está caído?)
*   **Onboarding -> Validador Biométrico:**
    *   *Patrón:* [ACL / Conformist / etc]
    *   *Justificación:* ...
