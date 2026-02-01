# Soluciones de Laboratorios: Ansible

Aquí tienes el código de referencia para los ejercicios de cada módulo.

---

## Módulo 1: Inventario y Ad-Hoc

**hosts.ini**
```ini
[webservers]
server1 ansible_host=localhost ansible_port=2221 ansible_user=ansible ansible_ssh_pass=password
server2 ansible_host=localhost ansible_port=2222 ansible_user=ansible ansible_ssh_pass=password
```

**Comandos**
```bash
ansible -i hosts.ini all -m ping
```

---

## Módulo 2: Primer Playbook (`webserver.yml`)

```yaml
---
- name: Setup Webserver
  hosts: webservers
  become: yes
  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present
    
    - name: Start Nginx
      ansible.builtin.service:
        name: nginx
        state: started
```

---

## Módulo 4: Plantilla Jinja2 (`index.html.j2`)

```html
<h1>Hola from {{ ansible_hostname }}</h1>
<p>Running on {{ ansible_os_family }}</p>
<ul>
{% for item in my_list %}
  <li>{{ item }}</li>
{% endfor %}
</ul>
```
