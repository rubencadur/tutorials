# Módulo 2: Stacks y Configuración

CloudMart necesita un entorno de `dev` para romper cosas y uno de `prod` para ganar dinero.

## 2.1 Conceptos (Concepts)

### Stacks (Pilas)
En Pulumi, un **Stack** es una instancia independiente de tu código.
*   Código: `index.ts` (La plantilla).
*   Stack Dev: `Pulumi.dev.yaml` (Configuración A) -> Crea recursos A.
*   Stack Prod: `Pulumi.prod.yaml` (Configuración B) -> Crea recursos B.

> **Analogía: Universos Paralelos**
> *   Tú eres el dios creador. Escribes las "Leyes de la Física" (`index.ts`).
> *   En el Universo A (Dev), la gravedad es baja (Instancias pequeñas).
> *   En el Universo B (Prod), la gravedad es alta (Instancias grandes).
> *   Pero las leyes (el código) son las mismas.

## 2.2 Laboratorio: Parametrizando CloudMart

Vamos a hacer que el tamaño de nuestros recursos dependa del Stack.

### Paso 1: Configurar Variables
Usa el objeto `pulumi.Config`.

```typescript
// index.ts
import * as pulumi from "@pulumi/pulumi";
import * as aws from "@pulumi/aws";

const config = new pulumi.Config();
const versioningEnabled = config.requireBoolean("versioning"); // Obligatorio
const envName = pulumi.getStack(); // "dev" o "prod"

const bucket = new aws.s3.Bucket(`cloudmart-${envName}`, {
    versioning: {
        enabled: versioningEnabled
    }
});

export const bucketName = bucket.id;
```

### Paso 2: Crear Stacks
Ya tenemos el stack `dev` (creado en el módulo 1). Vamos a configurarlo.
```bash
pulumi config set versioning true
```
Esto crea/edita el archivo `Pulumi.dev.yaml`.

Ahora creamos producción:
```bash
pulumi stack init prod
pulumi config set versioning true
pulumi config set aws:region us-west-2 # Prod vive en otra región
```

### Paso 3: Desplegar ambos
1.  `pulumi stack select dev` -> `pulumi up`. (Despliega en us-east-1).
2.  `pulumi stack select prod` -> `pulumi up`. (Despliega en us-west-2).

¡Tienes dos infraestructuras aisladas gestionadas por el mismo `index.ts`!

## 🏗️ Gestión en Producción (Production Management)

1.  **Nombres Predecibles:**
    *   Pulumi añade un sufijo aleatorio a los recursos (ej: `bucket-81726a`) para evitar colisiones ("Auto-naming").
    *   En producción, a veces necesitas nombres exactos. Usa la propiedad `bucket: "mi-nombre-exacto"` en las opciones del recurso, pero cuidado con las colisiones.
2.  **Tagging Automático:**
    *   Usa `pulumi.registerStackTransformation` para inyectar tags (CostCenter, Owner) a TODOS los recursos del stack automáticamente. ¡Poder de programación!

## 🚫 Errores Comunes (Common Errors)

1.  **"Config value not found"**
    *   Intentas hacer `pulumi up` en un stack nuevo pero olvidaste hacer `pulumi config set ...`.
    *   **Solución:** Usa `config.get("val") || "default"` para valores opcionales, o asegúrate de configurar los obligatorios.

2.  **Conflictos de Nombres S3**
    *   Los nombres de Bucket S3 son globales. Si en `dev` llamas al bucket "cloudmart-data", en `prod` no puedes llamarlo igual.
    *   **Solución:** Incluye siempre el nombre del stack en el nombre del recurso: `` `cloudmart-data-${pulumi.getStack()}` ``.
