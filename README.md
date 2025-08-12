# WebApiOrdenes

Este proyecto es una API web desarrollada en ASP.NET Framework 4.6.2 para la gestión de órdenes. Proporciona endpoints para crear, consultar y administrar órdenes mediante controladores RESTful.

## Características

- API REST para operaciones CRUD de órdenes.
- Arquitectura basada en controladores y repositorios.
- Uso de modelos y DTOs para la transferencia de datos.
- Ejemplo de integración con servicios y lógica de negocio.

## Estructura del proyecto

- **Controllers**: Lógica de los endpoints (`OrdenesController`, `ValuesController`, `HomeController`).
- **Models**: Definición de entidades y DTOs (`Orden`, `Dtos`).
- **Services**: Acceso a datos y lógica de negocio (`OrdenRepository`).

## Requisitos

- .NET Framework 4.6.2
- Visual Studio 2022

## Ejecución

1. Clona el repositorio.
2. Abre la solución en Visual Studio 2022.
3. Restaura los paquetes NuGet si es necesario.
4. Ejecuta el proyecto (`F5`).

## Endpoints principales

- `GET /api/ordenes` - Lista todas las órdenes.
- `POST /api/ordenes` - Crea una nueva orden.
- `GET /api/ordenes/{id}` - Consulta una orden por ID.
- `PUT /api/ordenes/{id}` - Actualiza una orden existente.
- `DELETE /api/ordenes/{id}` - Elimina una orden.

## Licencia

Este proyecto se distribuye bajo la licencia MIT.