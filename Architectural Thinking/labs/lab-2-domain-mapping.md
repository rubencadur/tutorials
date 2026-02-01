# Laboratorio 2: Mapeo de Dominios y Contextos Delimitados

> "Si intentas modelar todo el negocio en una sola clase 'Objeto', has fracasado antes de empezar."

En este laboratorio, practicarás el arte del **Diseño Estratégico DDD**: agrupar funcionalidades por afinidad lingüística y de negocio.

## 1. La "Sopa" de Requisitos

Te han entregado una lista desordenada de 20 funcionalidades requeridas para la nueva plataforma de E-commerce "OmniShop". A nadie le importó agruparlas.

**Tu tarea:** Analiza la lista.

1.  Calcular impuestos locales.
2.  Actualizar stock de inventario.
3.  Enviar email de "Contraseña Olvidada".
4.  Procesar reembolso de dinero.
5.  Añadir ítem al carrito de compras.
6.  Generar etiqueta de envío (PDF).
7.  Validar tarjeta de crédito.
8.  Recomendar "Productos similares" (Machine Learning).
9.  Rastrear estado de entrega del paquete.
10. Registrar nuevo usuario.
11. Aplicar código de descuento al total.
12. Verificar capacidad física del almacén.
13. Enviar confirmación de pedido.
14. Gestionar solicitud de devolución (RMA).
15. Actualizar foto de perfil del usuario.
16. Calcular peso volumétrico del paquete.
17. Marcar transacción como "Fraudulenta".
18. Crear ficha de producto para el catálogo.
19. Archivar pedidos de más de 5 años.
20. Notificar al proveedor de stock bajo.

## 2. El Giro de la Trama (The Twist) 🌪️

Durante las entrevistas, descubres un conflicto grave de definiciones:

*   El equipo de **Inventario** define un "Producto" por su SKU y Cantidad. No les importa el color ni la foto.
*   El equipo de **Envíos (Logística)** define un "Producto" por sus Dimensiones (Alto/Ancho/Largo), Peso y Fragilidad. Les da igual el precio o el nombre comercial.

Si intentas hacer una sola clase `Producto` que satisfaga a ambos, tendrás un objeto gigante y acoplado.

## 3. Tu Misión

### Parte A: Agrupación (Bounded Contexts)
Agrupa las 20 funciones en **3 o 4 Contextos Delimitados** lógicos (ej: "Ventas", "Logística", etc.).
*   *Pregunta:* ¿Dónde pones "Calcular impuestos"? ¿En Pagos o en Pedidos? Justifica tu decisión.

### Parte B: El Mapa de Contexto (Context Map)
Dibuja cómo se relacionan estos contextos.
*   Usa el patrón **Upstream (U) / Downstream (D)**.
*   ¿Quién depende de quién? Si "Catálogo" cambia, ¿afecta a "Envíos"?

#### Plantilla Mermaid.js (Entregable)

Copia y completa este bloque en tu solución:

```mermaid
graph TD
    subgraph Contexto_Ventas
        A[Carrito]
        B[Catalogo]
    end

    subgraph Contexto_Logistica
        C[Envios]
        D[Almacen]
    end

    %% Relaciones (Define quién es Upstream/Downstream)
    %% El texto en la flecha define el tipo de relación (Customer-Supplier, ACL, etc)
    Contexto_Ventas -->|Customer-Supplier| Contexto_Logistica
```

### Criterios de Éxito
1.  No hay "cajón de sastre" (un contexto llamado "Utils" o "Varios" está prohibido).
2.  Has resuelto el conflicto de definición de "Producto" separándolo en contextos distintos.
3.  El diagrama muestra claramente la dirección de la dependencia.
