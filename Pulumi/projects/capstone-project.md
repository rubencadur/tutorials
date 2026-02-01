# 🏆 Proyecto Final (Capstone): "The Serverless Shop"

CloudMart va en serio. Necesitamos una API real.
Vamos a combinar **Lambda**, **API Gateway** y **DynamoDB** usando Pulumi.
Y lo mejor: definiremos el código de la Lambda **en línea** dentro del mismo programa de Pulumi (Funciones Callback).

## El Escenario
Queremos una URL que, al visitarla, cuente cuántas visitas ha tenido y lo guarde en base de datos.

## Requisitos del Desafío

### 1. Base de Datos (DynamoDB)
Crea una tabla `hits` con una clave primaria `id`.

### 2. Lambda (Function)
Usa `aws.lambda.CallbackFunction` para definir el código Node.js inline.
*   Debe leer el contador actual de DynamoDB.
*   Incrementarlo.
*   Devolver un JSON `{ "count": 5 }`.
*   *Pista:* No olvides dar permisos a la Lambda para escribir en Dynamo (Role Policy).

### 3. API Gateway (Public Access)
Crea una ruta `/` que dispare la Lambda.

## Entregables
1.  Archivo `index.ts` completo.
2.  Debe exportar la URL de la API.

---
¿Atascado? Las soluciones están en `../solutions/capstone-solution.md`. Verás lo mágico que es escribir infraestructura y código de aplicación en el mismo archivo.
