# 🏆 Proyecto Final (Capstone): "The Clean History Challenge"

Has heredado un repositorio tóxico en ChronoSoft. Un becario (que ya no trabaja aquí) hizo un desastre.

## El Escenario
El repositorio tiene:
1.  **Mensajes de commit basura:** "asdf", "fix", "mas cambios".
2.  **Archivos grandes:** Alguien subió un binario `.exe` de 100MB por error.
3.  **Ramas muertas:** Feature branches de 2023 que nunca se fusionaron.
4.  **Un Bug:** En algún momento del último mes, alguien introdujo una línea en `styles.css` que puso el fondo rosa (`background: pink;`).

## Requisitos del Desafío

### 1. Limpieza de Historia (Interactive Rebase)
Usa `git rebase -i HEAD~10` para:
*   Renombrar (Reword) los mensajes basura a algo útil.
*   Fusionar (Squash) commits pequeños y redundantes ("fix 1", "fix 2") en uno solo.

### 2. Caza del Bug (Bisect)
Usa `git bisect` para encontrar exactamente qué commit (HASH) introdujo el fondo rosa. (Simula esto creando una historia falsa si quieres).

### 3. Exterminio de Archivos (.gitignore)
Crea un `.gitignore` robusto que excluya `.exe`, `node_modules`, `.env`.
Usa `git rm --cached` para dejar de trackear el binario gigante sin borrarlo de tu disco.

## Entregables
1.  Un log limpio (`git log --oneline`).
2.  El HASH del commit culpable.
3.  El archivo `.gitignore`.

---
¿Atascado? Las soluciones teóricas están en `../solutions/capstone-solution.md`.
