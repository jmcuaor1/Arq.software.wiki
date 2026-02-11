M odulo: Procesamiento de Reservas
Problema: La creaci ́on de reservas implicaba validar fechas, calcular tarifas din ́amicas
y enviar correos, todo mezclado en la vista.
Soluci ́on Arquitect ́onica:
Service Layer: Se cre ́o ReservaService para orquestar el flujo.
Factory: NotificadorFactory decide si enviar emails reales (SendGrid) o imprimir
en consola (Dev), dependiendo de ENV TYPE.
Builder: ReservaBuilder permite construir la reserva paso a paso, validando dis-
ponibilidad antes de guardar.
Snippet Clave:
# services.py
def crear_reserva(self, datos):
reserva = (ReservaBuilder()
.para_usuario(datos.user)
.en_fechas(datos.inicio, datos.fin)
.build())
self.notificador.enviar_confirmacion(reserva)
3
<img width="2095" height="850" alt="image" src="https://github.com/user-attachments/assets/f2f8a032-0dcc-47ef-9eff-febb547e13c6" />