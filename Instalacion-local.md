# Instalación local

## Requisitos

- Docker y Docker Compose
- Opcional para subir identificaciones: un bucket S3 privado y un usuario IAM con `s3:PutObject` y `s3:GetObject` sobre ese bucket

## Con Docker (recomendado)

```bash
git clone https://github.com/rodrigofdzr/chihuahuenos-boletos.git
cd chihuahuenos-boletos
cp .env.example .env    # llena las variables de AWS si vas a subir identificaciones
docker compose up --build
```

| Servicio | URL |
|---|---|
| Aplicación | http://localhost:3000 |
| API | http://localhost:4000 |
| Documentación de la API (Swagger) | http://localhost:4000/api |

La primera vez que arranca, la API crea:

- El usuario administrador definido en `ADMIN_EMAIL` y `ADMIN_PASSWORD`
- Cuatro rutas, cada una con tres salidas: Oaxaca → Puebla, Chihuahua → Nuevo León, Baja California Norte → Baja California Sur y Chihuahua → CDMX

Sin las variables de AWS todo funciona excepto subir la identificación.

## Variables de entorno

| Variable | Para qué sirve | Valor por defecto |
|---|---|---|
| `DB_USER`, `DB_PASSWORD`, `DB_NAME` | Credenciales de PostgreSQL | `postgres` / `postgres` / `chihuahuenos` |
| `JWT_KEY` | Llave para firmar las sesiones. **Cámbiala en producción** | `cambia-esta-llave-en-produccion` |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Administrador que se crea al arrancar | `admin@chihuahuenos.com` / `admin12345` |
| `AWS_REGION` | Región del bucket | `us-east-2` |
| `AWS_BUCKET` | Bucket privado de las identificaciones | vacío |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | Llaves de un usuario IAM. Si se dejan vacías, se usa el rol IAM de la máquina | vacío |

## Sin Docker (para desarrollar)

Necesitas Node.js 22 y PostgreSQL corriendo en `localhost:5432` con una base llamada `chihuahuenos`.

```bash
cd backend && npm install && npm run start:dev    # API en el puerto 4000
cd frontend && npm install && npm run dev         # aplicación en el puerto 3000
```

TypeORM crea y actualiza las tablas automáticamente (`synchronize: true`).
