# Solución Proyecto Final: The Clean History

Aquí explicamos cómo resolver el desastre del becario.

## 1. Interactive Rebase (Limpieza)

```bash
# Viajar 10 commits al pasado en modo interactivo
git rebase -i HEAD~10
```

Se abrirá un editor de texto (Vim/Nano). Verás una lista:
```text
pick a1b2c3d feat: login
pick e5f6g7h fix
pick 8i9j0k1 asdf
```

Cambia los comandos al principio de la línea:
*   Cambia `pick` por `reword` (r) en "feat: login" si quieres cambiar el mensaje.
*   Cambia `pick` por `squash` (s) en "fix" y "asdf" para que se fusionen con el commit de arriba ("feat: login").

Guarda y cierra. Git te pedirá los nuevos mensajes.

## 2. Encontrar el Bug (Bisect)

```bash
git bisect start
git bisect bad  # El HEAD actual tiene fondo rosa
git bisect good <hash-de-hace-un-mes>
```
Git hará checkout de un commit intermedio.
Abre `index.html` en el navegador.
*   ¿Es rosa? -> Escribe `git bisect bad`.
*   ¿Es normal? -> Escribe `git bisect good`.

Repite hasta que Git diga: "a1b2c3d is the first bad commit". ¡Culpable encontrado!

## 3. Eliminar Archivos Cacheados

```bash
# 1. Añadir a gitignore
echo "binario.exe" >> .gitignore

# 2. Borrar del índice de Git (pero mantener en disco por si acaso)
git rm --cached binario.exe

# 3. Commit
git commit -m "chore: dejar de trackear binario gigante"
```
