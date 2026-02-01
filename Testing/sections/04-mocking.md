# Módulo 4: Mocking y Red (APIs Falsas)

¿Qué pasa si quieres testear el Frontend pero el Backend de cobros está caído? ¿O si quieres testear qué pasa cuando la API devuelve Error 500? No puedes romper el servidor real.
Debes mentir.

## 4.1 Conceptos (Concepts)

### Mocking (Simulación)
Es interceptar una llamada (ej: `fetch('/api/saldo')`) y devolver una respuesta falsa controlada (`{ saldo: 999999 }`).
Esto te permite testear casos extremos (servidor lento, errores, datos raros) sin depender del backend real.

### MSW (Mock Service Worker)
La mejor herramienta actual. Intercepta las peticiones **a nivel de red**. Ni tu componente ni tu navegador saben que es mentira.

> **Analogía: El Doble de Cine**
> *   En la escena peligrosa (Error 500), no lanzas al actor principal (Backend real) por la ventana. Usas un doble (Mock). La cámara (Test) graba la caída y parece real.

## 4.2 Laboratorio: Simulando la API

### Paso 1: Instalar MSW
`npm install -D msw`

### Paso 2: Definir los Handlers (`src/mocks/handlers.ts`)
```typescript
import { http, HttpResponse } from 'msw'

export const handlers = [
  // Interceptar GET /user
  http.get('https://api.bugfree.bank/user', () => {
    return HttpResponse.json({
      name: 'Elon Musk',
      balance: 1000000,
    })
  }),
]
```

### Paso 3: Configurar el Servidor de Test (`src/setupTests.ts`)
```typescript
import { setupServer } from 'msw/node'
import { handlers } from './mocks/handlers'

export const server = setupServer(...handlers)

// Arrancar antes de tests, apagar después
beforeAll(() => server.listen())
afterEach(() => server.resetHandlers())
afterAll(() => server.close())
```

### Paso 4: El Test (`src/UserProfile.test.tsx`)
```tsx
test('Muestra el saldo del usuario', async () => {
    render(<UserProfile />);
    
    // MSW intercepta el fetch y devuelve a Elon Musk inmediatamente
    
    // Esperamos a que aparezca (es asíncrono)
    const saldo = await screen.findByText(/1,000,000/);
    expect(saldo).toBeInTheDocument();
});

test('Maneja error del servidor', async () => {
    // Override para un test específico (Simulamos caída)
    server.use(
      http.get('https://api.bugfree.bank/user', () => {
        return new HttpResponse(null, { status: 500 })
      })
    )

    render(<UserProfile />);
    expect(await screen.findByText(/Error de conexión/)).toBeInTheDocument();
});
```

## 🏗️ Gestión en Producción (Production Management)

1.  **No mockear todo (Over-mocking):**
    *   Si mockeas demasiado, estás testeando tu imaginación, no la realidad.
    *   Mantén los mocks actualizados. Si la API real cambia `balance` por `saldo`, tus tests seguirán pasando (Falso Positivo) hasta que explote en prod. Usa **Contract Testing** (Pact) para evitar esto.

## 🚫 Errores Comunes (Common Errors)

1.  **Mockear `fetch` globalmente (Jest spyOn)**
    *   Antiguamente hacíamos `jest.spyOn(global, 'fetch')`. Es frágil y sucio. MSW es mucho mejor porque simula la red real, no la función.

2.  **`act()` warnings en cargas de datos**
    *   Recuerda usar `await screen.findBy...` cuando esperas datos de red. Si usas `getBy...`, fallará inmediatamente porque el dato aún no llegó.
