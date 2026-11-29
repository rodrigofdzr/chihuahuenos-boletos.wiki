# API

API REST hecha con NestJS. La documentación interactiva (Swagger) está en `http://localhost:4000/api` cuando corres el proyecto en local. En AWS el puerto 4000 no es público.

## Autenticación

`POST /auth/login` regresa un token JWT válido por 7 días. Se envía en cada petición protegida:

```
Authorization: Bearer <token>
```

| Nivel | Quién puede usarlo |
|---|---|
| Público | Cualquiera, sin token |
| Cliente | Usuarios con rol `Customer` o `Admin` |
| Admin | Solo usuarios con rol `Admin` |

## Endpoints

### Usuarios e identidad

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| POST | `/auth/signup` | Público | Crea una cuenta de cliente |
| POST | `/auth/login` | Público | Inicia sesión y regresa `{ token }` |
| GET | `/auth/me` | Cliente | Datos del usuario actual |
| POST | `/auth/identity` | Cliente | Sube la INE o el pasaporte (campo `file`: JPG, PNG o PDF, máximo 5 MB) |
| GET | `/auth/identity/pending` | Admin | Usuarios con documento sin verificar |
| GET | `/auth/identity/:userId` | Admin | Regresa `{ url }`, un enlace temporal de S3 para ver el documento |
| PATCH | `/auth/identity/:userId/verify` | Admin | Marca la identidad como verificada |

### Rutas

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/routes` | Público | Lista de rutas |
| GET | `/routes/:id` | Público | Una ruta |
| POST | `/routes` | Admin | Crea una ruta |
| PATCH | `/routes/:id` | Admin | Edita una ruta |
| DELETE | `/routes/:id` | Admin | Borra una ruta sin salidas |

### Salidas

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/trips?routeId=1` | Público | Próximas salidas de una ruta, con asientos totales y libres |
| GET | `/trips/:id` | Cliente | Detalle de la salida con el mapa de asientos |
| POST | `/trips` | Admin | Crea una salida y todos sus asientos |
| DELETE | `/trips/:id` | Admin | Borra una salida sin boletos vendidos |

### Boletos

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| POST | `/tickets/reserve` | Cliente | Aparta asientos durante 5 minutos |
| POST | `/tickets/release` | Cliente | Libera asientos que apartó el mismo usuario |
| POST | `/tickets/purchase` | Cliente | Compra asientos apartados a su nombre |
| GET | `/tickets/me` | Cliente | Boletos del usuario, del más reciente al más antiguo |

Los tres `POST` de boletos reciben entre 1 y 10 asientos de la misma salida:

```json
{ "seatIds": [12, 13] }
```

## Ejemplos

**Registro**

```bash
curl -X POST http://localhost:4000/auth/signup \
  -H 'Content-Type: application/json' \
  -d '{"userEmail":"cliente@gmail.com","userPassword":"password123","userFullName":"Juan Pérez"}'
```

La contraseña debe tener al menos 8 caracteres.

**Crear una salida** (admin)

```bash
curl -X POST http://localhost:4000/trips \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"routeId":1,"tripDeparture":"2026-12-24T08:00:00-06:00","tripSeats":40}'
```

`tripSeats` acepta de 1 a 60 asientos.

**Mapa de asientos**: cada asiento de `GET /trips/:id` trae un `seatState` calculado para quien consulta:

| `seatState` | Significado |
|---|---|
| `available` | Libre |
| `mine` | Apartado por ti; incluye `reservedUntil` |
| `taken` | Vendido o apartado por otra persona |

## Errores

| Código | Cuándo |
|---|---|
| 400 | Datos inválidos, campos que no existen o archivo con un formato no permitido |
| 401 | Sin token, token vencido o correo o contraseña incorrectos |
| 403 | El rol del usuario no tiene permiso |
| 404 | La ruta, la salida, el asiento o el documento no existe |
| 409 | El correo ya está registrado, el asiento ya lo tomó otra persona, el apartado venció, o se intenta borrar una ruta con salidas o una salida con boletos vendidos |
