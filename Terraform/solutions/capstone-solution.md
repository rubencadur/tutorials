# Solución Proyecto Final: Multi-Environment

Está arquitectura aísla completamente los estados y permite escalar.

---

## 1. El Módulo Común (`/modules/ec2_cluster`)

**variables.tf**
```hcl
variable "instance_count" { type = number }
variable "instance_type" { type = string }
variable "environment_tag" { type = string }
```

**main.tf**
```hcl
resource "aws_instance" "cluster_node" {
  count         = var.instance_count
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = var.instance_type
  
  tags = {
    Name = "Streamify-${var.environment_tag}-Node-${count.index}"
    Env  = var.environment_tag
  }
}
```

---

## 2. Entorno DEV (`/envs/dev/`)

**main.tf**
```hcl
module "app_cluster" {
  source          = "../../modules/ec2_cluster"
  instance_count  = var.node_count
  instance_type   = "t2.micro"
  environment_tag = "dev"
}

variable "node_count" {}
```

**terraform.tfvars**
```hcl
node_count = 1
```

---

## 3. Entorno PROD (`/envs/prod/`)

**main.tf**
```hcl
module "app_cluster" {
  source          = "../../modules/ec2_cluster"
  instance_count  = var.node_count
  instance_type   = "t2.large" # Potencia real
  environment_tag = "prod"
}

variable "node_count" {}
```

**terraform.tfvars**
```hcl
node_count = 3
```

---

### Cómo desplegar:
1.  `cd envs/dev` -> `terraform init` -> `terraform apply`. Esto crea 1 servidor pequeño y un state file local en `dev/terraform.tfstate`.
2.  `cd ../prod` -> `terraform init` -> `terraform apply`. Esto crea 3 servidores grandes y un state file local en `prod/terraform.tfstate`.
¡Aislamiento total!
