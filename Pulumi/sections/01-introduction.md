# Módulo 1: Introducción a Pulumi

## 1.1 Conceptos (Concepts)

### Infraestructura como Software (IaS)
Herramientas como Terraform usan lenguajes declarativos config (HCL). Pulumi usa lenguajes de propósito general (TypeScript, Python, Go, C#).
Esto significa que tienes acceso a **todo el ecosistema** del lenguaje: NPM, bucles, promesas, clases, linters...

> **Analogía: La Carta vs El Chef Personal**
> *   **Config (Terraform/YAML):** Marcas casillas en un menú de sushi. "Quiero 2 niguiris". Es fácil, pero limitado a lo que hay en el papel.
> *   **Software (Pulumi):** Tienes al chef en la cocina. Le dices: `for (let i=0; i<100; i++) { makeSushi() }`. Puedes crear lógica compleja, condiciones y bucles infinitos si no tienes cuidado.

### El Motor de Pulumi
Tu escribes TypeScript -> Pulumi lo ejecuta -> Genera un grafo de recursos -> Pulumi llama a la API de AWS.

## 1.2 Laboratorio: Hello Bucket

Vamos a crear el bucket S3 para guardar las imágenes de los productos de CloudMart.

### Paso 1: Inicializar Proyecto
```bash
mkdir cloudmart-infra && cd cloudmart-infra
pulumi new aws-typescript
```
*(Sigue el wizard: project name: `cloudmart`, stack: `dev`, region: `us-east-1`)*.

### Paso 2: Código TypeScript (`index.ts`)
Abre `index.ts`. Verás que importamos una librería `@pulumi/aws` como si fuera cualquier librería de Node.js.

```typescript
import * as pulumi from "@pulumi/pulumi";
import * as aws from "@pulumi/aws";

// Crear un Bucket de S3
const imagesBucket = new aws.s3.Bucket("cloudmart-images", {
    tags: {
        Environment: "Dev",
        Project: "CloudMart"
    }
});

// Exportar el nombre del bucket (Output)
export const bucketName = imagesBucket.id;
```

### Paso 3: Desplegar (Deploy)
1.  `pulumi up`.
2.  Pulumi te mostrará una "Preview" (como el `terraform plan`).
3.  Selecciona `yes`.
4.  Al final, verás en la consola `bucketName: "cloudmart-images-xxxx..."`.

### Paso 4: Modificar
Añade un archivo dentro del bucket usando código.

```typescript
const catImage = new aws.s3.BucketObject("logo", {
    bucket: imagesBucket.id, // Referencia al objeto anterior
    content: "esto-es-una-imagen-falsa-base64",
    key: "logo.png"
});
```
Ejecuta `pulumi up` de nuevo.

## 🏗️ Gestión en Producción (Production Management)

1.  **State Backend:**
    *   Por defecto, Pulumi guarda el estado en `app.pulumi.com` (SaaS). Es gratis para individuos y muy cómodo.
    *   Para empresas con requisitos de privacidad estrictos, puedes hacer `pulumi login --local` o `pulumi login s3://mi-bucket-estado` para guardar el estado en tu propia nube, igual que Terraform.
2.  **Secretos (Secrets):**
    *   Pulumi cifra los secretos por defecto. Si haces `pulumi config set --secret dbPassword supersecreto`, el valor se guarda encriptado en el archivo `Pulumi.dev.yaml`. Nunca se sube texto plano a Git.

## 🚫 Errores Comunes (Common Errors)

1.  **"Missing region"**
    *   **Causa:** No seleccionaste región al hacer `pulumi new`.
    *   **Solución:** `pulumi config set aws:region us-east-1`.

2.  **TypeScript Errors**
    *   Al ser un lenguaje real, si te equivocas en un tipo (string vs number), el compilador (tsc) te grita antes incluso de ejecutar `pulumi up`.
    *   **Solución:** Aprovecha el Intellisense de VS Code. Ctrl+Espacio te dice exactamente qué propiedades acepta el Bucket.
