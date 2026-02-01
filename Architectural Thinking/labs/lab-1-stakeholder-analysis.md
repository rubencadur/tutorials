# Laboratorio 1: Análisis de Stakeholders y Matriz de Priorización

> "El trabajo del arquitecto no es hacer felices a todos. Eso es imposible. El trabajo es decidir a quién vas a decepcionar menos."

En este laboratorio, practicarás la habilidad política más importante: la **Negociación de Drivers**.

## 1. El Escenario

Has sido contratado para diseñar la nueva plataforma de **"StreamFlix"**, un competidor de streaming de video de bajo costo. Te reúnes con los tres directivos principales. Cada uno tiene una agenda diferente.

### Transcripción de la Reunión

**CTO (Director Técnico):**
> "Mira, la infraestructura actual es basura. Código espagueti PHP de hace 10 años. Quiero que el nuevo sistema sea impecable. Quiero Microservicios en Go, quiero Kubernetes, quiero cobertura de tests al 100% y cero deuda técnica. Si no es perfecto técnicamente, mis ingenieros se irán."

**CFO (Director Financiero):**
> "Suena muy caro, CTO. Los inversores están nerviosos. Tenemos presupuesto cero para servidores inactivos. Si nadie está viendo una película a las 4 de la mañana, no quiero pagar un céntimo en AWS. Necesito que el costo operativo sea lo más bajo posible, o cerramos en 6 meses."

**PM (Product Manager):**
> "Dejen de pelear por servidores. La competencia lanza 'Social Watching' la semana que viene. Necesitamos lanzar nuestra versión Mínima Viable (MVP) en 4 semanas. Me da igual si el código es feo o si es caro. Si no salimos en un mes, perdemos el mercado."

---

## 2. El Conflicto

Si intentas complacer a todos, fracasarás:
*   Si haces una arquitectura "Perfecta/Microservicios" (CTO), tardarás 6 meses (El PM te odia).
*   Si lanzas en 4 semanas "Rápido y Sucio" (PM), generarás deuda técnica inmediata (El CTO te odia) y probablemente será ineficiente en costos (El CFO te odia).

## 3. Tu Tarea

Debes tomar el control de la arquitectura.

### Paso 1: Extracción de Drivers
Identifica qué atributos de calidad pide cada uno (ej: Mantenibilidad, Costo, Time-to-Market).

### Paso 2: Selección de los "Top 3"
Solo puedes optimizar la arquitectura para **TRES** drivers principales. El resto serán sacrificados.

### Paso 3: La Matriz de Priorización (Entregable)

Rellena la siguiente tabla para justificar tu decisión final.

| Driver (Atributo) | ¿Seleccionado? (SI/NO) | Justificación para el Stakeholder |
| :--- | :--- | :--- |
| **Time-to-Market** (PM) | **SÍ** | "PM, vamos a lanzar en 4 semanas usando... (Explica la técnica, ej: Monolito o Serverless). CTO, aceptaremos deuda técnica temporalmente." |
| **Eficiencia de Costos** (CFO) | **SÍ** | "CFO, usaremos Serverless para pagar 0 cuando no haya tráfico. CTO, esto simplifica la operación." |
| **Mantenibilidad/Pureza** (CTO)| **NO** | "CTO, lo siento. Para cumplir con el plazo del PM y el costo del CFO, no podemos hacer microservicios perfectos ahora. Refactorizaremos en la Fase 2." |

*(Nota: El ejemplo de la tabla es solo una posibilidad. Tú decides tu estrategia).*

---

### Pregunta de Reflexión
¿Cómo le explicarías al stakeholder "perdedor" que su petición ha sido denegada sin que se enfade? Escribe un breve párrafo (el "Pitch de Venta").
