# Solución Proyecto Final: 100% Coverage

Lograr el 100% requiere cubrir todas las ramas (`if/else`) y casos de error.

## 1. Mocks (`mocks/handlers.ts`)

```typescript
import { http, HttpResponse } from 'msw';

export const handlers = [
  http.post('https://api.bugfree.bank/credit', async ({ request }) => {
    const body = await request.json() as any;
    
    // Simulamos lógica de servidor para testear respuestas dinámicas
    if (body.monto > 1000000) {
      return HttpResponse.json({ error: 'Monto excesivo' }, { status: 400 });
    }
    
    return HttpResponse.json({ status: 'Aprobado' });
  }),
];
```

## 2. Test Completo (`CreditRequest.test.tsx`)

```tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import { CreditRequest } from './CreditRequest';
import { server } from './setupTests';
import { http, HttpResponse } from 'msw';

describe('Solicitud de Crédito', () => {
    
  test('Muestra error si ingresos insuficientes (Frontend Validation)', () => {
    render(<CreditRequest />);
    
    fireEvent.change(screen.getByLabelText(/ingresos/i), { target: { value: '500' } });
    fireEvent.change(screen.getByLabelText(/monto/i), { target: { value: '1000' } });
    fireEvent.click(screen.getByRole('button'));
    
    expect(screen.getByText(/ingresos insuficientes/i)).toBeInTheDocument();
  });

  test('Flujo Exitoso (200 OK)', async () => {
    render(<CreditRequest />);
    
    fireEvent.change(screen.getByLabelText(/ingresos/i), { target: { value: '5000' } });
    fireEvent.change(screen.getByLabelText(/monto/i), { target: { value: '10000' } });
    fireEvent.click(screen.getByRole('button'));
    
    expect(await screen.findByText("Aprobado")).toBeInTheDocument();
  });

  test('Manejo de Errores de API (400 Bad Request)', async () => {
    // Forzamos un error diferente
    server.use(
      http.post('https://api.bugfree.bank/credit', () => {
        return HttpResponse.json({ error: 'Servidor en mantenimiento' }, { status: 500 });
      })
    );

    render(<CreditRequest />);
    
    // Rellenar datos válidos para pasar validación frontend
    fireEvent.change(screen.getByLabelText(/ingresos/i), { target: { value: '5000' } });
    fireEvent.change(screen.getByLabelText(/monto/i), { target: { value: '1000' } });
    fireEvent.click(screen.getByRole('button'));
    
    expect(await screen.findByText(/Servidor en mantenimiento/i)).toBeInTheDocument();
  });
});
```
