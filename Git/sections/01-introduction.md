# Módulo 1: Fundamentos y Time Travel

## 1.1 Conceptos (Concepts)

### Snapshots vs Deltas
Sistemas viejos (SVN) guardaban "cambios" (deltas). Git guarda **Snapshots** (fotos completas).
Cada vez que haces commit, Git toma una foto de TODOS tus archivos en ese momento.

### Las 3 Áreas de Git
1.  **Working Directory:** Tu mesa de trabajo (donde editas).
2.  **Staging Area (Index):** La caja donde preparas lo que vas a enviar (el carrito de la compra).
3.  **Repository (.git):** El álbum de fotos definitivo.

> **Analogía: El Fotógrafo de Bodas**
> *   **Working Dir:** La fiesta. La gente se mueve, baila, entra y sale.
> *   **Staging Area:** El fotógrafo dice "¡Los novios y los padres aquí!". Los organiza en el escenario. Si alguien está despeinado, lo arregla antes de la foto.
> *   **Commit:** ¡Click! La foto se guarda en el álbum. Es inmutable. Si la novia tenía los ojos cerrados, esa foto siempre será así (a menos que uses Photoshop/Rebase más tarde).

## 1.2 Laboratorio: Iniciando ChronoSoft

Vamos a crear el proyecto base de la web de ChronoSoft.

### Paso 1: Inicialización
Crea una carpeta `chronosoft-web` y entra en ella.
```bash
git init
# Esto crea la carpeta oculta .git/. Ahí vive la magia.
```

### Paso 2: El primer archivo
Crea `index.html`:
```html
<h1>Bienvenido a ChronoSoft</h1>
```

### Paso 3: Ciclo de Vida (Add & Commit)
Comprueba el estado:
```bash
git status
# Verás index.html en rojo (Untracked).
```

Súbelo al escenario (Staging):
```bash
git add index.html
git status
# Verás index.html en verde (Staged).
```

Haz la foto (Commit):
```bash
git commit -m "feat: página de inicio inicial"
# Truco: Usa prefijos como 'feat:', 'fix:', 'docs:' (Conventional Commits).
```

### Paso 4: Viaje en el Tiempo
Edita `index.html`, añade `<p>Somos expertos en tiempo.</p>`.
Haz `git add .` y `git commit -m "feat: añadir eslogan"`.

Ahora mira el historial:
```bash
git log --oneline
```
Verás dos commits con códigos raros (Hashes SHA-1). Son tus puntos de guardado.

## 🏗️ Gestión en Producción (Production Management)

1.  **Atomic Commits:**
    *   No hagas un commit que diga "Arreglar login y cambiar color del footer y actualizar base de datos".
    *   Haz 3 commits pequeños. Si el cambio de base de datos rompe algo, puedes revertir SOLO ese commit sin perder el arreglo del login.
2.  **Mensajes Significativos:**
    *   `git commit -m "wip"` o `git commit -m "arreglos"` es motivo de despido en muchas empresas.
    *   Usa el formato: `tipo(scope): descripción`. Ej: `fix(auth): corregir timeout en login`.

## 🚫 Errores Comunes (Common Errors)

1.  **"Author identity unknown"**
    *   **Causa:** No le has dicho a Git quién eres.
    *   **Solución:**
        ```bash
        git config --global user.name "Tu Nombre"
        git config --global user.email "tu@email.com"
        ```

2.  **Olvidar el `add`**
    *   Haces `git commit` y dice "nothing to commit".
    *   **Solución:** ¡Debes poner a la gente en el escenario antes de hacer la foto! `git add .`
