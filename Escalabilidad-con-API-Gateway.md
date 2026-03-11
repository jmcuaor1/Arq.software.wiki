
## 3.Visión de Escalabilidad: Integración con un API Gateway

La arquitectura que implementamos no solo promueve la calidad y escalabilidad del código, sino que también esta estratégicamente preparada para escalar horizontalmente y evolucionar hacia una arquitectura de microservicios.

### ¿Cómo se integra en nuestra arquitectura?

Se integra con nuestra aplicación en Django, con sus controladores delgados y servicios sin estado.

1.  **Delegación de Responsabilidades Transversales:**
    - **Autenticación y Autorización:** En lugar de que Django gestione la validación de tokens JWT en cada petición, el API Gateway puede hacerlo. Si el token es inválido, la petición ni siquiera llega a nuestra aplicación. Si es válido, el Gateway puede inyectar la información del usuario en las cabeceras de la petición.
    - **Rate Limiting (Límite de Tasa):** Para prevenir abusos, el Gateway puede limitar el número de peticiones que un cliente puede hacer en un período de tiempo.
    - **Caché:** Peticiones `GET` frecuentes (como la lista de categorías) pueden ser cacheadas en el Gateway, reduciendo drásticamente la carga sobre nuestra aplicación.

2.  **Escalabilidad Horizontal:**
    - Nuestros servicios en la capa de aplicación son sin estado, lo que significa que no guardan información local entre peticiones. Todo el estado se gestiona en la base de datos a través de los repositorios.
    - Esto permite ejecutar múltiples instancias idénticas de nuestra aplicación Django detrás de un balanceador de carga. El API Gateway enviaría las peticiones entrantes a cualquiera de las instancias disponibles, permitiendo al sistema manejar un volumen de tráfico mucho mayor.

3.  **Facilidad de Extracción a Microservicios (Patrón Strangler Fig):**
    - En la segmentación que implementamos por dominios (`Producto`, `Consulta`, `Usuario`) es la base para una futura migración a microservicios.
    - **Escenario:** Supongamos que el sistema de `Consultas` crece exponencialmente y requiere su propia base de datos y lógica de escalado. 
    - **Pasos para la migración:**
        1.  Se extrae la lógica relacionada con `Consulta` (entidad, servicio, repositorio) a un nuevo proyecto independiente (un microservicio).
        2.  Este microservicio expone su propia API (ej. en `consultas.vecindomarket.com`).
        3.  Se reconfigura el API Gateway: ahora, todas las peticiones a la ruta `/api/consultas/*` ya no se dirigen a la aplicación monolítica de Django, sino al nuevo microservicio de consultas.
        4.  El resto de las rutas (`/api/productos/*`, `/api/usuarios/*`) siguen siendo atendidas por el monolito original.
    - Este proceso es transparente para los clientes (aplicación web, móvil) y permite descomponer el sistema de forma gradual y segura, sin afectar la funcionalidad existente.