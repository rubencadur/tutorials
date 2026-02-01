# Comenzando con el Curso: Guía de Inicio Rápido

¡Bienvenido al curso de Pensamiento Arquitectónico! Antes de diseñar tu primer sistema, configuremos tu entorno de trabajo.

## 1. Configuración del Entorno

Como arquitectos, nuestros entregables no son código compilado, sino documentos y diagramas. Necesitas un entorno optimizado para Markdown y Diagramas como Código.

### Editor Recomendado
Recomendamos encarecidamente **Visual Studio Code (VS Code)** o **Obsidian**.

### Extensiones Esenciales (para VS Code)
Para seguir este curso, instala las siguientes extensiones:

1.  **Markdown All in One:** (yzhang.markdown-all-in-one) - Para atajos de teclado y formato automático.
2.  **Mermaid Markdown Integration:** (bierner.markdown-mermaid) - **Crítico**. Permite previsualizar los diagramas Mermaid directamente en el editor.
3.  **markdownlint:** (DavidAnson.vscode-markdownlint) - Para asegurar que tu documentación siga estándares limpios.
4.  **Draw.io Integration:** (hediet.vscode-drawio) - Opcional, si prefieres dibujar diagramas manualmente dentro de VS Code.

## 2. Filosofía "Docs-as-Code" (Documentación como Código)

En este curso, tratamos la documentación de arquitectura con el mismo rigor que el software de producción.

¿Por qué usamos Git y Markdown en lugar de Microsoft Word o PDFs en SharePoint?

1.  **Versionado Real:** La arquitectura evoluciona. Queremos ver *quién* cambió una decisión y *cuándo*. `git blame` es tu amigo.
2.  **Code Review:** Una decisión de arquitectura (ADR) debe pasar por una "Pull Request". Tu equipo debe poder comentar líneas específicas antes de aprobar la decisión.
3.  **Cercanía al Código:** Si la documentación vive en el repositorio junto al código, es más probable que los desarrolladores la lean y la mantengan actualizada.

## 3. Laboratorio Cero: "Hello, Architect"

Para verificar que tu flujo de trabajo funciona, completa esta tarea sencilla.

### Instrucciones

1.  **Fork:** Haz un "Fork" de este repositorio a tu cuenta personal de GitHub/GitLab.
2.  **Clone:** Clona tu fork a tu máquina local.
3.  **Branch:** Crea una nueva rama llamada `lab0-setup`.
4.  **Edit:** Crea un archivo nuevo en la raíz llamado `students.md`.
    *   Añade tu nombre y tu rol actual (ej: "Juan Pérez - Desarrollador Backend").
    *   Escribe una breve frase sobre por qué tomaste este curso.
5.  **Commit & Push:** Guarda tus cambios y sube la rama.
6.  **Pull Request:** (Simulado) Imagina que envías estos cambios para revisión. Abre tu navegador y verifica que el archivo se ve correctamente en GitHub.

¡Si has llegado hasta aquí, estás listo para el [Módulo 1](./modules/epoca-1-descomposicion/01-drivers-architectonicos.md)!
