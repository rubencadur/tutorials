# 🏆 Proyecto Final (Capstone): "Full Stack LAMP Deployment"

MegaHost ha conseguido un cliente gigante. Necesita desplegar una aplicación WordPress en 3 capas.
Tienes 3 servidores (simulados).

## El Escenario
1.  **Server 1 (Proxy):** Nginx actuando como Load Balancer.
2.  **Server 2 (App):** Apache + PHP.
3.  **Server 3 (DB):** MariaDB (MySQL).

## Requisitos del Desafío

### 1. Inventario Estructurado
Debes crear un `hosts.ini` con grupos: `[lb]`, `[web]`, `[db]`.

### 2. Roles Reutilizables
Crea (o descarga) 3 roles:
*   `role-db`: Instala MariaDB, crea base de datos y usuario.
*   `role-php`: Instala Apache y módulos PHP.
*   `role-lb`: Instala Nginx configurado como Proxy Reverso hacia el grupo `[web]`. (Pista: usa un bucle Jinja2 sobre el grupo `groups['web']` para generar la config del proxy automáticamente).

### 3. Seguridad (Vault)
La contraseña de la base de datos debe estar cifrada con Ansible Vault.

### 4. Playbook Maestro
Un archivo `site.yml` que orqueste todo:
1.  Primero configura la BD.
2.  Luego los Webservers (inyectando la IP de la BD).
3.  Finalmente el Balanceador.

## Entregables
1.  Archivo `hosts.ini`.
2.  Playbook `site.yml`.
3.  Plantilla Jinja2 del balanceador (`nginx.conf.j2`).

---
¿Atascado? Las soluciones están en `../solutions/capstone-solution.md`.
