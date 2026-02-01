# Solución Proyecto Final: LAMP 3 Capas

Esta es una orquestación avanzada. Fíjate en cómo usamos `hostvars` y bucles mágicos.

## 1. Inventario (`hosts.ini`)

```ini
[lb]
loadbalancer ansible_host=192.168.1.10

[web]
app1 ansible_host=192.168.1.11
app2 ansible_host=192.168.1.12

[db]
database ansible_host=192.168.1.13
```

## 2. Playbook Maestro (`site.yml`)

```yaml
---
# Capa 1: Base de Datos
- hosts: db
  roles:
    - role-db

# Capa 2: Webservers (Necesitan saber la IP de la BD)
- hosts: web
  vars:
    # "Magia": Cogemos la IP del primer servidor del grupo 'db'
    db_ip: "{{ hostvars[groups['db'][0]]['ansible_host'] }}"
  roles:
    - role-php

# Capa 3: Balanceador (Necesita saber las IPs de todos los Webservers)
- hosts: lb
  roles:
    - role-lb
```

## 3. Plantilla Nginx Balanceador (`nginx.conf.j2`)

Esta es la joya de la corona. Genera configuración dinámica basada en cuántos servidores web tengas en el inventario.

```nginx
upstream myapp {
    # Bucle Jinja2 iterando sobre el grupo 'web' del inventario
    {% for host in groups['web'] %}
    server {{ hostvars[host]['ansible_host'] }}:80;
    {% endfor %}
}

server {
    listen 80;
    location / {
        proxy_pass http://myapp;
    }
}
```

Al ejecutar esto, si añades `app3` al inventario, el archivo de configuración de Nginx se actualiza solo para incluirlo. ¡Eso es automatización!
