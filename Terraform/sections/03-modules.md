# Módulo 3: Módulos y Reusabilidad

Streamify crece. Necesitamos lanzar servidores web idénticos para el equipo de "Buscador", "Recomendaciones" y "Pagos". Copiar y pegar el bloque `resource "aws_instance"` 3 veces es mala idea.

## 3.1 Conceptos (Concepts)

### Módulos (Modules)
Un módulo es simplemente una carpeta con archivos `.tf` dentro. Actúa como una "Caja Negra" o función.
*   **Inputs (Variables):** Parámetros que entran.
*   **Resources:** Lo que se crea dentro.
*   **Outputs:** Lo que devuelve (ej: la IP pública de la instancia creada).

> **Analogía: Habitaciones Prefabricadas**
> *   En lugar de construir el baño poniendo azulejo por azulejo cada vez.
> *   Llamas a la fábrica y pides **"3 Módulos de Baño Estándar"**. Solo especificas el color (Variable). Ellos te entregan el baño listo.

## 3.2 Laboratorio: El Módulo "Streamify Server"

Vamos a refactorizar.

### Paso 1: Estructura de carpetas
```text
.
├── main.tf
└── modules/
    └── web_server/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

### Paso 2: Crear el Módulo (`modules/web_server/`)

**variables.tf**
```hcl
variable "instance_size" {
  description = "Tamaño de la instancia (t2.micro, t3.small...)"
  default     = "t2.micro"
}
```

**main.tf (del módulo)**
```hcl
resource "aws_instance" "app_server" {
  ami           = "ami-0c55b159cbfafe1f0" # Ubuntu Fake ID
  instance_type = var.instance_size
  
  tags = {
    Name = "Streamify-Module-Server"
  }
}
```

**outputs.tf**
```hcl
output "server_ip" {
  value = aws_instance.app_server.public_ip
}
```

### Paso 3: Usar el Módulo (Raíz)

En tu `main.tf` original (en la raíz):

```hcl
module "payments_server" {
  source        = "./modules/web_server"
  instance_size = "t2.small" # Payments necesita potencia
}

module "blog_server" {
  source        = "./modules/web_server"
  # instance_size usa el default (t2.micro)
}
```

Ejecuta `terraform init` (necesario siempre que añades módulos) y `terraform apply`. Acabas de crear 2 servidores estandarizados con 5 líneas de código.

## 🏗️ Gestión en Producción (Production Management)

1.  **Registry Público vs Privado:**
    *   No reinventes la rueda. Para crear una VPC completa, usa el módulo oficial de la comunidad (`registry.terraform.io/terraform-aws-modules/vpc/aws`). Es mantenido por expertos.
    *   Para lógica de negocio propietaria (tus apps), usa módulos privados en git.
2.  **Versioning de Módulos:**
    *   Si usas módulos desde Git, apúntalos siempre a un tag específico: `source = "git::https://.../repo.git?ref=v1.2.0"`. Evita que un cambio en el módulo rompa a quien lo usa.

## 🚫 Errores Comunes (Common Errors)

1.  **"Module not installed"**
    *   Añadiste el bloque `module` pero falló el apply.
    *   **Solución:** Siempre que toques módulos, corre `terraform init` para que Terraform "descargue" o enlace el código del módulo.

2.  **Accessing module outputs**
    *   Intentas leer la IP del servidor desde fuera.
    *   **Solución:** Recuerda que el módulo es una caja cerrada. Solo puedes ver lo que el módulo exporta explícitamente en su `outputs.tf`. Para leerlo desde la raíz: `module.payments_server.server_ip`.
