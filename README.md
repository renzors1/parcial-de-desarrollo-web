# EntreLíneas - Backend (JHipster y Spring Boot)

Servidor central, API REST y base de datos embebida del sistema **EntreLíneas** (librería digital con gestión de licencias DRM). Expone los servicios consumidos por el frontend en Blazor y gestiona la autenticación y autorización mediante JWT.

## Requisitos previos

- **Java JDK 17 o 21** instalado y configurado en el sistema.

## Cómo ejecutar el proyecto

1. Abre una terminal en la carpeta raíz del proyecto backend.
2. Ejecuta el comando correspondiente a tu sistema operativo:
   - En Windows: `.\mvnw.cmd`
   - En Mac o Linux: `./mvnw`
3. Espera a que termine de compilar y aparezca el mensaje indicando que la aplicación ya está activa.

## Rutas y recursos principales

- **Servidor y API Backend:** `http://localhost:9999`
- **Consola de Base de Datos (H2):** `http://localhost:9999/h2-console`
- **Modelo de Base de Datos:** El archivo `esquema.jdl` contiene todas las entidades y relaciones del proyecto (puede visualizarse en `https://start.jhipster.tech/jdl-studio/`).

## Credenciales de prueba

| Rol           | Usuario          | Contraseña  | Permisos principales                                                                                |
| :------------ | :--------------- | :---------- | :-------------------------------------------------------------------------------------------------- |
| Administrador | `admin`          | `admin`     | Acceso total (libros, parámetros del catálogo, licencias DRM, promociones, ventas y calificaciones) |
| Lector        | `carlos.mendoza` | `carlos123` | Catálogo, carrito, compras y lectura                                                                |
| Lector        | `ana.torres`     | `ana123`    | Catálogo, carrito, compras y lectura                                                                |
| Lector (Demo) | `user`           | `user`      | Cuenta básica de prueba para catálogo, compras y lectura                                            |

_Nota: También es posible registrar nuevos usuarios directamente desde la pantalla de registro del frontend._
