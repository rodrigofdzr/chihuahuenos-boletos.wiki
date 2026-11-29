# Despliegue en AWS

La aplicación corre en una sola instancia EC2 con Docker Compose, en la región **us-east-2 (Ohio)**.

## Recursos

| Recurso | Configuración | Para qué |
|---|---|---|
| EC2 | t3.small (2 vCPU, 2 GB), Ubuntu 24.04, créditos de CPU en modo *standard* | Corre los tres contenedores |
| EBS | gp3 de 20 GB, cifrado | Disco de la instancia y datos de PostgreSQL |
| Security group | Entrada solo TCP 3000 | La API y la base de datos no son accesibles desde internet |
| S3 | Bucket privado con el acceso público bloqueado | `identities/` (INE y pasaportes) y `deploy/` (paquete del código) |
| Rol IAM | `s3:GetObject` y `s3:PutObject` sobre el bucket, más `AmazonSSMManagedInstanceCore` | Da credenciales temporales a la instancia, sin llaves de acceso |
| Systems Manager | Session Manager | Entrar a la instancia sin abrir SSH |

La instancia usa **IMDSv2** con `HttpPutResponseHopLimit=2`, para que el contenedor del backend pueda obtener las credenciales del rol.

## Cómo se instaló

Al crear la instancia, un script de *user data*:

1. Crea 2 GB de swap, porque compilar Next.js con 2 GB de RAM no alcanza.
2. Pone la zona horaria `America/Mexico_City`.
3. Instala Docker con el script oficial.
4. Descarga el código en `/opt/chihuahuenos`.
5. Escribe el `.env` con secretos aleatorios (`JWT_KEY`, contraseña de la base de datos y del administrador), sin llaves de AWS.
6. Ejecuta `docker compose up -d --build`.

La primera compilación tarda unos 10 minutos en una t3.small.

## Entrar a la instancia

No hay SSH. Se entra desde la consola de AWS (**EC2 → la instancia → Conectar → Session Manager**) o desde la terminal:

```bash
aws ssm start-session --target <id-de-la-instancia> --region us-east-2
```

## Actualizar la aplicación

Dentro de la instancia:

```bash
sudo -i
cd /opt/chihuahuenos
git pull
docker compose up -d --build
```

El `.env` no está en el repositorio, así que `git pull` no lo toca.

## Comandos útiles

```bash
docker compose ps                  # estado de los contenedores
docker compose logs -f backend     # registros de la API
docker compose restart frontend    # reiniciar un servicio
```

## Costos

La cuenta usa el plan gratuito de AWS con créditos. La t3.small consume unos **15 USD al mes** de créditos mientras está encendida; el disco y S3 cuestan centavos.

- **Detener** la instancia deja de cobrar la parte de cómputo, pero **la IP pública cambia** al volver a encenderla.
- Una IP elástica fija la dirección y cuesta unos 3.6 USD al mes.

## Pendiente para producción real

- Dominio y HTTPS, por ejemplo con Caddy o un balanceador con certificado de ACM.
- Respaldos de la base de datos, o migrarla a Amazon RDS.
- Reemplazar `synchronize: true` de TypeORM por migraciones.
