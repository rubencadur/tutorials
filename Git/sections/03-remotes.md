# Módulo 3: Trabajo Remoto y Colaboración

Hasta ahora, todo vive en tu disco duro. Si se rompe tu PC, ChronoSoft cierra.

## 3.1 Conceptos (Concepts)

### Remotes (Remotos)
Son versiones de tu repositorio alojadas en otro lugar (GitHub, GitLab, el servidor de la oficina).
Normalmente llamamos `origin` al servidor principal.

### Push & Pull
*   **Push:** Subir mis fotos al álbum de la nube.
*   **Fetch:** Mirar el álbum de la nube para ver qué han subido otros, pero sin tocar mis fotos locales.
*   **Pull:** Fetch + Merge. Bajar lo nuevo y pegarlo en mi trabajo.

> **Analogía: Dropbox Inteligente**
> *   Git NO sincroniza automáticamente como Dropbox. Tú decides cuándo subir (Push) y cuándo bajar (Pull). Esto evita que el trabajo a medias de un compañero te rompa tu entorno sin avisar.

## 3.2 Laboratorio: Simulando GitHub en Local

Para no obligarte a crear cuenta en GitHub, simularemos un servidor remoto en otra carpeta de tu PC. (Git es distribuido, cualquier carpeta puede ser servidor).

### Paso 1: Crear el "Servidor" (Bare)
Sal de tu carpeta actual.
```bash
cd ..
mkdir chronosoft-server.git
cd chronosoft-server.git
git init --bare 
# --bare significa que no tiene Working Directory, solo base de datos. Ideal para servidores.
```

### Paso 2: Conectar Local con Remoto
Vuelve a tu proyecto original.
```bash
cd ../chronosoft-web
git remote add origin ../chronosoft-server.git
```
Verifica: `git remote -v`.

### Paso 3: Push Inicial
```bash
git push -u origin main
# -u asocia tu rama local 'main' con la remota 'main' para el futuro.
```

### Paso 4: Simular al Compañero "Pepe"
Vamos a clonar el repo como si fuéramos otra persona en otro PC.
```bash
cd ..
git clone chronosoft-server.git pepe-pc
cd pepe-pc
```
Pepe hace un cambio:
```bash
echo "Cambio de Pepe" >> pepe.txt
git add .
git commit -m "feat: pepe estuvo aqui"
git push
```

### Paso 5: Tú bajas el cambio
Vuelve a tu carpeta `chronosoft-web`.
```bash
git pull
# ¡Apareció pepe.txt!
```

## 🏗️ Gestión en Producción (Production Management)

1.  **Forks:**
    *   En Open Source, no tienes permiso de escritura en el repo principal. Haces un **Fork** (copia en tu cuenta), trabajas ahí, y mandas un PR.
2.  **Upstream:**
    *   Si usas Forks, tendrás dos remotos: `origin` (tu copia) y `upstream` (el repo original). Debes mantenerlos sincronizados.
3.  **SSH Keys:**
    *   No uses HTTPS con usuario/password cada vez. Configura claves SSH para autenticarte con GitHub. Es más seguro y cómodo.

## 🚫 Errores Comunes (Common Errors)

1.  **"Rejected - non-fast-forward"**
    *   Intentas hacer `push`, pero Pepe subió algo antes que tú. Git no te deja sobrescribir su trabajo.
    *   **Solución:** Primero `git pull` (para fusionar lo de Pepe con lo tuyo), resuelve conflictos si los hay, y luego `git push`.

2.  **Clonar dentro de un repo**
    *   Si haces `git clone` Estando DENTRO de una carpeta que ya tiene `.git`, creas un "Submódulo" raro accidentalmente.
    *   **Solución:** Siempre clona en carpetas limpias.
