# Ticket de turno · SAC ARSA

Página estática que abre el código QR del kiosko de turnos del SAC. Muestra el ticket del ciudadano
(turno, trámite, sede y hora) y permite guardarlo como imagen o compartirlo.

- No contiene datos: cada turno viaja en el enlace del QR, después del `#`, que el navegador nunca envía al servidor.
- No hace peticiones a ningún servicio ni depende del sistema de turnos, que solo existe en la red interna de ARSA.
- Nunca incluye la identidad del ciudadano.

La fuente está en `publico/turno/index.html` del repositorio del sistema de turnos; se copia aquí al cambiar.
