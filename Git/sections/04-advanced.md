# Módulo 4: Reescritura de Historia y Debugging

Dicen que lo hecho, hecho está. En Git, no. Puedes cambiar el pasado (si nadie más lo ha visto).

## 4.1 Conceptos (Concepts)

### Rebase (Re-base)
En lugar de fusionar (Merge) creando caminos complejos, el Rebase "arranca" tus commits y los pega al final de la cola, como si hubieras empezado a trabajar hoy. Deja una historia lineal perfecta.

### Reset vs Revert
*   **Reset:** Viajar al pasado y borrar todo lo que pasó después. (Destructivo). "¡Esto nunca pasó!".
*   **Revert:** Crear un nuevo commit que hace lo contrario al anterior. (Seguro). "Admito que me equivoqué, aquí está la corrección".

> **Analogía: La Máquina de Escribir vs Procesador de Texto**
> *   **Merge:** Es añadir una página al final del libro diciendo "Ver correcciones en pág 4".
> *   **Rebase:** Es reescribir el capítulo entero en limpio e imprimirlo de nuevo. Nadie sabrá que hubo un borrador sucio.

## 4.2 Laboratorio: Arreglando Errores

### Paso 1: Amend (Corregir el último commit)
Hiciste commit pero olvidaste un archivo o el mensaje está mal.
```bash
touch olvidado.txt
git add .
git commit --amend -m "feat: mensaje corregido y archivo incluido"
# El commit anterior desaparece y es reemplazado por este.
```

### Paso 2: Revert (Deshacer en público)
Imagina que el commit anterior rompió producción y ya hiciste push. No puedes borrarlo (romperías a Pepe). Debes revertirlo.
```bash
git revert HEAD
# Git crea un nuevo commit que BORRA olvidado.txt automáticamente.
```

### Paso 3: Bisect (Cazando Bugs)
Hay un bug. Sabes que la versión `v1.0` funcionaba. La `v2.0` falla. Hay 100 commits en medio. ¿Cuál fue?
Git Bisect usa búsqueda binaria.
```bash
git bisect start
git bisect bad  # La versión actual está mal
git bisect good <hash-v1.0> # Esa estaba bien
```
Git te llevará a la mitad de la historia.
*   Pruebas el código. ¿Funciona? Escribes `git bisect good`.
*   Git te lleva a la mitad de la mitad restante.
*   Repites hasta que Git te dice: **"El commit culpable es el a1b2c3d"**.

## 🏗️ Gestión en Producción (Production Management)

1.  **Golden Rule del Rebase:**
    *   **NUNCA** hagas rebase de una rama pública (`main` o `develop`) que otros estén usando. Reescribes la historia y rompes el repo de tus compañeros.
    *   Solo haz rebase en tus ramas locales `feature` antes de compartirlas.
2.  **Squash Merges:**
    *   Al fusionar una Pull Request en GitHub, usa "Squash and Merge". Convierte tus 50 micro-commits de desarrollo en 1 solo commit limpio en main.

## 🚫 Errores Comunes (Common Errors)

1.  **Reset Hard Accidental**
    *   Hiciste `git reset --hard` y borraste trabajo que no querías.
    *   **Solución:** `git reflog`. Git guarda un registro de *todos* tus movimientos (incluso los borrados) durante unos días. Busca el hash anterior al desastre y haz checkout. ¡Salvado!

2.  **Rebase Conflict Hell**
    *   Intentas hacer rebase de una rama vieja y tienes conflictos en cada uno de los 20 commits.
    *   **Solución:** A veces es mejor abortar (`git rebase --abort`) y hacer un simple Merge. No seas purista si te cuesta horas.
