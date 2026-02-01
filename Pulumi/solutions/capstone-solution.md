# Solución Proyecto Final: The Serverless Shop

Esta solución usa la librería de alto nivel `awsx` y `aws.lambda.CallbackFunction` para máxima expresividad.
Nota cómo pasamos la **tabla** (recurso infra) dentro del **código lambda** (código app) directamente. Pulumi se encarga de serializar las credenciales. magia.

```typescript
import * as pulumi from "@pulumi/pulumi";
import * as aws from "@pulumi/aws";
import * as awsx from "@pulumi/awsx"; // Librería Crosswalk (Helpers avanzados)

// 1. Base de Datos
const table = new aws.dynamodb.Table("hits-table", {
    attributes: [{ name: "id", type: "S" }],
    hashKey: "id",
    billingMode: "PAY_PER_REQUEST",
});

// 2. Definir la función Lambda y API Gateway (todo junto con awsx)
const api = new awsx.classic.apigateway.API("cloudmart-api", {
    routes: [
        {
            path: "/",
            method: "GET",
            // Esta función se serializa y sube a AWS automáticamente
            eventHandler: async (event) => {
                const AWS = require("aws-sdk"); // Disponible en el runtime de Lambda
                const client = new AWS.DynamoDB.DocumentClient();
                
                // Leemos el nombre de la tabla desde el closure de JavaScript!
                const tableName = table.name.get(); 

                // Lógica tonta: Incrementar contador
                await client.update({
                    TableName: tableName,
                    Key: { id: "count" },
                    UpdateExpression: "ADD hits :val",
                    ExpressionAttributeValues: { ":val": 1 },
                }).promise();

                return {
                    statusCode: 200,
                    body: JSON.stringify({ message: "Hello CloudMart!", hits: "Check DB" }),
                };
            },
        },
    ],
});

// 3. Exportar URL
export const url = api.url;
```

**Nota:** Para que esto funcione, Pulumi crea automáticamente los Roles de IAM necesarios para que la Lambda pueda hablar con esa DynamoDB específica. ¡Ahorra horas de configuración de IAM!
