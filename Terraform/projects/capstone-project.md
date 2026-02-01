# 🏆 Proyecto Final (Capstone): infraestructura Multi-Entorno

Streamify va a lanzar en dos mercados. Necesitamos infraestructura separada, segura y escalable.

## El Escenario
1.  **Entorno DEV:** Barato. Instancias pequeñas (`t2.micro`).
2.  **Entorno PROD:** Robusto. Instancias grandes (`t2.large`) y dos servidores.

No queremos duplicar código (`main_dev.tf`, `main_prod.tf`). Queremos usar el mismo código con diferentes variables.

## Requisitos del Desafío

### 1. Estructura de Directorios
Debes implementar la estructura estándar de la industria:
```text
/
├── modules/
│   └── ec2_cluster/ (Tu módulo propio)
├── envs/
│   ├── dev/
│   │   ├── main.tf
│   │   └── terraform.tfvars (Variables pequeñitas)
│   └── prod/
│       ├── main.tf
│       └── terraform.tfvars (Variables grandes)
```

### 2. El Módulo `ec2_cluster`
Debe aceptar `instance_count` y `instance_type`.
Debe crear X instancias EC2 usando `count`.

### 3. State Management
Cada entorno (`dev` y `prod`) debe tener su propio archivo `.tfstate` independiente. Al ejecutar Terraform en `dev`, no debe saber nada de `prod`.

## Entregables
1.  Código del módulo.
2.  Archivos `main.tf` de Dev y Prod.
3.  Archivos `terraform.tfvars` demostrando la configuración diferente.

---
¿Atascado? Las soluciones están en `../solutions/capstone-solution.md`.
