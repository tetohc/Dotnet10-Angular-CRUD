# Dotnet10-Angular-CRUD

Ejemplo de arquitectura full-stack que implementa un CRUD de ventas centrado en buenas prácticas de desarrollo backend. 

### Tecnologías Utilizadas

* **Backend:** .NET 10, Entity Framework Core, SQL Server.
* **Frontend:** Angular 22, Bootstrap.
* **Documentación:** OpenAPI / Scalar para la descripción y prueba de endpoints.

### Características Principales

* **Lógica de Negocio Transaccional:** Flujo diseñado para la creación y eliminación de items en caliente antes del guardado definitivo, garantizando la integridad e inmutabilidad de las ventas una vez registradas en la base de datos.
* **Paginación desde el Servidor:** Implementación de paginación eficiente a nivel de API para optimizar el rendimiento y la transferencia de datos.
* **Manejo Global de Excepciones:** Middleware centralizado para la captura de errores, evitando fugas de información de infraestructura hacia el cliente.
* **Estandarización de Respuestas:** Formato de respuesta unificado y consistente para todas las peticiones de la API (éxitos y errores).
* **Validación de Datos:** Capa de validación estricta de entradas de datos con mensajes de error personalizados y claros para el usuario.

### Documentación de la API

La API cuenta con documentación interactiva generada con **Scalar**, que permite explorar y probar los endpoints de manera sencilla.

#### Endpoints principales
- **POST /api/Sales** : Registra una nueva venta en el sistema.  
- **GET /api/Sales** : Lista todas las ventas registradas con soporte de filtros y paginación.  
- **GET /api/Sales/{id}** : Obtiene una venta específica por su ID.  

#### Capturas de Pantalla

**Registrar una nueva venta (POST)**  
![Captura POST](https://raw.githubusercontent.com/tetohc/MediaResources/refs/heads/main/images/covers/dotnet10-ventas/registrar.png)

**Listado de ventas con paginación (GET)**  
![Captura GET](https://raw.githubusercontent.com/tetohc/MediaResources/refs/heads/main/images/covers/dotnet10-ventas/listado.png)

**Detalle de venta por ID (GET)**  
![Captura GET by ID](https://raw.githubusercontent.com/tetohc/MediaResources/refs/heads/main/images/covers/dotnet10-ventas/detalle.png)

### Nota
El repositorio incluye tanto el backend como el frontend.  
Se muestran capturas de la API, ya que el frontend fue diseñado con Bootstrap de manera sencilla para acompañar la arquitectura full-stack.
