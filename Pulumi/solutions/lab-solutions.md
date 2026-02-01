# Soluciones de Laboratorios: Pulumi

Aquí tienes el código de referencia para los ejercicios de cada módulo.

---

## Módulo 1: Hello Bucket (`index.ts`)

```typescript
import * as pulumi from "@pulumi/pulumi";
import * as aws from "@pulumi/aws";

// 1. Create Bucket
const imagesBucket = new aws.s3.Bucket("cloudmart-images", {
    tags: { Environment: "Dev" }
});

// 2. Upload Object
const logo = new aws.s3.BucketObject("logo", {
    bucket: imagesBucket.id,
    content: "base64-content...",
    key: "logo.png"
});

// 3. Export
export const bucketName = imagesBucket.id;
```

---

## Módulo 2: Stacks y Config (`index.ts`)

```typescript
import * as pulumi from "@pulumi/pulumi";
import * as aws from "@pulumi/aws";

const config = new pulumi.Config();
const versioning = config.requireBoolean("versioning");

const bucket = new aws.s3.Bucket(`cloudmart-${pulumi.getStack()}`, {
    versioning: { enabled: versioning }
});

export const bucketName = bucket.id;
```

---

## Módulo 3: Static Website Component (`website.ts`)

```typescript
import * as pulumi from "@pulumi/pulumi";
import * as aws from "@pulumi/aws";

export class StaticWebsite extends pulumi.ComponentResource {
    public readonly url: pulumi.Output<string>;

    constructor(name: string, args: { content: string }, opts?: pulumi.ComponentResourceOptions) {
        super("custom:x:StaticWebsite", name, {}, opts);

        const bucket = new aws.s3.Bucket(`${name}-bucket`, {
            website: { indexDocument: "index.html" }
        }, { parent: this });

        new aws.s3.BucketObject(`${name}-index`, {
            bucket: bucket, key: "index.html", content: args.content, contentType: "text/html"
        }, { parent: this });

        this.url = bucket.websiteEndpoint;
        this.registerOutputs({ url: this.url });
    }
}
```
