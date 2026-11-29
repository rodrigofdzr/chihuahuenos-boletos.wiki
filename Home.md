# Chihuahueños S.A. de C.V. · Boletos de autobús

Sistema web para comprar boletos de autobús entre estados de México. Los clientes eligen una ruta, apartan sus asientos en un mapa del autobús y los compran; el administrador da de alta rutas y salidas y verifica las identificaciones de los clientes.

**Demo en AWS:** http://18.224.136.201:3000

## Funcionalidades

| Cliente | Administrador |
|---|---|
| Registrarse e iniciar sesión | Todo lo del cliente |
| Ver rutas y próximas salidas con asientos libres | Crear rutas y salidas |
| Elegir asientos en el mapa del autobús (apartado de 5 minutos) | Revisar las identificaciones pendientes |
| Comprar y consultar *Mis boletos* | Ver el documento con un enlace temporal y marcarlo como verificado |
| Subir su INE o pasaporte | |

## Tecnologías

| Capa | Tecnología |
|---|---|
| Frontend | Next.js 14 (App Router, server actions), React 18, NextUI, Tailwind CSS |
| Backend | NestJS 12, TypeORM, JWT, bcrypt, class-validator, Swagger |
| Base de datos | PostgreSQL 16 |
| Archivos | Amazon S3 (bucket privado) con AWS SDK v3 |
| Infraestructura | Docker Compose sobre Amazon EC2, IAM, Systems Manager |

## Contenido

1. [[Arquitectura]]
2. [[Instalación local|Instalacion-local]]
3. [[Despliegue en AWS|Despliegue-en-AWS]]
4. [[API]]
5. [[Base de datos|Base-de-datos]]
6. [[Venta de asientos|Venta-de-asientos]]
7. [[Manual de usuario|Manual-de-usuario]]
