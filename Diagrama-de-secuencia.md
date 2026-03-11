Enlace del diagrama de secuencia: 
https://www.figma.com/board/nqhaIFpv9sLSxhn27T5D0L/VecinoMarket---Registro-de-Consulta--Factory-Visible-?node-id=0-1&t=OgtBV0D9w1TTnB07-1
Igualmente, adjuntamos fotos

***Explicación*** 

Diagrama de Secuencia – Registro de Consulta

Componentes involucrados

El proceso involucra los siguientes componentes del sistema:

Cliente: usuario que realiza la solicitud al sistema.

View: capa de presentación que recibe las solicitudes HTTP.

Serializer: encargado de validar y transformar los datos de entrada.

Service: capa que contiene la lógica de negocio.

Repo (Repositorio): responsable de interactuar con la persistencia de datos.

Domain: representa las entidades del dominio y sus comportamientos.

Factory: patrón utilizado para la creación de ciertos objetos dentro del dominio.

Flujo del proceso
1. Solicitud del cliente

El proceso comienza cuando el cliente envía una solicitud HTTP de tipo POST al endpoint /api/consultas/. Esta solicitud contiene la información necesaria para registrar una nueva consulta dentro del sistema.

2. Recepción de la solicitud en la vista

La solicitud es recibida por la View, que actúa como punto de entrada del backend. La vista delega la validación de los datos al Serializer para asegurar que la información recibida cumpla con las reglas establecidas.

3. Validación de datos

El Serializer realiza la validación de los datos enviados por el cliente. Si los datos son válidos, se devuelve una confirmación a la vista indicando que el proceso puede continuar.

4. Delegación a la capa de servicios

Una vez validados los datos, la View llama al método registrar_consulta(command) dentro de la capa Service, enviando la información necesaria para procesar la solicitud.

5. Obtención de información adicional

El Service consulta al Repositorio mediante el método obtener_usuario_y_item() para recuperar información relacionada con el usuario y el elemento asociado a la consulta. El repositorio devuelve los datos validados que serán utilizados en la creación de la consulta.

6. Creación de la entidad de dominio

Con los datos necesarios disponibles, el Service solicita al Domain la creación de una nueva instancia de consulta mediante el método Crear Consulta. El dominio genera la instancia correspondiente y la devuelve al servicio.

7. Persistencia de la consulta

El Service envía la nueva consulta al Repositorio utilizando el método add(consulta). El repositorio se encarga de almacenar la información en la base de datos y devuelve una confirmación de que la operación se realizó correctamente.

8. Uso del patrón Factory

Posteriormente, el dominio utiliza una Factory para ejecutar el método create(), que se encarga de generar el notificador correspondiente. Este componente puede encargarse de realizar acciones adicionales como enviar notificaciones o activar procesos posteriores al registro de la consulta.

9. Confirmación del proceso

Una vez completado el proceso de registro, el Service informa a la View que la consulta fue creada correctamente.

10. Respuesta al cliente

Finalmente, la View envía una respuesta al cliente con el código 201 Created y un mensaje en formato JSON, indicando que la consulta fue registrada exitosamente.

