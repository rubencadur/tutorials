# Módulo 1: De Requisitos Funcionales a Drivers Arquitectónicos

## 1. La Fundación: ¿Por qué hablamos de Drivers?

Como desarrolladores, estamos entrenados para centrarnos en los **Requisitos Funcionales (Functional Requirements)**: "El sistema debe permitir al usuario registrarse", "El sistema debe calcular el impuesto de la cesta".

Sin embargo, **la arquitectura no se define por lo que el sistema *hace*, sino por *cómo* debe comportarse mientras lo hace.**

Imagina que te piden diseñar un "sistema de transporte".
- Si es para transportar a 2 personas rápido por la ciudad -> Un Ferrari.
- Si es para transportar a 50 personas por la ciudad -> Un Autobús.
- Si es para transportar a 2 personas a través del océano -> Un Barco.

La funcionalidad es la misma ("transportar X a Y"), pero los **Drivers Arquitectónicos** (capacidad, medio, velocidad) cambian completamente la estructura del sistema.

## 2. Teoría: Atributos de Calidad (Las '-ilities')

Los requisitos no funcionales a menudo se denominan "Atributos de Calidad" o "ilities" (en inglés). Estos son los verdaderos moldeadores de la arquitectura.

### Los 3 Pilares Comunes:

1.  **Disponibilidad (Availability):** ¿El sistema está operativo cuando el usuario lo necesita?
    *   *Métrica:* 99.9% de uptime (aprox. 8 horas de caída al año) vs 99.999% (5 minutos al año).
    *   *Impacto:* Redundancia, Failover automático.

2.  **Escalabilidad (Scalability):** ¿Puede el sistema manejar un aumento de carga sin degradar el rendimiento?
    *   *Escalado Vertical:* Más RAM/CPU a la máquina.
    *   *Escalado Horizontal:* Más máquinas (requiere diseño stateless).

3.  **Mantenibilidad (Maintainability):** ¿Cuánto cuesta arreglar un bug o añadir una feature?
    *   *Impacto:* Código limpio, pruebas automatizadas, bajo acoplamiento.

### Otros Drivers Clave:
-   **Seguridad:** Confidencialidad e integridad.
-   **Interoperabilidad:** Capacidad de hablar con otros sistemas.
-   **Observabilidad:** Capacidad de entender el estado interno del sistema.

## 3. Mapeo de Drivers: Del Negocio a la Tecnología

El arquitecto actúa como traductor. Debes escuchar las **Restricciones de Negocio (Business Constraints)** y convertirlas en **Drivers Técnicos**.

| Lo que dice el Negocio | Traducción al Driver Arquitectónico | Decisión Técnica Potencial |
| :--- | :--- | :--- |
| "No podemos permitirnos perder ni un solo pedido si se va la luz." | **Consistencia de Datos / Durabilidad** | Acid Transactions, Write-Ahead Logs. |
| "Esperamos pasar de 1,000 a 1M de usuarios en el Black Friday." | **Escalabilidad (Elasticidad)** | Serverless, Kubernetes HPA, Caching agresivo. |
| "Tenemos que cumplir con la regulación GDPR europea." | **Seguridad / Compliance** | Encriptación en reposo, particionado regional de datos. |
| "El equipo de desarrollo rota mucho y hay juniors." | **Mantenibilidad / Simplicidad** | Estándares estrictos, linting, monolito modular (evitar microservicios complejos). |

---

## 🧪 Laboratorio 1: El Caso "HealthLink"

### Escenario
Eres el arquitecto consultor para "HealthLink", una startup que quiere revolucionar la telemedicina en áreas rurales. A continuación, se presenta la transcripción de tu primera entrevista con la Dra. Elena, la CEO.

### Transcripción de la Entrevista

> **Tú:** Gracias por recibirme, Dra. Elena. Hábleme de la visión de HealthLink.
>
> **Elena:** Queremos que cualquier persona, incluso en pueblos remotos con poca cobertura, pueda tener una consulta médica básica.
>
> **Tú:** ¿Cómo funcionaría esa consulta?
>
> **Elena:** El paciente usa nuestra app. Si tienen internet, hacen videollamada. Pero lo crítico es que, si la conexión se corta o es muy lenta, puedan seguir chateando y enviando fotos de sus síntomas sin perder nada. A veces la red va y viene cada 10 segundos.
>
> **Tú:** Entiendo. ¿Qué pasa con los datos médicos?
>
> **Elena:** Eso es sagrado. Leyes internacionales. Si se filtra el historial de un paciente, nos cierran la empresa mañana. Nadie sin autorización explícita puede ver nada.
>
> **Tú:** ¿Esperan muchos usuarios al principio?
>
> **Elena:** Empezamos piloto en dos semanas con solo 50 doctores. Pero hemos firmado un convenio con el gobierno. Si el piloto sale bien, en 6 meses tendremos que soportar a 2 millones de ciudadanos entrando de golpe para la campaña de vacunación. Y no tenemos presupuesto para tener servidores gigantes parados esperando a que eso pase.

### Ejercicio

Basándote en la entrevista, identifica los **Top 3 Drivers Arquitectónicos** para HealthLink.
1.  Nombra el atributo de calidad.
2.  Cita la frase de la entrevista que lo justifica.
3.  Propone una implicación técnica de alto nivel.

#### Plantilla de Respuesta (Para el alumno)

| Driver (Atributo) | Justificación (Cita) | Implicación Técnica |
| :--- | :--- | :--- |
| 1. ______________ | "..." | ... |
| 2. ______________ | "..." | ... |
| 3. ______________ | "..." | ... |

*(Pista: Piensa en la conectividad intermitente, la regulación legal y el pico de tráfico futuro).*
