2.3 
<img width="2095" height="850" alt="image" src="https://github.com/user-attachments/assets/f2f8a032-0dcc-47ef-9eff-febb547e13c6" />

4.
Aquí lo tienes en **formato Markdown**, usando encabezados `##` como pediste.

---

## Módulo: Publicación de Anuncios (Marketplace)

## Problema

La creación de publicaciones (productos y servicios) implicaba:

* Validar reglas de negocio (usuario aprobado, rangos de precio, longitudes de campos, límite de imágenes).
* Construir objetos de dominio consistentes.
* Ejecutar acciones externas (notificaciones).

Estas responsabilidades tienden a quedar mezcladas en la capa de interfaz o en clases con demasiadas responsabilidades, generando alto acoplamiento y baja mantenibilidad.

---

## Solución Arquitectónica

## Service Layer

Se creó `PublicacionService` como capa de servicios para orquestar el caso de uso `publicar_producto(cmd)`.

Responsabilidades:

* Verificar permisos de negocio (solo usuarios APPROVED pueden publicar).
* Coordinar la construcción del objeto de dominio mediante un Builder.
* Persistir la entidad usando un Repository.
* Ejecutar notificaciones mediante una dependencia creada por Factory.

El Service Layer concentra el flujo del caso de uso sin depender del framework.

---

## Builder

Se implementó `ProductoBuilder` para construir la entidad `Producto` paso a paso, aplicando validaciones de negocio.

Reglas aplicadas:

* Nombre entre 5 y 60 caracteres.
* Descripción entre 20 y 500 caracteres.
* Precio en COP dentro de un rango permitido.
* Categoría obligatoria.
* Vendedor obligatorio.
* Límite de imágenes.

Esto evita crear objetos en estados inválidos y separa la lógica de construcción de la lógica de orquestación.

---

## Factory

Se creó `NotifierFactory` para seleccionar la implementación del notificador según el entorno:

* Entorno de desarrollo: notificador de consola.
* Entorno productivo (futuro): notificador real (email, WhatsApp, etc.).

La lógica de negocio no depende directamente de servicios externos, reduciendo el acoplamiento.

---

## Repository (Infraestructura)

Se utiliza `InMemoryProductoRepository` como implementación inicial para persistencia.
Este componente puede reemplazarse por una implementación con base de datos (por ejemplo, Django ORM) sin modificar la lógica del dominio ni del Service Layer.

---

## Snippet Clave

```python
def publicar_producto(self, cmd):
    if cmd.vendedor_status != "APPROVED":
        raise PermissionError("Usuario no aprobado.")

    producto = (
        ProductoBuilder()
        .vendedor(cmd.vendedor)
        .categoria(cmd.categoria)
        .nombre(cmd.nombre)
        .descripcion(cmd.descripcion)
        .precio(cmd.precio)
        .build()
    )

    self.repo.add(producto)

    notifier = NotifierFactory.create()
    notifier.notify_listing_created(cmd.vendedor.telefono, producto.nombre)

    return producto
```

---

## Beneficios del diseño

* Bajo acoplamiento: la interfaz no contiene lógica de negocio.
* Independencia de framework: el dominio y el Service Layer no dependen de Django.
* Testabilidad: los servicios y builders pueden probarse sin infraestructura real.
* Escalabilidad: facilita aplicar el Strangler Pattern para futuras migraciones.
