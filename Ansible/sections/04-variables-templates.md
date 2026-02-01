# Módulo 4: Variables y Plantillas (Jinja2)

MegaHost tiene clientes VIP y clientes Gratis. No podemos poner el mismo `index.html` a todos.
Necesitamos configuración dinámica.

## 4.1 Conceptos (Concepts)

### Variables (Vars)
Cajitas donde guardamos datos (`port: 80`). Se pueden definir en el Inventario, en el Playbook, o en archivos `group_vars`.

### Jinja2 Templating
Es el motor de plantillas de Python. Permite generar archivos de texto (HTML, Config Files) mezclando texto estático con variables y lógica (`if`, `for`).

> **Analogía: La Carta Combinada de Word**
> *   Tienes una carta base: "Hola [NOMBRE], te invitamos a pagar [DEUDA]".
> *   Tienes un Excel con datos.
> *   Combinas ambos y generas 1000 cartas personalizadas.
> *   **Jinja2** es esa combinación mágica.

## 4.2 Laboratorio: Personalización Dinámica

Vamos a hacer que cada servidor muestre su propio nombre y entorno en el HTML.

### Paso 1: Definir Variables (`group_vars`)
Crea la carpeta `group_vars/webservers.yml`:
```yaml
http_port: 80
welcome_message: "Bienvenido al servidor MegaHost Genérico"
```

Y personaliza un host específico en `host_vars/server1.yml`:
```yaml
welcome_message: "¡Servidor VIP Número 1!"
environment: "Producción"
```

### Paso 2: Crear Plantilla Jinja2
En `roles/webserver/templates/index.html.j2` (la extensión .j2 es convención):

```html
<html>
<body>
    <h1>{{ welcome_message }}</h1>
    <p>Este servidor corre en el puerto: {{ http_port }}</p>
    <p>Entorno: {{ environment | default('Desarrollo') }}</p>
    
    <h3>Lista de Administradores:</h3>
    <ul>
    {% for admin in ['Ana', 'Juan', 'Pedro'] %}
        <li>{{ admin }}</li>
    {% endfor %}
    </ul>
</body>
</html>
```

### Paso 3: Usar el Módulo `template`
En `roles/webserver/tasks/main.yml`, cambia `copy` por `template`:

```yaml
- name: Generar HTML dinámico
  ansible.builtin.template:
    src: index.html.j2
    dest: /var/www/html/index.html
```

### Paso 4: Ejecutar
Al correr el playbook, ve a `http://server1` y verás "¡Servidor VIP!". Ve a `http://server2` y verás "Bienvenido... Genérico" (porque server2 no tenía variable específica, usó la del grupo).

## 🏗️ Gestión en Producción (Production Management)

1.  **Ansible Vault:**
    *   **NUNCA**, JAMÁS, guardes contraseñas en texto plano en tus variables YAML.
    *   Usa `ansible-vault encrypt group_vars/all.yml`. Cifra el archivo con AES256. Ansible te pedirá la contraseña al ejecutar.
    *   En CI/CD, pasa la contraseña por archivo (`--vault-password-file`).

2.  **Facts (Hechos):**
    *   Ansible recolecta datos del sistema antes de empezar (`ansible_os_family`, `ansible_memtotal_mb`). Úsalos para lógica o para generar reportes dinámicos de tu inventario.

## 🚫 Errores Comunes (Common Errors)

1.  **"Undefined variable"**
    *   Intentas usar `{{ variable_que_no_existe }}`.
    *   **Solución:** Define un valor por defecto en `defaults/main.yml` o usa el filtro `default('valor')` en la plantilla.
    
2.  **Delimitadores Jinja mal puestos**
    *   `{% if ... %}` es lógica. `{{ ... }}` es imprimir variable.
    *   Confundir `{` con `{{` genera errores de parseo extraños.
