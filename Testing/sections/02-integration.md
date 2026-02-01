# Módulo 2: Integration Testing (Componentes)

El usuario no llama a funciones JS, hace clic en botones. Necesitamos testear el Componente.

## 2.1 Conceptos (Concepts)

### React Testing Library (RTL)
Es el estándar de la industria. Su filosofía: **"Testea tu software como lo usa el usuario"**.
*   NO busques por ID (`#btn-submit`) o clase CSS. El usuario no ve IDs.
*   SÍ busca por texto (`getByText('Enviar')`) o rol (`getByRole('button')`).

> **Analogía: El Cliente Misterioso**
> *   Un inspector de calidad va al banco. No mira si el empleado tiene el ID de empleado 456 en su base de datos. Mira si tiene una placa que dice "Cajero" y si le atiende bien.

## 2.2 Laboratorio: Formulario de Transferencia

### Paso 1: Instalar Herramientas de DOM
`npm install -D @testing-library/react @testing-library/jest-dom jsdom`

Configura `vite.config.ts`:
```typescript
test: {
    environment: 'jsdom',
    setupFiles: './src/setupTests.ts',
}
```
Y crea `src/setupTests.ts`: `import '@testing-library/jest-dom';`

### Paso 2: El Componente (`src/TransferForm.tsx`)
```tsx
import { useState } from 'react';

export function TransferForm() {
    const [sent, setSent] = useState(false);

    return (
        <div>
            <h1>Transferencia</h1>
            {sent ? <p>¡Enviado!</p> : (
                <button onClick={() => setSent(true)}>
                    Confirmar Envío
                </button>
            )}
        </div>
    );
}
```

### Paso 3: El Test (`src/TransferForm.test.tsx`)
```tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { TransferForm } from './TransferForm';
import { test, expect } from 'vitest';

test('Muestra mensaje de éxito al hacer clic', () => {
    // 1. Renderiza el componente en el DOM falso
    render(<TransferForm />);
    
    // 2. Busca el botón (Como lo haría un usuario ciego con lector de pantalla)
    const boton = screen.getByRole('button', { name: /confirmar envío/i });
    
    // 3. Interactúa
    fireEvent.click(boton);
    
    // 4. Verifica el cambio visual
    expect(screen.getByText('¡Enviado!')).toBeInTheDocument();
    
    // 5. Verifica que el botón desapareció
    expect(screen.queryByRole('button')).not.toBeInTheDocument();
});
```

## 🏗️ Gestión en Producción (Production Management)

1.  **Accesibilidad (a11y):**
    *   Al usar `getByRole`, estás testeando implícitamente que tu web es accesible. Si no puedes seleccionar tu botón con `getByRole`, es que un usuario ciego tampoco puede usarlo. ¡Arrélgalo!
2.  **Snapshot Testing (Cuidado):**
    *   Los Snapshots (`expect(component).toMatchSnapshot()`) guardan el HTML entero. Son frágiles. Si cambias un margen, el test falla. Úsalos poco.

## 🚫 Errores Comunes (Common Errors)

1.  **Usar `getBy` para cosas que no existen**
    *   Si esperas que algo NO esté, `getBy` lanza error y falla el test antes de llegar al `expect`.
    *   **Solución:** Usa `queryBy` para comprobar ausencias (`expect(screen.queryByText('Error')).toBeNull()`).

2.  **`act()` warnings**
    *   React se queja de actualizaciones de estado fuera de `act()`.
    *   **Solución:** RTL suele manejar esto, pero si usas `useEffect` asíncronos, necesaitas `waitFor` o `findBy` en tus tests.
