# Módulo 2: Playbooks (La Receta)

Los comandos Ad-Hoc están bien para salir del paso, pero queremos repetibilidad.

## 2.1 Conceptos (Concepts)

### Playbook
Es una lista de tareas escrita en YAML. Describe el estado deseado.
*   **Imperativo (Bash):** "Instala Apache. Arranca Apache." (Si ya está instalado, error).
*   **Declarativo (Ansible):** "Asegúrate de que Apache esté presente. Asegúrate de que esté corriendo." (Si ya está, no hace nada: **Idempotencia**).

> **Analogía: La Lista de la Compra**
> *   **Bash:** Vas al súper y compras leche, aunque ya tengas 5 litros en casa.
> *   **Ansible:** Miras la nevera. ¿Hay leche? Si sí, no compras. Si no, compras. Resultado final: Tienes leche.

## 2.2 Laboratorio: Instalando Nginx

Vamos a crear un Playbook para convertir nuestros contenedores en servidores web.

### Paso 1: El Playbook (`webserver.yml`)

```yaml
---
- name: Configurar Servidores Web MegaHost
  hosts: webservers
  become: true # I am Root (sudo)

  tasks:
    - name: Actualizar caché de paquetes (apt update)
      ansible.builtin.apt:
        update_cache: yes
      when: ansible_os_family == "Debian"

    - name: Instalar Nginx
      ansible.builtin.package: # 'package' es genérico (funciona con apt, yum, dnf)
        name: nginx
        state: present

    - name: Crear index.html personalizado
      ansible.builtin.copy:
        content: "<h1>Propiedad de MegaHost SL</h1>"
        dest: /var/www/html/index.html
        mode: '0644'

    - name: Asegurar que Nginx está corriendo
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: yes
```

*Nota: Nuestras imágenes Docker `lscr.io/linuxserver/openssh-server` son base Alpine, pero para el ejemplo didáctico asumiremos que son Debian/Ubuntu o usa una imagen base Ubuntu con SSH. Si usas Alpine, el módulo es `apk`.*

### Paso 2: Ejecutar el Playbook
```bash
ansible-playbook -i hosts.ini webserver.yml
```

### Paso 3: Verificar Idempotencia
1.  Ejecútalo una vez. Verás `changed=4`. (Hizo cosas).
2.  Ejecútalo OTRA vez inmediatamente. Verás `changed=0`. (Todo verde `ok`).
Esto es magia. Ansible detectó que Nginx ya estaba instalado y el HTML era correcto. No hizo nada.

## 🏗️ Gestión en Producción (Production Management)

1.  **Check Mode (`--check`):**
    *   Antes de lanzar algo peligroso en Producción, usa `ansible-playbook --check playbook.yml`.
    *   Es una simulación ("Dry Run"). Te dirá qué cambiaría sin tocar nada.
2.  **Linting (`ansible-lint`):**
    *   Así como validas JS o Python, valida tus YAMLs. `ansible-lint webserver.yml` te avisará de malas prácticas (ej: usar `shell: apt install` en vez del módulo `apt`).

## 🚫 Errores Comunes (Common Errors)

1.  **Indentación YAML**
    *   El error clásico. Un espacio de más y todo explota. Usa una extensión de VS Code para YAML.
    
2.  **"Privilege Escalation Failed" (sudo)**
    *   **Causa:** `become: true` intenta usar sudo, pero el usuario no tiene permisos o requiere password y no se la diste.
    *   **Solución:** Configura `ansible_become_pass` o, mejor, configura sudoers con NOPASSWD en el servidor destino.
