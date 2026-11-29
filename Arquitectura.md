# Arquitectura

La aplicación tiene tres servicios que corren como contenedores con Docker Compose: el **frontend** (Next.js), la **API** (NestJS) y la **base de datos** (PostgreSQL). Las identificaciones de los clientes se guardan en un bucket **S3 privado**.

## Componentes

| Servicio | Tecnología | Puerto | Expuesto |
|---|---|---|---|
| `frontend` | Next.js 14 | 3000 | Sí, es la única entrada pública |
| `backend` | NestJS + TypeORM | 4000 | No, solo dentro de la red de Docker |
| `db` | PostgreSQL 16 | 5432 | No |

El navegador **nunca habla directo con la API**. Las páginas y las *server actions* de Next.js se ejecutan en el servidor y llaman a `http://backend:4000` por la red interna de Docker. Por eso la API no necesita CORS y no queda expuesta a internet.

## Diagrama en AWS

![Arquitectura de Chihuahueños en AWS](images/arquitectura-aws.png)

*Da clic en la imagen para verla en tamaño completo.*

## Flujo de una compra

```mermaid
sequenceDiagram
    actor U as Cliente
    participant F as frontend (Next.js)
    participant B as backend (NestJS)
    participant D as PostgreSQL
    U->>F: Toca un asiento
    F->>B: POST /tickets/reserve
    B->>D: Transacción + bloqueo de los asientos
    D-->>B: Asiento libre
    B-->>F: Apartado hasta reservedUntil
    U->>F: Comprar
    F->>B: POST /tickets/purchase
    B->>D: Bloquea, valida que sigan apartados y crea los boletos
    B-->>F: Boletos creados
```

## Seguridad

- **Contraseñas** guardadas con bcrypt; la columna no se devuelve en las consultas.
- **Sesión** con un JWT de 7 días guardado en una cookie `httpOnly`, que el JavaScript del navegador no puede leer.
- **Roles** `Customer` y `Admin`, validados en cada endpoint con guards de NestJS.
- **Validación** de todo lo que entra a la API con `class-validator`; se rechazan los campos que no existen en el DTO.
- **Identificaciones** en un bucket privado. Solo se pueden ver con un enlace firmado que caduca en pocos minutos.
- **En AWS** no hay llaves de acceso: la instancia usa un rol IAM con permisos solo sobre el bucket, y únicamente está abierto el puerto 3000.
