# Módulo 2: Providers y Estado (The State)

Ahora conectaremos con la nube real (AWS) para construir la red de Streamify.

## 2.1 Conceptos (Concepts)

### Terraform State (.tfstate)
Terraform no "lee" tu cuenta de AWS cada vez. Lee su propio archivo de memoria: `terraform.tfstate`.
Este archivo mapea tus recursos reales (ID `i-0123abc`) con tu código (`resource "aws_instance" "web"`).

> **Analogía: El Inventario de la Biblioteca**
> *   La biblioteca (AWS) tiene miles de libros.
> *   El bibliotecario (Terraform) tiene un **Catálogo en su PC** (State file). Si alguien roba un libro y no actualiza el catálogo, el bibliotecario cree que el libro sigue ahí (Drift).
> *   **Importante:** Si borras el archivo `.tfstate`, Terraform olvida todo y podría intentar crear todo duplicado.

### Providers
Son plugins que traducen el HCL a llamadas API (AWS, Azure, Google).

## 2.2 Laboratorio: La Red de Streamify (VPC)

*Nota: Requiere AWS CLI configurado. Si no tienes dinero/cuenta, usa LocalStack.*

### Paso 1: Definir AWS Provider

```hcl
provider "aws" {
  region = "us-east-1"
  # Si usas LocalStack, descomenta esto:
  # skip_credentials_validation = true
  # skip_requesting_account_id  = true
  # endpoints { s3 = "http://localhost:4566" ... }
}
```

### Paso 2: Crear VPC y Subnet

```hcl
resource "aws_vpc" "streamify_main" {
  cidr_block = "10.0.0.0/16"
  
  tags = {
    Name = "Streamify-VPC-Prod"
  }
}

resource "aws_subnet" "streamify_public" {
  vpc_id     = aws_vpc.streamify_main.id # REFERENCIA IMPLÍCITA
  cidr_block = "10.0.1.0/24"
  
  tags = {
    Name = "Streamify-Public-Subnet"
  }
}
```

### Paso 3: Plan & Apply
1.  Observa cómo `aws_subnet` usa `aws_vpc.streamify_main.id`. Terraform entiende que **primero** debe crear la VPC para obtener su ID, y **luego** la Subnet. Esto es el **Grafo de Dependencias**.
2.  Ejecuta `terraform apply`.
3.  Revisa el archivo `terraform.tfstate` (¡Solo míralo, no lo toques!). Verás el ID real de AWS (ej: `vpc-0a1b2c...`).

## 🏗️ Gestión en Producción (Production Management)

1.  **Remote State (Backend S3):**
    *   **NUNCA** guardes el `.tfstate` en tu portátil. Si tu disco muere, pierdes la gestión de la infraestructura.
    *   Si trabajas en equipo, usad un **Remote Backend** (guardar el estado en un Bucket S3 compartido con DynamoDB para bloqueo).
2.  **State Locking:**
    *   ¿Qué pasa si Ana y Juan hacen `terraform apply` a la vez? Corrompen el estado. DynamoDB previene esto bloqueando el archivo mientras se escribe.

## 🚫 Errores Comunes (Common Errors)

1.  **"Error acquiring the state lock"**
    *   **Causa:** Alguien (o tú en otra terminal) está ejecutando Terraform ahora mismo. O un proceso anterior crasheó y dejó el candado puesto.
    *   **Solución:** Espera o usa `terraform force-unlock` (con mucho cuidado).

2.  **Borrar recursos manualmente**
    *   Si vas a la consola de AWS y borras la VPC a mano, Terraform no se entera. Al siguiente `plan`, Terraform gritará "Refresh" y verá que falta, intentando recrearla. Esto se llama **Drift Detection**.
