# ToDo API – Lambda + DynamoDB

## Descripción

Este proyecto consiste en un **API REST** con dos endpoints usando **AWS Lambda, DynamoDB y API Gateway**:

1. **LambdaCreateToDo** → crea o actualiza un registro en la tabla `tablas`.
2. **LambdaGetToDo** → obtiene todos los registros de la tabla `tablas`.

Se utiliza **política IAM separada para actualización/creación (`UpdateToDoPolicy`)** y otra para lectura (`GetToDoPolicy`) para mayor seguridad.

---

## Requisitos

* Cuenta de AWS con permisos para Lambda, DynamoDB, API Gateway y IAM.
* Node.js 18+ para desarrollo local (opcional).
* AWS CLI opcional.

---

## 1️⃣ Crear la tabla DynamoDB

**Consola:**

1. DynamoDB → Create table
2. Configurar:

| Campo         | Valor         |
| ------------- | ------------- |
| Table name    | `tablas`      |
| Partition key | `id` (String) |
| Billing mode  | On-demand     |

3. Crear tabla.

**Opcional CLI:**

```bash
aws dynamodb create-table \
    --table-name tablas \
    --attribute-definitions AttributeName=id,AttributeType=S \
    --key-schema AttributeName=id,KeyType=HASH \
    --billing-mode PAY_PER_REQUEST \
    --region us-east-1
```

---

## 2️⃣ Crear políticas IAM

**Políticas:**

* **UpdateToDoPolicy** → permisos `dynamodb:UpdateItem` sobre tabla `tablas` (crea o actualiza registros).
* **GetToDoPolicy** → permisos `dynamodb:Scan` sobre tabla `tablas`.

**Ejemplo JSON – UpdateToDoPolicy**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["dynamodb:UpdateItem"],
      "Resource": "arn:aws:dynamodb:us-east-1:<ACCOUNT_ID>:table/tablas"
    }
  ]
}
```

**Ejemplo JSON – GetToDoPolicy**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["dynamodb:Scan"],
      "Resource": "arn:aws:dynamodb:us-east-1:<ACCOUNT_ID>:table/tablas"
    }
  ]
}
```

---

## 3️⃣ Crear Lambdas

**LambdaCreateToDo** (POST/Update)

* Runtime: Node.js 18.x
* Asignar rol con **UpdateToDoPolicy**
* Código de ejemplo: función que valida `titulo` y crea o actualiza el registro con `id` y `completada: false` por defecto.

**LambdaGetToDo** (GET)

* Runtime: Node.js 18.x
* Asignar rol con **GetToDoPolicy**
* Código de ejemplo: función que devuelve todos los registros (`ScanCommand`).

---

## 4️⃣ Configurar API Gateway

* Crear HTTP API → `todo-api`
* Agregar ruta `/todo`:

| Método | Lambda           |
| ------ | ---------------- |
| POST   | LambdaCreateToDo |
| GET    | LambdaGetToDo    |

* Desplegar API y copiar la URL.

**Pruebas:**

```http
POST https://<API_GATEWAY>/todo
Body: { "titulo": "Aprender Lambda" }

GET https://<API_GATEWAY>/todo
```

---

## 5️⃣ Consideraciones

* `titulo` es obligatorio al crear/actualizar un registro.
* `completada` se establece por defecto en `false`.
* Cada Lambda tiene permisos mínimos necesarios para la acción que realiza.
* Puedes hacer todo esto por consola o usando **AWS CLI**, según prefieras.
