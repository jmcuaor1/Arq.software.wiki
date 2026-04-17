<html>
<body>
<!--StartFragment--><div class="codeBlockWrapper_-a7MRw" style="position: relative; margin: 8px 0px;"><pre style="overflow-x: auto; white-space: pre; box-sizing: border-box; border-radius: 4px; max-width: 100%; margin: 0px; padding: 8px;"><code class="language-markdown" style="font-family: monospace; color: rgb(115, 218, 202); background-color: rgba(255, 255, 255, 0.1); padding: 0px; border-radius: 3px; word-break: break-word; font-size: 0.9em;"># Migración a Microservicios (Strangler Pattern)

## Contexto

VecinoMarket fue construido inicialmente como un monolito Django siguiendo 
Arquitectura Hexagonal. En el Taller 02 aplicamos el **Strangler Pattern** 
para extraer el módulo de Notificaciones a un microservicio independiente 
en Flask, orquestando el tráfico con Nginx.

---

## Matriz de Decisión

Se evaluaron los módulos del sistema usando tres criterios clave:

- **Frecuencia de Cambio:** ¿El módulo requiere actualizaciones constantes?
- **Consumo de Recursos:** ¿Podría bloquear el hilo principal de Django?
- **Acoplamiento:** ¿Qué tan entrelazado está con el resto del sistema?

| Módulo | Frecuencia de Cambio | Consumo de Recursos | Acoplamiento con DB | Decisión |
|---|---|---|---|---|
| **Gestión de Usuarios** | Baja | Bajo | **Alto** (entidad central referenciada por todo) | Mantener en Django |
| **Publicaciones (Productos/Servicios)** | Media | Medio | **Alto** (depende de Usuario, Categoría, Consulta) | Mantener en Django |
| **Consultas / Contacto** | Baja | Bajo | **Alto** (cruza Usuario + Producto + Servicio) | Mantener en Django |
| **Notificaciones** | **Alta** | **Medio-Alto** | **Bajo** (solo recibe eventos, no lee DB) | ✅ **Estrangular → Flask** |

---

## Justificación de la Elección

El módulo de **Notificaciones** fue seleccionado como candidato a estrangular 
por las siguientes razones:

**1. Alta Frecuencia de Cambio**  
En su estado actual solo implementa notificación por consola. El roadmap 
contempla agregar canales adicionales: SMS (Twilio), WhatsApp Business, 
notificaciones push y correo electrónico. Cada nuevo canal requiere 
dependencias externas distintas y ciclos de despliegue independientes. 
Gestionar esto dentro del monolito Django implicaría redeployar toda la 
aplicación por cambios en un canal específico.

**2. Potencial de Bloqueo de Recursos**  
Las integraciones con APIs externas (Twilio, SendGrid) implican llamadas de 
red con latencia variable, reintentos y timeouts. Ejecutar estas operaciones 
en el hilo de Django podría bloquear el procesamiento de otras solicitudes 
(creación de publicaciones, registro de consultas), degradando la experiencia 
de todos los usuarios de la plataforma.

**3. Bajo Acoplamiento**  
El módulo ya estaba aislado detrás de una interfaz `Notifier` y una 
`NotifierFactory` en la capa de infraestructura. No lee ni escribe en los 
repositorios del dominio — solo consume eventos (publicación creada, consulta 
registrada). Esta separación previa hizo que la extracción fuera natural y 
sin romper ningún contrato de dominio.

---

## Solución Arquitectónica

### Nueva Topología de Red

```mermaid
graph TD
    Cliente["Cliente (Browser / API Client)"]
    Nginx["Nginx :8080&lt;br/&gt;(Reverse Proxy)"]
    Django["Django :8000&lt;br/&gt;Monolito Legacy&lt;br/&gt;/api/v1/"]
    Flask["Flask :5000&lt;br/&gt;Microservicio Notificaciones&lt;br/&gt;/api/v2/notificaciones/"]
    React["React :5173&lt;br/&gt;Frontend"]

    Cliente --&gt; Nginx
    Nginx --&gt;|"/api/v1/*"| Django
    Nginx --&gt;|"/api/v2/notificaciones/"| Flask
    Nginx --&gt;|"/"| React
</code></pre></div><h3>Ruteo Nginx (Strangler Pattern)</h3><div class="codeBlockWrapper_-a7MRw" style="position: relative; margin: 8px 0px;"><button class="copyButton_CEmTFw copyButton_-a7MRw" title="Copy code" aria-label="Copy code to clipboard" style="color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 40, 59); border-color: rgb(27, 30, 46); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; cursor: pointer; opacity: 0; display: flex; border-radius: 4px; justify-content: center; align-items: center; padding: 4px; transition: opacity 0.15s, background 0.15s; position: absolute; top: 4px; right: 4px;"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true" data-slot="icon" class="copyIcon_CEmTFw"><path fill-rule="evenodd" d="M15.988 3.012A2.25 2.25 0 0 1 18 5.25v6.5A2.25 2.25 0 0 1 15.75 14H13.5v-3.379a3 3 0 0 0-.879-2.121l-3.12-3.121a3 3 0 0 0-1.402-.791 2.252 2.252 0 0 1 1.913-1.576A2.25 2.25 0 0 1 12.25 1h1.5a2.25 2.25 0 0 1 2.238 2.012ZM11.5 3.25a.75.75 0 0 1 .75-.75h1.5a.75.75 0 0 1 .75.75v.25h-3v-.25Z" clip-rule="evenodd"></path><path d="M3.5 6A1.5 1.5 0 0 0 2 7.5v9A1.5 1.5 0 0 0 3.5 18h7a1.5 1.5 0 0 0 1.5-1.5v-5.879a1.5 1.5 0 0 0-.44-1.06L8.44 6.439A1.5 1.5 0 0 0 7.378 6H3.5Z"></path></svg></button><pre style="overflow-x: auto; white-space: pre; box-sizing: border-box; border-radius: 4px; max-width: 100%; margin: 0px; padding: 8px;"><code class="language-nginx" style="font-family: monospace; color: rgb(115, 218, 202); background-color: rgba(255, 255, 255, 0.1); padding: 0px; border-radius: 3px; word-break: break-word; font-size: 0.9em;"># Microservicio estrangulado — Flask
location /api/v2/notificaciones/ {
    proxy_pass http://flask_service:5000/notificaciones/;
}

# Monolito legacy — Django
location /api/v1/ {
    proxy_pass http://api:8000/api/;
}
</code></pre></div><p style="white-space: pre-wrap; margin-top: 0.1em; margin-bottom: 0.2em;">Las rutas <code style="font-family: monospace; color: rgb(115, 218, 202); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">/api/v1/*</code> siguen llegando al monolito Django sin modificación.
La ruta <code style="font-family: monospace; color: rgb(115, 218, 202); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">/api/v2/notificaciones/</code> es interceptada por Nginx y redirigida
exclusivamente al microservicio Flask. El monolito <strong>no sabe</strong> que esta ruta
existe — eso es el patrón estrangulador en acción.</p><h3>API del Microservicio Flask</h3>
Método | Endpoint | Descripción
-- | -- | --
GET | /api/v2/notificaciones/ | Lista canales disponibles (email, sms, consola)
POST | /api/v2/notificaciones/ | Envía una notificación

<p style="white-space: pre-wrap; margin-top: 0.1em; margin-bottom: 0.2em;"><strong>Ejemplo de request:</strong></p><div class="codeBlockWrapper_-a7MRw" style="position: relative; margin: 8px 0px;"><button class="copyButton_CEmTFw copyButton_-a7MRw" title="Copy code" aria-label="Copy code to clipboard" style="color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 40, 59); border-color: rgb(27, 30, 46); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; cursor: pointer; opacity: 0; display: flex; border-radius: 4px; justify-content: center; align-items: center; padding: 4px; transition: opacity 0.15s, background 0.15s; position: absolute; top: 4px; right: 4px;"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true" data-slot="icon" class="copyIcon_CEmTFw"><path fill-rule="evenodd" d="M15.988 3.012A2.25 2.25 0 0 1 18 5.25v6.5A2.25 2.25 0 0 1 15.75 14H13.5v-3.379a3 3 0 0 0-.879-2.121l-3.12-3.121a3 3 0 0 0-1.402-.791 2.252 2.252 0 0 1 1.913-1.576A2.25 2.25 0 0 1 12.25 1h1.5a2.25 2.25 0 0 1 2.238 2.012ZM11.5 3.25a.75.75 0 0 1 .75-.75h1.5a.75.75 0 0 1 .75.75v.25h-3v-.25Z" clip-rule="evenodd"></path><path d="M3.5 6A1.5 1.5 0 0 0 2 7.5v9A1.5 1.5 0 0 0 3.5 18h7a1.5 1.5 0 0 0 1.5-1.5v-5.879a1.5 1.5 0 0 0-.44-1.06L8.44 6.439A1.5 1.5 0 0 0 7.378 6H3.5Z"></path></svg></button><pre style="overflow-x: auto; white-space: pre; box-sizing: border-box; border-radius: 4px; max-width: 100%; margin: 0px; padding: 8px;"><code class="language-json" style="font-family: monospace; color: rgb(115, 218, 202); background-color: rgba(255, 255, 255, 0.1); padding: 0px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">POST /api/v2/notificaciones/
{
  "telefono": "3001234567",
  "titulo": "Tu publicación fue creada",
  "tipo": "sms"
}
</code></pre></div><p style="white-space: pre-wrap; margin-top: 0.1em; margin-bottom: 0.2em;"><strong>Respuesta exitosa (201):</strong></p><div class="codeBlockWrapper_-a7MRw" style="position: relative; margin: 8px 0px;"><button class="copyButton_CEmTFw copyButton_-a7MRw" title="Copy code" aria-label="Copy code to clipboard" style="color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 40, 59); border-color: rgb(27, 30, 46); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; cursor: pointer; opacity: 0; display: flex; border-radius: 4px; justify-content: center; align-items: center; padding: 4px; transition: opacity 0.15s, background 0.15s; position: absolute; top: 4px; right: 4px;"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true" data-slot="icon" class="copyIcon_CEmTFw"><path fill-rule="evenodd" d="M15.988 3.012A2.25 2.25 0 0 1 18 5.25v6.5A2.25 2.25 0 0 1 15.75 14H13.5v-3.379a3 3 0 0 0-.879-2.121l-3.12-3.121a3 3 0 0 0-1.402-.791 2.252 2.252 0 0 1 1.913-1.576A2.25 2.25 0 0 1 12.25 1h1.5a2.25 2.25 0 0 1 2.238 2.012ZM11.5 3.25a.75.75 0 0 1 .75-.75h1.5a.75.75 0 0 1 .75.75v.25h-3v-.25Z" clip-rule="evenodd"></path><path d="M3.5 6A1.5 1.5 0 0 0 2 7.5v9A1.5 1.5 0 0 0 3.5 18h7a1.5 1.5 0 0 0 1.5-1.5v-5.879a1.5 1.5 0 0 0-.44-1.06L8.44 6.439A1.5 1.5 0 0 0 7.378 6H3.5Z"></path></svg></button><pre style="overflow-x: auto; white-space: pre; box-sizing: border-box; border-radius: 4px; max-width: 100%; margin: 0px; padding: 8px;"><code class="language-json" style="font-family: monospace; color: rgb(115, 218, 202); background-color: rgba(255, 255, 255, 0.1); padding: 0px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">{
  "estado": "enviado",
  "canal": "sms",
  "destinatario": "3001234567",
  "titulo": "Tu publicación fue creada"
}
</code></pre></div><p style="white-space: pre-wrap; margin-top: 0.1em; margin-bottom: 0.2em;"><strong>Respuesta de error (400):</strong></p><div class="codeBlockWrapper_-a7MRw" style="position: relative; margin: 8px 0px;"><button class="copyButton_CEmTFw copyButton_-a7MRw" title="Copy code" aria-label="Copy code to clipboard" style="color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 40, 59); border-color: rgb(27, 30, 46); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; cursor: pointer; opacity: 0; display: flex; border-radius: 4px; justify-content: center; align-items: center; padding: 4px; transition: opacity 0.15s, background 0.15s; position: absolute; top: 4px; right: 4px;"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true" data-slot="icon" class="copyIcon_CEmTFw"><path fill-rule="evenodd" d="M15.988 3.012A2.25 2.25 0 0 1 18 5.25v6.5A2.25 2.25 0 0 1 15.75 14H13.5v-3.379a3 3 0 0 0-.879-2.121l-3.12-3.121a3 3 0 0 0-1.402-.791 2.252 2.252 0 0 1 1.913-1.576A2.25 2.25 0 0 1 12.25 1h1.5a2.25 2.25 0 0 1 2.238 2.012ZM11.5 3.25a.75.75 0 0 1 .75-.75h1.5a.75.75 0 0 1 .75.75v.25h-3v-.25Z" clip-rule="evenodd"></path><path d="M3.5 6A1.5 1.5 0 0 0 2 7.5v9A1.5 1.5 0 0 0 3.5 18h7a1.5 1.5 0 0 0 1.5-1.5v-5.879a1.5 1.5 0 0 0-.44-1.06L8.44 6.439A1.5 1.5 0 0 0 7.378 6H3.5Z"></path></svg></button><pre style="overflow-x: auto; white-space: pre; box-sizing: border-box; border-radius: 4px; max-width: 100%; margin: 0px; padding: 8px;"><code class="language-json" style="font-family: monospace; color: rgb(115, 218, 202); background-color: rgba(255, 255, 255, 0.1); padding: 0px; border-radius: 3px; word-break: break-word; font-size: 0.9em;">{
  "error": "Datos inválidos",
  "detalle": {
    "tipo": "Tipo inválido. Opciones válidas: email, sms, consola."
  }
}
</code></pre></div><h3>Impacto en el Sistema</h3><ul style="padding-inline-start: 2em;"><li><strong>Despliegue independiente:</strong><span> </span>el microservicio puede actualizarse sin redeployar Django.</li><li><strong>Escalabilidad horizontal:</strong><span> </span>Flask puede tener múltiples réplicas si el volumen de notificaciones crece.</li><li><strong>Resiliencia:</strong><span> </span>un fallo en el microservicio no derriba el monolito; las publicaciones y consultas siguen funcionando.</li><li><strong>Evolución progresiva:</strong><span> </span>en el futuro, más módulos de Django pueden migrarse siguiendo el mismo patrón, "estrangulando" el monolito gradualmente sin una reescritura total.</li></ul><div class="codeBlockWrapper_-a7MRw" style="position: relative; margin: 8px 0px;"><button class="copyButton_CEmTFw copyButton_-a7MRw" title="Copy code" aria-label="Copy code to clipboard" style="color: rgb(128, 137, 179); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(36, 40, 59); border-color: rgb(27, 30, 46); border-style: solid; border-width: 0.8px; border-image: none 100% / 1 / 0 stretch; cursor: pointer; opacity: 0; display: flex; border-radius: 4px; justify-content: center; align-items: center; padding: 4px; transition: opacity 0.15s, background 0.15s; position: absolute; top: 4px; right: 4px; orphans: 2; widows: 2; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true" data-slot="icon" class="copyIcon_CEmTFw"><path fill-rule="evenodd" d="M15.988 3.012A2.25 2.25 0 0 1 18 5.25v6.5A2.25 2.25 0 0 1 15.75 14H13.5v-3.379a3 3 0 0 0-.879-2.121l-3.12-3.121a3 3 0 0 0-1.402-.791 2.252 2.252 0 0 1 1.913-1.576A2.25 2.25 0 0 1 12.25 1h1.5a2.25 2.25 0 0 1 2.238 2.012ZM11.5 3.25a.75.75 0 0 1 .75-.75h1.5a.75.75 0 0 1 .75.75v.25h-3v-.25Z" clip-rule="evenodd"></path><path d="M3.5 6A1.5 1.5 0 0 0 2 7.5v9A1.5 1.5 0 0 0 3.5 18h7a1.5 1.5 0 0 0 1.5-1.5v-5.879a1.5 1.5 0 0 0-.44-1.06L8.44 6.439A1.5 1.5 0 0 0 7.378 6H3.5Z"></path></svg></button><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>