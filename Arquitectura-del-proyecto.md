## 1. Justificación de la Estructura de Carpetas (Arquitectura Hexagonal)
Implementamos una arquitectura limpia, específicamente la Arquitectura Hexagonal

En la estructura de carpetas implementamos lo siguiente: 

### `marketplace/domain/`
**Responsabilidad: El Núcleo del Negocio.**
- **Contenido:** Contiene las entidades y objetos de valor que modelan el problema. Aquí, las clases como `Producto`, `Servicio`, `Usuario` y `Consulta`.
- **Ejemplo:** La clase `Producto` en `domain/producto.py` valida que el precio sea positivo y que el nombre cumpla con una longitud mínima, reglas que son inherentes al concepto de "producto" en nuestro sistema.

### `marketplace/application/`
**Responsabilidad: Orquestación de Casos de Uso (Service Layer).**
- **Contenido:** Contiene los **Servicios** (`services.py`) y los **Comandos** (`Commands`). Los servicios orquestan el flujo de los casos de uso del sistema, como "Publicar un Producto" o "Registrar una Consulta".
- **Ejemplo:** `PublicacionService` recibe un `PublicarProductoCommand`, busca al vendedor y la categoría (usando repositorios), invoca al `ProductoBuilder` para crear una entidad `Producto` y finalmente le pide al repositorio que guarde el nuevo producto.

### `marketplace/infrastructure/`
**Responsabilidad: Adaptadores a Tecnologías Externas.**
- **Contenido:** Implementaciones concretas de las interfaces requeridas por la capa de aplicación. Esto incluye los **Repositorios** (`repositories.py`) que gestionan la persistencia de datos (actualmente en memoria) y las **Factorías** (`factories.py`) para crear instancias de servicios externos (como notificadores).

### `marketplace/interface/`
**Responsabilidad: Punto de Entrada y Salida del Sistema.**
- **Contenido:** La capa más externa, que interactúa con el mundo exterior. Contiene las **Vistas** (`views.py`) implementadas con `APIView` de Django REST Framework y los **Serializers** (`serializers.py`).



