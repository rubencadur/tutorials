# Módulo 1: Fundamentos y Unit Testing

## 1.1 Conceptos (Concepts)

### La Pirámide de Testing
1.  **Unit Tests (Base):** Pruebas de funciones aisladas. Rápidas (milisegundos). Baratas.
2.  **Integration Tests (Centro):** Pruebas de varios componentes interactuando.
3.  **E2E Tests (Punta):** Pruebas del sistema completo. Lentas (segundos/minutos). Caras de mantener.

### Unit Testing
Es aislar una pieza de lógica (función `sumar(a, b)`) y asegurar que `sumar(2, 2)` devuelve `4`. Sin interfaz gráfica, sin base de datos. Solo matemáticas y lógica.

> **Analogía: El Mecánico de Motores**
> *   **Unit Test:** Sacas el pistón del motor y lo mides con un micrómetro. ¿Cumple la tolerancia? No te importa si el coche arranca, solo si *esa pieza* es perfecta.

## 1.2 Laboratorio: La Calculadora de Intereses

Vamos a crear la lógica de préstamos de BugFree Bank.

### Paso 1: Setup del Proyecto
En tu terminal:
```bash
npm create vite@latest bugfree-bank -- --template react-ts
cd bugfree-bank
npm install
npm install -D vitest
```

Añade esto a `package.json` -> `scripts`:
`"test": "vitest"`

### Paso 2: La Lógica (`src/finance.ts`)
```typescript
export function calcularInteres(monto: number, tasa: number): number {
    if (monto < 0) throw new Error("El monto no puede ser negativo");
    return monto * (tasa / 100);
}
```

### Paso 3: El Test (`src/finance.test.ts`)
```typescript
import { expect, test, describe } from 'vitest';
import { calcularInteres } from './finance';

describe('Módulo Financiero', () => {
    test('Calcula el 10% de 100 correctamente', () => {
        // Arrange (Preparar)
        const monto = 100;
        const tasa = 10;
        
        // Act (Ejecutar)
        const resultado = calcularInteres(monto, tasa);
        
        // Assert (Verificar)
        expect(resultado).toBe(10);
    });

    test('Lanza error si el monto es negativo', () => {
        expect(() => calcularInteres(-50, 10)).toThrow(/negativo/);
    });
});
```

### Paso 4: Ejecutar
`npm test`.
¡Verás veredicto verde! 🟢

## 🏗️ Gestión en Producción (Production Management)

1.  **CI Gate:**
    *   Configura tu pipeline (GitHub Actions) para que ejecute `npm test` en cada Pull Request. Si falla, **bloquea el Merge**. No dejes entrar código roto a `main`.
2.  **Coverage Reports:**
    *   Usa `vitest run --coverage`. Intenta mantener un umbral (ej: 80%), pero no te obsesiones. El 100% de coverage no garantiza 0 bugs, solo que ejecutaste todas las líneas.

## 🚫 Errores Comunes (Common Errors)

1.  **Falsos Positivos**
    *   Un test que pasa siempre, incluso si rompes el código.
    *   **Causa:** No poner ningún `expect` o testear código asíncrono sin `await`.
    
2.  **Testear trivialidades**
    *   `test('true is true', () => expect(true).toBe(true))`.
    *   No pierdas tiempo testeando constantes o librerías de terceros (React ya está testeado, testea *tu* uso de React).
