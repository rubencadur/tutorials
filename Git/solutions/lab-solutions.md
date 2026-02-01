# Soluciones de Laboratorios: Git

Aquí tienes la guía de referencia para los ejercicios de cada módulo.

---

## Módulo 1: Inicio (`.gitignore` base)

```gitignore
.DS_Store
node_modules/
dist/
.env
*.log
```

---

## Módulo 2: Flujo de Trabajo (Comandos)

```bash
# Crear rama
git checkout -b feature/login

# Trabajar...
git add .
git commit -m "feat(auth): añadir formulario login"

# Actualizar main (por si acaso)
git checkout main
git pull

# Fusionar
git merge feature/login

# Borrar rama
git branch -d feature/login
```

---

## Módulo 4: Bisect Script

Si quieres automatizar el bisect (ejecutar un script de test en cada paso):
```bash
git bisect start
git bisect bad HEAD
git bisect good v1.0
git bisect run python test_app.py
```
Git ejecutará `python test_app.py` en cada commit. Si el script devuelve error (exit 1), marca el commit como 'bad'. Si devuelve 0, 'good'. Encuentra el bug en segundos.
