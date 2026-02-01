# Registro de Decisión de Arquitectura (ADR) - Plantilla

**Título:** [ADR-00X] [Título corto y descriptivo de la decisión]

---

## Estatus
* [ ] Propuesto
* [ ] Aceptado
* [ ] Deprecado / Reemplazado

## Contexto
¿Cuál es el problema que estamos intentando resolver?
*   Describe el contexto actual del sistema.
*   Menciona los **Drivers Arquitectónicos** relevantes (ej: escalabilidad, tiempo de entrega, costo).
*   Explica las restricciones (ej: presupuesto limitado, equipo inexperto en tecnología X).

> "Actualmente nos enfrentamos a..."

## Decisión
¿Qué vamos a hacer?
*   Describe la solución elegida claramente.
*   Enlaza a diagramas o documentos técnicos si es necesario.

> "Hemos decidido implementar..."

## Consecuencias
¿Qué ganamos y, más importante, qué perdemos? (Trade-offs).

*   **Positivas (Pros):**
    *   [Beneficio 1]
    *   [Beneficio 2]

*   **Negativas (Contras):**
    *   [Riesgo o Costo 1]
    *   [Complejidad añadida]

## Alternativas Consideradas
¿Qué otras opciones evaluamos y por qué las descartamos?
*   **Opción A:** [Descripción] -> Descartada porque...
*   **Opción B:** [Descripción] -> Descartada porque...

---
---

# Ejemplo: Monolito vs Microservicios para Startup "SpeedAudit"

**Título:** ADR-001 Selección de Estilo Arquitectónico Inicial

## Estatus
* [x] Aceptado

## Contexto
Estamos lanzando "SpeedAudit", una plataforma SaaS para auditorías legales automáticas.
*   **Drivers:** El "Time to Market" es crítico (necesitamos lanzar en 2 meses). El dominio del problema es complejo y aún no lo entendemos del todo.
*   **Equipo:** 3 desarrolladores Full-stack muy ágiles, pero sin experiencia en Kubernetes.
*   **Proyección:** Se espera tráfico bajo los primeros 6 meses.

## Decisión
Hemos decidido construir un **Monolito Modular**. Todo el código vivirá en un solo repositorio y se desplegará como una única unidad (Back + Front o MVC), pero internamente separaremos el código en módulos (`/facturacion`, `/auditoria`, `/usuarios`) con límites estrictos.

## Consecuencias

*   **Positivas:**
    *   **Velocidad:** Desarrollo y despliegue extremadamente rápidos (un solo pipeline).
    *   **Simplicidad:** Sin latencia de red entre servicios, sin problemas de consistencia eventual.
    *   **Refactorización:** Es fácil mover código de un módulo a otro mientras aprendemos sobre el dominio.

*   **Negativas:**
    *   **Escalado:** Si el módulo de "auditoria" consume mucha CPU, tenemos que escalar toda la aplicación.
    *   **Riesgo de Acoplamiento:** Si no somos disciplinados, el código puede convertirse en espagueti ("Big Ball of Mud").

## Alternativas Consideradas
*   **Microservicios:** Descartado. Aunque escala mejor a largo plazo, la complejidad operativa (Kubernetes, Service Mesh, Tracing) paralizaría a nuestro equipo de 3 personas y no llegaríamos al lanzamiento.
