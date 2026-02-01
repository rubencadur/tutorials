# Módulo 1: Introducción a Ansible

## 1.1 Conceptos (Concepts)

### ¿Qué es Ansible?
Es una herramienta de Configuración y Automatización.
Diferencia clave con otros (Chef, Puppet): **Agentless (Sin Agentes)**. No necesitas instalar nada en los servidores remotos. Solo necesitas SSH y Python.

### Inventario (Inventory)
Es la lista de teléfonos de tus amigos. Un archivo de texto donde defines IPs y Grupos (`[webservers]`, `[dbservers]`).

> **Analogía: El Director de Orquesta**
> *   **SSH Manual:** Es el director yendo sitio por sitio: "Tú, toca el violín". Camina al siguiente: "Tú, toca el tambor".
> *   **Ansible:** El director sube al podio, levanta la batuta (Inventory) y todos tocan a la vez siguiendo la partitura (Playbook).

## 1.2 Laboratorio: Conectando la Flota

Usaremos Docker para crear 2 "servidores" (contenedores) falsos a los que conectarnos.

### Paso 1: Infraestructura Simulada
Crea un `docker-compose.yml` en tu carpeta de trabajo para simular 2 nodos centos con SSH activado:

```yaml
services:
  # Servidor Web 1
  node1:
    image: lscr.io/linuxserver/openssh-server
    environment:
      - USER_NAME=ansible
      - USER_PASSWORD=password
      - SUDO_ACCESS=true
    ports:
      - "2221:2222"
  
  # Servidor Web 2
  node2:
    image: lscr.io/linuxserver/openssh-server
    environment:
      - USER_NAME=ansible
      - USER_PASSWORD=password
      - SUDO_ACCESS=true
    ports:
      - "2222:2222"
```
Ejecuta `docker-compose up -d`.

### Paso 2: Crear el Inventario (`hosts.ini`)
Crea un archivo llamado `hosts.ini`:

```ini
[webservers]
server1 ansible_host=localhost ansible_port=2221 ansible_user=ansible ansible_ssh_pass=password
server2 ansible_host=localhost ansible_port=2222 ansible_user=ansible ansible_ssh_pass=password
```

### Paso 3: Tu Primer Comando (Ad-Hoc)
Un comando Ad-Hoc es una orden única, sin guardar.

1.  **Ping:** Comprueba conectividad.
    ```bash
    ansible -i hosts.ini webservers -m ping
    ```
    *Dato: Si falla por claves SSH (Host Key Checking), usa `export ANSIBLE_HOST_KEY_CHECKING=False`.*

2.  **Ejecutar Shell:**
    ```bash
    ansible -i hosts.ini webservers -m shell -a "uptime"
    ```
    Verás que ambos servidores te responden a la vez. ¡Has controlado 2 máquinas con 1 línea!

## 🏗️ Gestión en Producción (Production Management)

1.  **Usuarios de Servicio:**
    *   Nunca uses `root` para conectarte por SSH. Crea un usuario `ansible` en todas las máquinas con permisos de `sudo` (sudoers) sin contraseña (`NOPASSWD`). Es más seguro y auditable.
2.  **Claves SSH vs Passwords:**
    *   En el lab usamos `ssh_pass` por facilidad. En Producción, **PROHIBIDO**. Usa autenticación por llave pública/privada (`ssh-copy-id`). Ansible se conectará mágicamente sin pedir password.

## 🚫 Errores Comunes (Common Errors)

1.  **"UNREACHABLE"**
    *   **Causa:** SSH caído, firewall bloqueando el puerto 22, o IP incorrecta.
    *   **Solución:** Intenta conectarte manualmente primero: `ssh -p 2221 ansible@localhost`. Si tú no puedes, Ansible tampoco.

2.  **"Missing target hosts"**
    *   **Causa:** Olvidaste especificar el grupo (`webservers`) o la flag `-i inventory`. Ansible por defecto busca en `/etc/ansible/hosts`.
