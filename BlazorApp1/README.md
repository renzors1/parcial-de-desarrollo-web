# EntreLíneas - Frontend (Blazor)

Interfaz web de **EntreLíneas**, una librería digital con gestión de licencias DRM. Este proyecto consume las APIs del backend en JHipster para manejar el catálogo, las compras, la lectura de libros y el control de acceso por roles mediante JWT.

## Requisitos previos

* Visual Studio (con soporte para .NET 10) o .NET SDK 10 instalado.
* Tener el **Backend de JHipster** ejecutándose previamente en `http://localhost:9999`.

## Cómo ejecutar el proyecto

### Opción 1: Desde Visual Studio (Recomendada)
1. Abre la carpeta raíz del proyecto y haz doble clic en el archivo de solución `.slnx`.
2. Espera a que Visual Studio restaure los paquetes NuGet automáticamente.
3. Presiona el botón verde **https** (o la tecla `F5`) en la barra superior para compilar y abrir la web en el navegador.

### Opción 2: Desde la terminal
1. Abre una consola dentro de la carpeta `BlazorApp1`.
2. Ejecuta el comando `dotnet run`.
3. Abre el navegador en `http://localhost:5021`.

## Funcionalidades principales

* **Autenticación y seguridad:** Inicio de sesión conectado al backend con generación de JWT, cierre de sesión y protección de rutas según el rol del usuario.
* **Vista de Lector:** Exploración del catálogo de libros, carrito de compras, aplicación de cupones de descuento, historial de libros adquiridos y acceso al lector digital.
* **Panel de Administrador:** Gestión completa de libros, parámetros del catálogo (idiomas, categorías y editoriales), licencias DRM, promociones, ventas, usuarios y calificaciones.

## Credenciales de prueba

| Rol | Usuario | Contraseña | Permisos principales |
| :--- | :--- | :--- | :--- |
| Administrador | `admin` | `admin` | Acceso total al panel administrativo y gestión del catálogo |
| Lector | `carlos.mendoza` | `carlos123` | Catálogo, carrito, cupones, compras y lectura de libros |
| Lector | `ana.torres` | `ana123` | Catálogo, carrito, cupones, compras y lectura de libros |
| Lector (Demo) | `user` | `user` | Cuenta básica de prueba para explorar y comprar libros |

*Nota: También es posible crear una cuenta nueva directamente desde la opción de registro en la pantalla de inicio.*