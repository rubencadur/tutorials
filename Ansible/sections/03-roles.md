# Módulo 3: Roles y Modularidad

Tu playbook de 500 líneas se ha vuelto inmanejable. MegaHost quiere vender servicios MySQL y Apache por separado.

## 3.1 Conceptos (Concepts)

### Roles
Un Role es la forma estándar de empaquetar automatización en Ansible. Separa tareas, variables, archivos y plantillas en carpetas estructuradas.
Es el equivalente a una **Librería** o **Clase** en programación.

> **Analogía: La Brigada de Cocina**
> *   **Playbook monolítico:** Un solo cocinero que corta cebolla, fríe carne, hornea pan y friega platos. Caos.
> *   **Roles:** Tienes un especialista en salsas (Role Salsero), un especialista en postres (Role Pastelero). El Chef (Playbook) solo dice: "Salsero, trabaja. Pastelero, trabaja".

## 3.2 Laboratorio: Refactorizando a Roles

Vamos a dividir nuestro stack en `role-common` (cosas básicas) y `role-web` (nginx).

### Paso 1: Crear Estructura (`ansible-galaxy init`)
En la terminal:
```bash
mkdir roles
cd roles
ansible-galaxy init common
ansible-galaxy init webserver
```
Esto crea una estructura de carpetas estándar (`tasks/`, `vars/`, `files/`, etc.).

### Paso 2: Mover Tareas
Corta y pega las tareas desde tu playbook y ponlas en `roles/webserver/tasks/main.yml`:

```yaml
# roles/webserver/tasks/main.yml
---
- name: Instalar Nginx
  ansible.builtin.package:
    name: nginx
    state: present

- name: Copiar HTML
  ansible.builtin.copy:
    src: index.html # Ansible buscará automáticamente en roles/webserver/files/
    dest: /var/www/html/index.html
```

Y pon el archivo html en `roles/webserver/files/index.html`.

### Paso 3: El Playbook Maestro (`site.yml`)
Ahora tu playbook principal queda limpísimo:

```yaml
# site.yml
---
- name: Desplegar MegaHost Infra
  hosts: webservers
  become: true
  
  roles:
    - common     # Instala vim, curl, htop...
    - webserver  # Instala nginx
```

### Paso 4: Ejecutar
`ansible-playbook -i hosts.ini site.yml`.
El resultado es el mismo, pero ahora tu código es escalable.

## 🏗️ Gestión en Producción (Production Management)

1.  **Ansible Galaxy:**
    *   No escribas un rol para instalar Docker o Kubernetes desde cero. Alguien ya lo hizo mejor.
    *   Usa `ansible-galaxy install geerlingguy.docker`. (Jeff Geerling es el santo patrón de Ansible).
2.  **Versioning de Roles:**
    *   En `requirements.yml`, especifica versiones exactas de los roles que descargas. Si el autor actualiza y rompe algo, tú sigues a salvo en la versión `1.2.0`.

## 🚫 Errores Comunes (Common Errors)

1.  **"ERROR! the role 'webserver' was not found"**
    *   Ansible busca roles en `./roles` o en `/etc/ansible/roles` por defecto. Si cambias la estructura de carpetas, edita `ansible.cfg` y define `roles_path`.
    
2.  **Confusión de Variables**
    *   Las variables en Ansible tienen precedencia (prioridad). Una variable definida en `role/vars/main.yml` es difícil de sobreescribir. Si quieres que el usuario la cambie, defínela en `role/defaults/main.yml` (baja prioridad).
