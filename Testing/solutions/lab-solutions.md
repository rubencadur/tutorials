# Soluciones de Laboratorios: Testing

Aquí tienes el código de referencia para los ejercicios de cada módulo.

---

## Módulo 1: Unit Test (`finance.test.ts`)

```typescript
import { expect, test, describe } from 'vitest';
import { calcularInteres } from './finance';

describe('Finanzas', () => {
    test('Calcula interes simple', () => {
        expect(calcularInteres(200, 5)).toBe(10);
    });

    test('Maneja decimales', () => {
        expect(calcularInteres(10.50, 50)).toBeCloseTo(5.25);
    });
});
```

---

## Módulo 2: Integration (`TransferForm.test.tsx`)

```tsx
test('Reset del formulario', async () => {
    render(<TransferForm />);
    const btn = screen.getByRole('button');
    fireEvent.click(btn);
    // Verificamos estado posterior
    expect(await screen.findByText('¡Enviado!')).toBeVisible();
});
```

---

## Módulo 3: E2E (`login.spec.ts`)

```typescript
// tests/login.spec.ts
import { test, expect } from '@playwright/test';

test('Login fallido muestra error', async ({ page }) => {
  await page.goto('http://localhost:5173');
  await page.getByLabel('Usuario').fill('hacker');
  await page.getByLabel('Contraseña').fill('mal');
  await page.getByRole('button', { name: 'Entrar' }).click();
  
  await expect(page.getByText('Credenciales inválidas')).toBeVisible();
});
```
