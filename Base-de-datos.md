# Base de datos

PostgreSQL 16, manejado con TypeORM. Las tablas se crean automáticamente a partir de las entidades.

## Diagrama

```mermaid
erDiagram
    ROUTE ||--o{ TRIP : "tiene salidas"
    TRIP ||--|{ SEAT : "tiene asientos"
    SEAT ||--o| TICKET : "se vende una vez"
    USER ||--o{ TICKET : "compra"

    USER {
        uuid userId PK
        text userEmail UK
        text userPassword "bcrypt"
        text userFullName
        text userRoles "Customer, Admin"
        text identityDocument "llave en S3"
        boolean identityVerified
    }
    ROUTE {
        int routeId PK
        text routeOrigin
        text routeDestination
        float routePrice
    }
    TRIP {
        int tripId PK
        int routeId FK
        timestamptz tripDeparture
    }
    SEAT {
        int seatId PK
        int tripId FK
        int seatNumber
        text seatStatus "available, reserved, sold"
        uuid reservedBy
        timestamptz reservedUntil
    }
    TICKET {
        uuid ticketId PK
        int seatId FK "único"
        uuid userId
        float ticketPrice
        timestamptz ticketCreatedAt
    }
```

## Tablas

**user**: cuentas de clientes y administradores.
- `userPassword` se guarda con bcrypt y no se incluye en las consultas.
- `userRoles` puede ser `Customer`, `Admin` o ambos.
- `identityDocument` guarda la llave del archivo en S3, por ejemplo `identities/1732212345.pdf`, no el archivo.

**route**: origen, destino y precio por asiento.

**trip**: una salida de una ruta en una fecha y hora. Al crearla se generan todos sus asientos, numerados desde 1. Si se borra una salida, se borran sus asientos.

**seat**: cada asiento de una salida.
- `seatStatus`: `available` (libre), `reserved` (apartado) o `sold` (vendido).
- `reservedBy` y `reservedUntil` guardan quién lo apartó y hasta cuándo. Un apartado vencido cuenta como libre, sin que haga falta un proceso que lo limpie.

**ticket**: un boleto comprado. La relación con `seat` es **uno a uno**, así que la base de datos no permite dos boletos para el mismo asiento. `ticketPrice` guarda el precio al momento de la compra, por si después cambia el de la ruta.

## Datos iniciales

Al arrancar por primera vez se crean el administrador y estas rutas, cada una con tres salidas a las 8:00 (mañana, pasado mañana y en tres días):

| Origen | Destino | Precio |
|---|---|---|
| Oaxaca | Puebla | $650 |
| Chihuahua | Nuevo León | $1,200 |
| Baja California Norte | Baja California Sur | $1,500 |
| Chihuahua | CDMX | $1,800 |
