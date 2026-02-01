# Módulo 3: Component Resources (Abstracciones)

El equipo de marketing quiere lanzar 50 landing pages para campañas. No vamos a copiar y pegar 50 veces el código del S3. Vamos a crear una Clase.

## 3.1 Conceptos (Concepts)

### ComponentResource
Es el concepto más potente de Pulumi. Te permite agrupar varios recursos de nube (S3 + Policy + WebsiteConfig) en una sola clase lógica (`StaticWebsite`).
Es equivalente a los **Módulos** de Terraform, pero con herencia, métodos y tipos fuertes.

> **Analogía: La Caja Negra de LEGO**
> *   En lugar de darte 50 piezas sueltas (CustomResource).
> *   Te doy una **Estrella de la Muerte** ya medio montada (ComponentResource). Tú solo la pones en la mesa. Dentro tiene miles de piezas, pero tú solo ves un objeto.

## 3.2 Laboratorio: La Clase `StaticWebsite`

Vamos a refactorizar. Crea un archivo `website.ts`.

### Paso 1: Definir el Componente (`website.ts`)

```typescript
import * as pulumi from "@pulumi/pulumi";
import * as aws from "@pulumi/aws";

// Definimos la interfaz de lo que acepta nuestro componente
interface WebsiteArgs {
    indexContent: string;
}

export class StaticWebsite extends pulumi.ComponentResource {
    public readonly bucketName: pulumi.Output<string>;
    public readonly url: pulumi.Output<string>;

    constructor(name: string, args: WebsiteArgs, opts?: pulumi.ComponentResourceOptions) {
        super("custom:x:StaticWebsite", name, {}, opts);

        // 1. Crear Bucket
        const bucket = new aws.s3.Bucket(`${name}-bucket`, {
            website: { indexDocument: "index.html" }
        }, { parent: this }); // Importante: 'parent: this' para que Pulumi sepa que pertenece a este componente

        // 2. Subir HTML
        new aws.s3.BucketObject(`${name}-index`, {
            bucket: bucket,
            key: "index.html",
            content: args.indexContent,
            contentType: "text/html",
        }, { parent: this });

        // 3. Exponer Outputs
        this.bucketName = bucket.id;
        this.url = bucket.websiteEndpoint;
        
        // 4. Registrar outputs
        this.registerOutputs({
            bucketName: this.bucketName,
            url: this.url
        });
    }
}
```

### Paso 2: Usarlo en `index.ts` (Instanciación)

```typescript
import { StaticWebsite } from "./website";

// Campaña Black Friday
const blackFriday = new StaticWebsite("black-friday", {
    indexContent: "<h1>Ofertas Black Friday!</h1>"
});

// Campaña Navidad
const navidad = new StaticWebsite("navidad", {
    indexContent: "<h1>Ho Ho Ho</h1>"
});

export const bfUrl = blackFriday.url;
export const navUrl = navidad.url;
```

### Paso 3: Desplegar
`pulumi up`. Verás en el árbol de vista previa cómo `black-friday` contiene dentro su bucket y objeto.

## 🏗️ Gestión en Producción (Production Management)

1.  **Packages NPM:**
    *   Este `StaticWebsite` es solo un archivo TS. Puedes empaquetarlo como una librería NPM (`@cloudmart/infra-lib`) y publicarlo en tu registro privado.
    *   Así, todos los equipos de la empresa instalan tu librería y crean infraestructura estándar (`new StandardDatabase()`) sin saber cómo funciona AWS por debajo. ¡Platform Engineering puro!

## 🚫 Errores Comunes (Common Errors)

1.  **"Resource leaked" (Parenting)**
    *   Si olvidas `{ parent: this }` al crear los recursos hijos, Pulumi los creará visualmente *fuera* del componente en el árbol. Funciona igual, pero mancha el grafo visual.
    
2.  **Referencia circular**
    *   Si intentas pasar el output de A como input de B, y el output de B como input de A. Pulumi se bloqueará intentando resolver la dependencia.
