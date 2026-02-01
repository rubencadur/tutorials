# Módulo 2: Ramas y Fusiones (Branches & Merges)

El equipo crece. Si todos tocan `index.html` a la vez en la misma línea temporal, el caos está servido.

## 2.1 Conceptos (Concepts)

### Ramas (Branches)
Una rama es simplemente un puntero móvil a un commit.
La rama por defecto es `main` (o `master`). Crear una rama es crear un universo paralelo donde puedes romper cosas sin afectar al universo principal.

### Fusión (Merge)
Es unir dos universos.
*   **Fast-Forward:** Si nadie tocó `main` mientras tú trabajabas, Git solo mueve el puntero hacia adelante. Fácil.
*   **3-Way Merge:** Si `main` avanzó y tú también, Git crea un nuevo "Commit de Fusión" que une ambas historias.

> **Analogía: La Autopista**
> *   **Main:** Es el carril central rápido.
> *   **Feature Branch:** Tienes una idea. Te sales por una vía de servicio. Trabajas en tu coche (código).
> *   **Merge:** Te reincorporas al tráfico principal. Si no viene nadie, entras suave (Fast-Forward). Si hay tráfico, tienes que meterte con cuidado (Merge Commit) para no chocar (Conflicto).

## 2.2 Laboratorio: La Nueva Funcionalidad "Contacto"

### Paso 1: Crear Rama
Queremos añadir una página de contacto.
```bash
git checkout -b feature/contacto
# Esto crea la rama y te mueve a ella
```

### Paso 2: Trabajar en la Rama
Crea `contacto.html`:
```html
<form>Email:</form>
```
`git add .` y `git commit -m "feat: añadir formulario contacto"`

### Paso 3: Simular avance en Main (El Conflicto)
Mientras tú hacías eso, otro desarrollador (tú mismo con doble personalidad) tocó `index.html` en main.

Vuelve a main:
```bash
git checkout main
```
Edita `index.html`. Cambia "Bienvenido" por "Hola Mundo".
`git add .` y `git commit -m "chore: cambiar saludo"`

### Paso 4: Fusionar (Merge)
Ahora queremos traer tu trabajo de contacto a main.
```bash
git merge feature/contacto
```
Git abrirá un editor para el mensaje del Merge Commit. Guárdalo y cierra.
¡Listo! Ahora tienes ambos cambios.
(Nota: Como tocamos archivos diferentes, no hubo conflicto de código, solo fusión de historias).

## 🏗️ Gestión en Producción (Production Management)

1.  **Git Flow / GitHub Flow:**
    *   Nunca trabajes directo en `main`. Protege la rama (`Branch Protection Rules` en GitHub).
    *   Todo cambio debe venir de una rama secundaria vía **Pull Request (PR)**, revisada por un compañero.
2.  **Borrar Ramas:**
    *   Una vez fusionada, la rama `feature/contacto` ya no sirve. Bórrala (`git branch -d`) para no tener basura.

## 🚫 Errores Comunes (Common Errors)

1.  **Detached HEAD**
    *   Hiciste `git checkout <hash-commit>` para mirar el pasado y empezaste a programar ahí.
    *   Estás flotando en el limbo, sin rama. Si cambias de sitio, perderás esos commits.
    *   **Solución:** Si hiciste cambios que quieres guardar: `git checkout -b recuperacion-limbo`.

2.  **Conflictos de Fusión**
    *   Git dice `CONFLICT (content): Merge conflict in index.html`.
    *   Git ha metido líneas `<<<<<<< HEAD` y `>>>>>>> feature` en tu archivo.
    *   **Solución:** Abre el archivo, elige qué código quieres quedarte, borra las líneas raras de Git, haz `git add` y `git commit`.
