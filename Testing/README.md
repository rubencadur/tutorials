# Curso Práctico de Frontend Testing: Calidad Automatizada

En este curso aprenderás a dormir tranquilo por la noche sabiendo que tu código no romperá producción.

## 🧪 El Escenario: "BugFree Bank"
Eres el QA Lead de **"BugFree Bank"**, una fintech donde un error decimal puede costar millones.
Actualmente, el proceso de test es "F5 y cruzar los dedos".
*   El miedo a refactorizar paraliza al equipo.
*   Los bugs de regresión (cosas que funcionaban y ahora no) son constantes.

**Tu Misión:** Implementar la Pirámide de Testing completa en la aplicación web del banco.
Usaremos **React** (Vite) + **Vitest** (Unit) + **Testing Library** (Integration) + **Playwright** (E2E).

---

## 📋 Índice del Curso

1.  **[Módulo 1: Fundamentos y Unit Testing](./sections/01-introduction.md)**
    *   *Misión:* Crear la calculadora de intereses y asegurar su lógica matemática pura.
2.  **[Módulo 2: Integration Testing (Componentes)](./sections/02-integration.md)**
    *   *Misión:* Verificar que el botón de "Transferir" realmente muestra el formulario correcto.
3.  **[Módulo 3: End-to-End (E2E) con Playwright](./sections/03-e2e.md)**
    *   *Misión:* Simular un usuario real logueándose y transfiriendo dinero en un navegador real.
4.  **[Módulo 4: Mocking y Red (APIs Falsas)](./sections/04-mocking.md)**
    *   *Misión:* Testear el frontend incluso cuando el backend está caído.

---

## 🏆 Proyecto Final (Capstone)
El banco lanza "Créditos Instantáneos". Una feature crítica con validaciones complejas y llamadas a API.
Debes cubrirla con tests al 100% (Coverage) usando TDD (Test Driven Development).
👉 **[Ver el Desafío Final: "The 100% Coverage Challenge"](./projects/capstone-project.md)**

---

## 🛠️ Prerrequisitos

*   **Node.js** v18+ instalado.
*   **VS Code**.
*   Conocimientos básicos de JavaScript/React.

---

## 💡 Metodología (Project-Based Learning)
*   En el Módulo 1, testeamos funciones (Lógica).
*   En el Módulo 2, testeamos UI (DOM).
*   En el Módulo 3, testeamos Flujos (Navegador).
*   En el Módulo 4, simulamos el mundo exterior (Mocks).

¡A romper cosas! Ve al [Módulo 1](./sections/01-introduction.md).
