# Consultas de reserva (CRM)

Bandeja de consultas de clientes (leads de CRM) que llegan principalmente desde la **[web pública](../web-publica/flujo-cliente.md)**, o que se cargan a mano, antes de convertirse en un contrato firme.

Menú **Consultas de Reserva** (vista kanban) — solo muestra consultas identificadas como tales, en su primera etapa.

## Qué trae cada consulta

Además de los campos habituales de un lead de CRM: vehículo de interés (o categoría deseada, si aún no hay uno concreto), fechas de recogida/devolución, ubicación de recogida, y datos de identificación del cliente (DNI/NIE, domicilio, carnet de conducir) si ya los completó en la web.

## Flujo típico

1. Abrís la consulta desde el kanban. Pestaña **"Detalles de Consulta de Reserva"** muestra todo lo anterior.
2. Si la consulta todavía no tiene vehículo concreto asignado (solo categoría deseada) y querés avanzarla, botón **"Convertir a Oportunidad"**:
    - Si no hay cliente vinculado, el sistema busca un contacto existente por email o teléfono, o crea uno nuevo automáticamente.
    - Si no hay vehículo asignado, busca uno disponible de la categoría deseada (sin revisar solapamiento de fechas — revisalo vos antes de confirmar).
    - La consulta pasa de "lead" a "oportunidad".
3. Botón **"Crear Contrato"** (visible cuando la consulta ya tiene vehículo asignado, o es oportunidad con probabilidad 100%): abre un asistente para confirmar cliente, vehículo y fechas, y generar el contrato definitivo.
4. Una vez creado el contrato, aparecen en la consulta los botones **"Imprimir Contrato"** y **"Enviar Contrato"**, y ya no se puede volver a crear otro desde la misma consulta.

## Si la consulta viene de una reserva web ya pagada

Cuando el cliente reservó y pagó online (ver **[Pago con Redsys](../web-publica/pago-redsys.md)**), el asistente "Crear Contrato" busca automáticamente la transacción de pago asociada (por email, dentro de las últimas 48 horas) y usa el precio y los días **ya pagados** para completar el contrato — no hace falta volver a cargar el precio a mano. Si por algún motivo no encuentra la transacción, el precio queda a cargo del usuario.

!!! info
    Los contratos creados desde una consulta quedan automáticamente exentos de tener que justificar el precio con "Motivo del Descuento" — el sistema entiende que el precio viene de la reserva original, no de una modificación manual.

Ver también: **[Presupuesto a contrato](presupuesto-a-contrato.md)**, **[Flujo del cliente en la web](../web-publica/flujo-cliente.md)**.
