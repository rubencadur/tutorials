# Módulo 4: Variables y Locals

Hasta ahora, hemos "hardcodeado" valores como `t2.micro` o la región `us-east-1`. En Streamify, queremos flexibilidad.

## 4.1 Conceptos (Concepts)

### Variables de Entrada (Input Variables)
Son los parámetros de tu función. Permiten que el usuario decida valores al ejecutar `terraform plan`.
*   Tipos: `string`, `number`, `list`, `map`, `object`.

### Locals (Variables Locales)
Son constantes o cálculos intermedios que **tú** defines dentro del código para no repetirte. El usuario no puede cambiarlas.

> **Analogía: La Receta del Restaurante**
> *   **Variable:** "¿Cómo quiere la carne?" (Poco hecha, al punto). El cliente decide.
> *   **Local:** La salsa secreta del chef. El cliente no decide los ingredientes de la salsa, eso es interno de la cocina.

## 4.2 Laboratorio: Dinamizando la Infraestructura

Vamos a editar el `main.tf` del proyecto para usar variables.

### Paso 1: Definir Variables (`variables.tf`)
Crea este archivo en la raíz.

```hcl
variable "aws_region" {
  description = "Región de AWS donde desplegar"
  type        = string
  default     = "us-east-1"
}

variable "project_name" {
  description = "Nombre del proyecto para tags"
  type        = string
  default     = "Streamify"
}

variable "environment" {
  description = "dev, staging, o prod"
  type        = string
}
```

### Paso 2: Usar Locals y Variables (`main.tf`)

```hcl
provider "aws" {
  region = var.aws_region # Variable
}

locals {
  # Lógica interna: Construir un nombre estándar
  common_tags = {
    Project   = var.project_name
    ManagedBy = "Terraform"
    Env       = var.environment
  }
  
  name_prefix = "${var.project_name}-${var.environment}"
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  
  # Usamos el local 'common_tags' y lo fusionamos con el Name específico
  tags = merge(local.common_tags, {
    Name = "${local.name_prefix}-VPC"
  })
}
```

### Paso 3: Ejecutar con valores
Ahora `terraform plan` fallará porque `environment` no tiene default. Tienes 3 formas de pasarlo:
1.  **Interactivo:** Terraform te preguntará por consola.
2.  **CLI:** `terraform plan -var="environment=dev"`
3.  **Archivo tfvars:** Crea `terraform.tfvars`:
    ```hcl
    environment = "prod"
    aws_region  = "eu-west-1"
    ```

## 🏗️ Gestión en Producción (Production Management)

1.  **Validación de Variables:**
    *   Usa bloques `validation` para evitar errores tontos.
    *   Ejemplo:
        ```hcl
        variable "environment" {
          validation {
            condition     = contains(["dev", "prod"], var.environment)
            error_message = "El entorno solo puede ser 'dev' o 'prod'."
          }
        }
        ```
2.  **Sensible:**
    *   Si pasas una contraseña de BD, marca `sensitive = true` en la variable. Terraform ocultará el valor en los logs del `plan` (aunque seguirá visible en el tfstate, ¡cuidado!).

## 🚫 Errores Comunes (Common Errors)

1.  **"Variable not declared"**
    *   Usas `var.mi_variable` en `main.tf` pero olvidaste definir el bloque `variable "mi_variable" {}` en `variables.tf`.

2.  **Tipo incorrecto**
    *   Intentas pasar una lista `["a", "b"]` a una variable definida como `type = string`. Terraform es estricto con los tipos.
