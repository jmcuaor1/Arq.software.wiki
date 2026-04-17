# Migración a Microservicios — Strangler Pattern

## Contexto

VecinoMarket fue construido inicialmente como un monolito Django siguiendo Arquitectura Hexagonal. En el Taller 02 aplicamos el **Strangler Pattern** para extraer el módulo de Notificaciones a un microservicio independiente en Flask, orquestando el tráfico con Nginx.

---

## Matriz de Decisión

Se evaluaron los módulos del sistema usando tres criterios clave:

- **Frecuencia de Cambio:** ¿El módulo requiere actualizaciones constantes?
- **Consumo de Recursos:** ¿Podría bloquear el hilo principal de Django?
- **Acoplamiento:** ¿Qué tan entrelazado está con el resto del sistema?

| Módulo | Frecuencia de Cambio | Consumo de Recursos | Acoplamiento con DB | Decisión |
|---|---|---|---|---|
| Gestión de Usuarios | Baja | Bajo | Alto (entidad central referenciada por todo) | Mantener en Django |
| Publicaciones (Productos/Servicios) | Media | Medio | Alto (depende de Usuario, Categoría, Consulta) | Mantener en Django |
| Consultas / Contacto | Baja | Bajo | Alto (cruza Usuario + Producto + Servicio) | Mantener en Django |
| Notificaciones | Alta | Medio-Alto | Bajo (solo recibe eventos, no lee DB) | ✅ Estrangular → Flask |

---

## Justificación de la Elección

El módulo de Notificaciones fue seleccionado como candidato a estrangular por las siguientes razones:

### 1. Alta Frecuencia de Cambio

En su estado actual solo implementa notificación por consola. El roadmap contempla agregar canales adicionales: SMS (Twilio), WhatsApp Business, notificaciones push y correo electrónico. Cada nuevo canal requiere dependencias externas distintas y ciclos de despliegue independientes. Gestionar esto dentro del monolito Django implicaría redeployar toda la aplicación por cambios en un canal específico.

### 2. Potencial de Bloqueo de Recursos

Las integraciones con APIs externas (Twilio, SendGrid) implican llamadas de red con latencia variable, reintentos y timeouts. Ejecutar estas operaciones en el hilo de Django podría bloquear el procesamiento de otras solicitudes (creación de publicaciones, registro de consultas), degradando la experiencia de todos los usuarios de la plataforma.

### 3. Bajo Acoplamiento

El módulo ya estaba aislado detrás de una interfaz `Notifier` y una `NotifierFactory` en la capa de infraestructura. No lee ni escribe en los repositorios del dominio — solo consume eventos (publicación creada, consulta registrada). Esta separación previa hizo que la extracción fuera natural y sin romper ningún contrato de dominio.

---

## Solución Arquitectónica

### Nueva Topología de Red

```mermaid
graph TD
    Cliente["Cliente (Browser / API Client)"]
    Nginx["Nginx :8080<br/>(Reverse Proxy)"]
    Django["Django :8000<br/>Monolito Legacy<br/>/api/v1/"]
    Flask["Flask :5000<br/>Microservicio Notificaciones<br/>/api/v2/notificaciones/"]
    React["React :5173<br/>Frontend"]

    Cliente --> Nginx
    Nginx -->|"/api/v1/*"| Django
    Nginx -->|"/api/v2/notificaciones/"| Flask
    Nginx -->|"/"| React
```

### Ruteo Nginx (Strangler Pattern)

```nginx
# Microservicio estrangulado — Flask
location /api/v2/notificaciones/ {
    proxy_pass http://flask_service:5000/notificaciones/;
}

# Monolito legacy — Django
location /api/v1/ {
    proxy_pass http://api:8000/api/;
}
```

Las rutas `/api/v1/*` siguen llegando al monolito Django sin modificación.
La ruta `/api/v2/notificaciones/` es interceptada por Nginx y redirigida exclusivamente al microservicio Flask. El monolito **no sabe** que esta ruta existe — eso es el patrón estrangulador en acción.

---

## API del Microservicio Flask

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/v2/notificaciones/` | Lista canales disponibles (email, sms, consola) |
| `POST` | `/api/v2/notificaciones/` | Envía una notificación |

**Ejemplo de request:**

```json
POST /api/v2/notificaciones/
{
  "telefono": "3001234567",
  "titulo": "Tu publicación fue creada",
  "tipo": "sms"
}
```

**Respuesta exitosa (201):**

```json
{
  "estado": "enviado",
  "canal": "sms",
  "destinatario": "3001234567",
  "titulo": "Tu publicación fue creada"
}
```

**Respuesta de error (400):**

```json
{
  "error": "Datos inválidos",
  "detalle": {
    "tipo": "Tipo inválido. Opciones válidas: email, sms, consola."
  }
}
```

---

## Impacto en el Sistema

- **Despliegue independiente:** el microservicio puede actualizarse sin redeployar Django.
- **Escalabilidad horizontal:** Flask puede tener múltiples réplicas si el volumen de notificaciones crece.
- **Resiliencia:** un fallo en el microservicio no derriba el monolito; las publicaciones y consultas siguen funcionando.
- **Evolución progresiva:** en el futuro, más módulos de Django pueden migrarse siguiendo el mismo patrón, "estrangulando" el monolito gradualmente sin una reescritura total.