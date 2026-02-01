# Soluciones de Laboratorios: Terraform

Aquí tienes el código de referencia para los ejercicios de cada módulo.

---

## Módulo 1: Hello Streamify (`main.tf`)

```hcl
terraform {
  required_providers {
    local = {
      source = "hashicorp/local"
      version = "2.4.0"
    }
  }
}

resource "local_file" "welcome_msg" {
  filename = "${path.module}/mensaje_bienvenida.txt"
  content  = "Bienvenido a Streamify v1.0 Infra"
}
```

---

## Módulo 2: VPC Streamify (`main.tf`)

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_vpc" "streamify_main" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name = "Streamify-VPC-Prod"
  }
}

resource "aws_subnet" "streamify_public" {
  vpc_id     = aws_vpc.streamify_main.id
  cidr_block = "10.0.1.0/24"
  tags = {
    Name = "Streamify-Public-Subnet"
  }
}
```

---

## Módulo 3: Web Server Module

**Archivo: `/modules/web_server/variables.tf`**
```hcl
variable "instance_size" {
  description = "Tamaño de la instancia"
  type        = string
  default     = "t2.micro"
}
```

**Archivo: `/modules/web_server/main.tf`**
```hcl
resource "aws_instance" "app_server" {
  ami           = "ami-0c55b159cbfafe1f0" # Ejemplo
  instance_type = var.instance_size
  
  tags = {
    Name = "Streamify-Module-Server"
  }
}
```

**Archivo: `/modules/web_server/outputs.tf`**
```hcl
output "server_id" {
  value = aws_instance.app_server.id
}
```

**Archivo: (Raíz) `/main.tf`**
```hcl
module "payments_server" {
  source        = "./modules/web_server"
  instance_size = "t2.small" 
}
```
