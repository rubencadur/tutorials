# Módulo 1: Introducción a Terraform

## 1.1 Conceptos (Concepts)

### Infraestructura como Código (IaC)
Antes, para tener un servidor, comprabas hardware físico. Luego, hacías clic en una web (AWS Console). Ahora, escribimos código.
HCL (HashiCorp Configuration Language) es el lenguaje que usa Terraform. Es **Declarativo**: describes el *destino* ("Quiero 5 servidores"), no el *viaje* ("Crea uno, luego otro, luego otro...").

> **Analogía: El Plano del Arquitecto**
> *   **ClickOps (Manual):** Es como ir a la obra y decirle al albañil: "Pon un ladrillo aquí. Ahora otro. Ahora rompe esa pared". Lento y propenso a errores.
> *   **Terraform:** Es entregar el **Plano Azul (Blueprint)**. El jefe de obra (Terraform Core) mira el plano, mira el terreno actual, y calcula exactamente qué construir para que coincidan.

### El Ciclo de Vida
1.  `init`: Descargar herramientas (Providers).
2.  `plan`: Simular cambios ("Voy a crear 3 recursos").
3.  `apply`: Ejecutar cambios.
4.  `destroy`: Borrar todo.

## 1.2 Laboratorio: Hello Streamify

Para no obligarte a configurar AWS todavía, usaremos el proveedor `local` para gestionar archivos de texto en tu PC. Es la forma más pura de aprender el ciclo de vida.

### Paso 1: Configurar Proyecto
Crea una carpeta `streamify-infra` y dentro un archivo `main.tf`.

### Paso 2: Tu Primer Código HCL

```hcl
# main.tf

# 1. Definir el Provider (El "Contratista" especialista en algo)
terraform {
  required_providers {
    local = {
      source = "hashicorp/local"
      version = "2.4.0"
    }
  }
}

# 2. Definir un Recurso (El "Ladrillo")
resource "local_file" "welcome_msg" {
  filename = "${path.module}/mensaje_bienvenida.txt"
  content  = "Bienvenido a Streamify v1.0 Infra"
}
```

### Paso 3: El Ciclo Sagrado
Ejecuta en tu terminal:

1.  `terraform init` -> Verás que descarga el plugin `local`.
2.  `terraform plan` -> Terraform te dirá: `+ create`. Te mostrará qué piensa hacer.
3.  `terraform apply` -> Escribe `yes`.
4.  Verifica: ¡Apareció un archivo `mensaje_bienvenida.txt` en tu carpeta!
5.  *Experimento:* Cambia el `content` en el archivo `.tf` y haz `terraform apply` de nuevo. Terraform detectará el cambio y lo modificará.

## 🏗️ Gestión en Producción (Production Management)

1.  **Versionado estricto:**
    *   Fíjate en `version = "2.4.0"`. Nunca dejes los providers sin versión. Una actualización automática podría romper tu infraestructura de producción mañana.
2.  **Gitignore:**
    *   Terraform descarga binarios pesados en la carpeta `.terraform`. NUNCA subas eso a Git. Crea un `.gitignore` con:
        ```text
        .terraform/
        *.tfstate
        *.tfstate.backup
        ```

## 🚫 Errores Comunes (Common Errors)

1.  **"Plugin intialization required"**
    *   **Causa:** Añadiste un provider nuevo al código pero no has ejecutado `terraform init` de nuevo.
    *   **Solución:** Ejecuta `terraform init`.

2.  **Sintaxis HCL incorrecta (Missing quote)**
    *   Terraform se queja de `Argument or block definition required`.
    *   **Solución:** Revisa que todas las llaves `{ }` y comillas `"` estén cerradas. Instala la extensión de VS Code para que te avise en rojo.
