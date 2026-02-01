# Módulo 0: Gobernanza y Estándares de Arquitectura

> *"La documentación es como la pizza: incluso cuando es mala, es mejor que nada. Pero la documentación excelente nutre al equipo durante años."*

Antes de empezar a diseñar, debemos establecer **CÓMO** vamos a comunicar nuestras decisiones. Este módulo es la "Fuente de la Verdad" (Source of Truth) para todos los artefactos que produzcas durante el curso.

## 1. Estándares de Documentación

Un arquitecto que no escribe, no es un arquitecto. Es un consultor de opinión.

### La Regla del "Por qué"
Toda pieza de documentación debe responder primero al **Por qué** (Contexto), luego al **Qué** (Decisión) y finalmente al **Cómo** (Implementación).

### ADRs (Registros de Decisión de Arquitectura)
Usarás los ADRs para registrar cualquier decisión que sea difícil de revertir.
*   **Cuándo escribir uno:** Al elegir una base de datos, un framework, un patrón de comunicación o una estrategia de nube.
*   **Formato:** Usar la plantilla en `/templates/ADR-template.md`.
*   **Inmutabilidad:** Una vez un ADR es "Aceptado", no se edita. Si la decisión cambia en el futuro, se crea un *nuevo* ADR que "reemplaza" al anterior.

## 2. Guías de Diagramación (El Modelo C4)

Olvídate de los diagramas de "cajas y flechas" sin significado. En este curso usamos el **Modelo C4** para visualizar la arquitectura a diferentes niveles de zoom (`Mapas`, no `Planos`).

### Nivel 1: Contexto del Sistema (System Context)
*   **Audiencia:** Negocio, Clientes, Managers.
*   **Qué muestra:** Tu Sistema (caja central) rodeado de los Usuarios y Sistemas Externos con los que interactúa.
*   **Detalle:** "Caja Negra". No muestra bases de datos ni servicios internos.

### Nivel 2: Contenedores (Containers)
*   **Audiencia:** Arquitectos, Tech Leads.
*   **Qué muestra:** Las aplicaciones ejecutables y almacenes de datos (Ej: "Aplicación Web", "API Móvil", "Base de Datos SQL").
*   **Detalle:** Tecnologías y protocolos (Ej: "Spring Boot", "HTTPS/JSON").

### Nivel 3: Componentes (Components)
*   **Audiencia:** Desarrolladores.
*   **Qué muestra:** La estructura interna de un Contenedor (Ej: Controllers, Repositories).
*   **Detalle:** Lógica importante. *(No solemos llegar aquí en diagramas de alto nivel)*.

### Reglas de Oro de Diagramación
1.  **Leyenda:** Todo diagrama debe tener una leyenda explicando qué significan las formas y colores.
2.  **Dirección:** Las flechas indican flujo de dependencia o datos. Etiqueta siempre las flechas (Ej: "Envía pagos", "Lee perfil").

## 3. El Checklist del Arquitecto (The Architect's Checklist)

Antes de dar un diseño por "terminado", debes someterlo a este interrogatorio:

1.  **¿Es Observable?** Si esto falla a las 3 AM, ¿cómo sabremos qué pasó sin entrar al servidor?
2.  **¿Cómo hacemos Rollback?** Si el despliegue rompe todo, ¿podemos volver atrás en menos de 5 minutos?
3.  **¿Dónde guarda el Estado?** ¿Qué pasa si reinicio todos los servidores ahora mismo? ¿Se pierden datos?
4.  **¿Es Seguro por Defecto?** ¿Los secretos están en el código? ¿El tráfico interno está cifrado?
5.  **¿Cuánto Cuesta?** ¿Si tenemos éxito y vienen 1 millón de usuarios, nos arruinamos?

---

## 🧪 Laboratorio 0: Refactorización de Diagramas

### Escenario
El "Arquitecto Senior" anterior te dejó este diagrama en una servilleta antes de irse de la empresa. Nadie lo entiende.

> *[Imagine un diagrama horrible con una nube que dice "Internet", una caja que dice "Server", un cilindro que dice "Datos" y flechas sin etiquetas cruzándose por todos lados]*

### Tu Tarea
La realidad del sistema es:
*   Es una Tienda de Libros Online.
*   Los usuarios (Lectores) compran libros.
*   Usa un sistema externo de envíos (FedEx).
*   Usa una pasarela de pagos externa (Stripe).
*   Envía emails de confirmación mediante otro sistema (SendGrid).

**Objetivo:**
Dibuja un diagrama **C4 de Nivel 1 (Contexto del Sistema)** limpio y profesional.
1.  Coloca el "Sistema de Tienda de Libros" en el centro.
2.  Identifica al Actor Principal (Usuario).
3.  Identifica los 3 Sistemas Externos.
4.  Dibuja las flechas con etiquetas que describan la acción (ej: "Autoriza pagos usando").

*Herramientas sugeridas: Draw.io, Excalidraw, o lápiz y papel.*
