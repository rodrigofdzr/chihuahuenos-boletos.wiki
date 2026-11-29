# Venta de asientos

El reto principal del sistema es que **dos personas no compren el mismo asiento**, aunque lo toquen al mismo tiempo.

## Estados de un asiento

```mermaid
stateDiagram-v2
    [*] --> available
    available --> reserved: el cliente lo toca (reserve)
    reserved --> available: lo suelta (release)
    reserved --> available: pasan 5 minutos sin pagar
    reserved --> sold: paga (purchase)
    sold --> [*]
```

## Cómo se evita la doble venta

1. **Apartado al tocar el asiento.** El frontend llama a `POST /tickets/reserve` en cuanto el cliente toca un asiento, no hasta que paga.
2. **Transacción con bloqueo.** El backend abre una transacción y lee los asientos con un bloqueo pesimista (`lock: { mode: 'pessimistic_write' }` en TypeORM, que en PostgreSQL es `SELECT ... FOR UPDATE`).
3. **El segundo espera.** Si dos clientes piden el mismo asiento al mismo tiempo, PostgreSQL hace esperar al segundo hasta que termine la transacción del primero. Cuando el segundo por fin lee el asiento, ya aparece apartado y recibe un **409**: *"El asiento 12 ya fue tomado por otra persona"*.
4. **El apartado caduca.** Dura 5 minutos (`reservedUntil`). Si el cliente no paga, el asiento vuelve a contar como libre.
5. **Compra con el mismo bloqueo.** `POST /tickets/purchase` vuelve a bloquear los asientos y confirma que **siguen apartados a nombre del mismo cliente**. Si el apartado venció y otra persona lo tomó, la compra se rechaza.
6. **Última defensa en la base de datos.** La relación `Ticket → Seat` es uno a uno, así que aunque hubiera un error en el código, PostgreSQL no aceptaría dos boletos para el mismo asiento.

```mermaid
sequenceDiagram
    actor A as Cliente A
    actor B as Cliente B
    participant API as backend
    participant DB as PostgreSQL
    A->>API: reserve asiento 12
    B->>API: reserve asiento 12
    API->>DB: BEGIN · bloquea asiento 12 (A)
    API->>DB: BEGIN · bloquea asiento 12 (B), espera...
    API->>DB: A: marca reserved · COMMIT
    DB-->>API: B: ahora lee el asiento, ya está reserved
    API-->>A: 200 apartado hasta 12:05
    API-->>B: 409 ya fue tomado por otra persona
```

## Otros detalles

- Los asientos se bloquean **siempre en el mismo orden** (por `seatId`). Así dos compras de varios asientos no se quedan esperándose una a la otra (*deadlock*).
- Todos los asientos de una petición deben ser de **la misma salida**, y se aceptan máximo 10.
- El mapa de asientos se **refresca cada 5 segundos**, así que cada cliente ve lo que apartan los demás sin recargar la página.
- Liberar un asiento solo funciona para quien lo apartó.
