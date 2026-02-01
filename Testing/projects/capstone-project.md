# 🏆 Proyecto Final (Capstone): "The 100% Coverage Challenge"

BugFree Bank lanza "Crédito Flash". Es un formulario crítico.
Si fallamos aquí, o perdemos dinero o nos demanda el regulador.

## Requisitos del Desafío

### La Feature
Componente `CreditRequest.tsx`:
1.  Pide **Ingresos Mensuales** (input number).
2.  Pide **Monto Solicitado** (input number).
3.  Al enviar:
    *   Si (Monto > Ingresos * 3) -> Muestra error: "Riesgo alto".
    *   Si (Ingresos < 1000) -> Muestra error: "Ingresos insuficientes".
    *   Si todo OK -> Llama a `POST /api/credit`.
        *   Si API responde 200 -> Muestra "Aprobado".
        *   Si API responde 400 -> Muestra mensaje del servidor.

### El Reto
Debes escribir los tests **ANTES** o **DURANTE** el código (TDD).
1.  **Unit Tests:** Para la lógica de validación (función pura).
2.  **Integration Tests:** Para el formulario y los mensajes de error visuales.
3.  **MSW:** Para simular el éxito (200) y el rechazo del backend (400).
4.  **Coverage:** Ejecuta `npx vitest run --coverage`. Debes obtener **100%** en todas las métricas (Lines, Functions, Branches).

## Entregables
1.  Archivo `CreditRequest.test.tsx` completo.
2.  Archivo `handlers.ts` con los mocks.
3.  Screenshot del reporte de Coverage al 100%.

---
¿Atascado? Las soluciones están en `../solutions/capstone-solution.md`.
