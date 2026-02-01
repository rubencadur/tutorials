# Estrategia de Modernización: De Monolito a Microservicios (Patrón Strangler Fig)

**Sistema Objetivo:** "LegacyCRM" (Aplicación .NET 4.5 de hace 15 años).
**Patrón:** Strangler Fig (Higuera Estranguladora).

---

## 1. El Estado Inicial ("El Infierno")

"LegacyCRM" es el núcleo operativo de la empresa. Gestiona Clientes, Facturación y Soporte.

### Puntos de Dolor (Pain Points)
1.  **Ciclo de Despliegue Lento:** Desplegar un cambio en una línea de código requiere recompilar toda la solución, pasar 4 horas de tests manuales y detener el servicio durante la noche. Resultado: 1 despliegue al mes.
2.  **Tecnología Obsoleta:** Atado a Windows Server 2008 y IIS. Imposible de ejecutar en contenedores Linux modernos.
3.  **Escalado Bloqueado:** En Black Friday, el módulo de "Facturación" consume toda la CPU y tumba también al módulo de "Soporte", dejando a los agentes sin sistema.
4.  **Miedo:** Nadie entiende el módulo de "Precios". El desarrollador original se jubiló hace 5 años.

### Diagrama Inicial

```mermaid
graph TD
    User(Usuario)
    LB[Load Balancer F5]
    Monolith[LegacyCRM .NET <br/>(IIS Monolito)]
    DB[(SQL Server Gigante)]

    User --> LB
    LB --> Monolith
    Monolith --> DB
```

---

## 2. La Estrategia en Fases (Strangler Fig)

En lugar de reescribir todo desde cero (Big Bang), vamos a rodear el sistema antiguo con el nuevo, reemplazando funcionalidad pieza a pieza hasta que el antiguo muera.

### Fase 1: La Intercepción (El Proxy)
**Objetivo:** Introducir una capa de control sin cambiar la lógica de negocio.
**Acción:** Colocamos un API Gateway moderno delante del monolito. Inicialmente, redirige el 100% del tráfico al legado.

```mermaid
graph TD
    User(Usuario)
    Proxy[API Gateway Moderno <br/>(NGINX / Kong)]
    Monolith[LegacyCRM .NET]
    DB[(SQL Server)]

    User --> Proxy
    Proxy -->|100% Tráfico| Monolith
    Monolith --> DB
```

### Fase 2: Estrangulando "Facturación"
**Objetivo:** Mover el dominio más crítico y problemático a Microservicios.
**Acción:**
1.  Construimos el microservicio de "Facturación" en .NET Core / Linux.
2.  Duplicamos los datos necesarios usando CDC (Change Data Capture) del SQL Server antiguo al nuevo DB de Facturación.
3.  Configuramos el Gateway para enviar las peticiones que empiezan por `/api/billing` al nuevo servicio. El resto sigue yendo al monolito.

```mermaid
graph TD
    User(Usuario)
    Proxy[API Gateway]
    
    subgraph Legacy
        Monolith[LegacyCRM]
        DB_Old[(SQL Server)]
    end
    
    subgraph Moderno
        Micro_Bill[Ms-Facturación .NET 8]
        DB_New[(PostgreSQL)]
    end

    User --> Proxy
    Proxy -->|/api/customers...| Monolith
    Proxy -->|/api/billing...| Micro_Bill
    
    Monolith --> DB_Old
    Micro_Bill --> DB_New
```

### Fase 3: La Muerte del Monolito
**Objetivo:** Repetir la fase 2 para "Clientes" y "Soporte".
**Acción:** Una vez que toda la funcionalidad ha sido migrada, el monolito deja de recibir tráfico. Se puede apagar el servidor IIS con seguridad.

---

## 3. Lecciones Aprendidas (Lo que salió mal)

La teoría suena fácil, pero la realidad es dura.

### 💣 Trampa 1: Integración por Base de Datos
*   **Error:** Al principio, conectamos el nuevo Microservicio directamente a la base de datos SQL Server antigua "para ir más rápido".
*   **Consecuencia:** El monolito cambió una columna en la tabla `Invoices` y rompió el microservicio nuevo.
*   **Lección:** **Nunca compartas bases de datos.** Los microservicios deben tener su propio almacenamiento. Usa sincronización de datos si es necesario.

### 💣 Trampa 2: Latencia del "Ping Pong"
*   **Error:** El microservicio de Facturación necesitaba datos del cliente. Hacía una llamada HTTP al Monolito por cada factura.
*   **Consecuencia:** Generar una lista de 100 facturas disparaba 100 llamadas al monolito. La página pasó de cargar en 2s a 10s.
*   **Lección:** Evita llamadas síncronas entre legado y moderno. Cachea datos o usa eventos para tener los datos necesarios cerca.

### 💣 Trampa 3: "Ya que estamos..." (Scope Creep)
*   **Error:** Al migrar, el negocio pidió "aprovechar para añadir nuevas funcionalidades".
*   **Consecuencia:** La migración se retrasó 6 meses.
*   **Lección:** **Migración ≠ Nueva Funcionalidad.** Primero migra el comportamiento existente (Feature Parity) y estabiliza. Luego innova.
