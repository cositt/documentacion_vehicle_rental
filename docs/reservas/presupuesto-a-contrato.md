# Presupuesto a contrato

Si preferís armar primero un **presupuesto/pedido de venta** estándar de Odoo (por ejemplo, para mandarle al cliente una cotización formal antes de comprometer el vehículo), podés convertirlo directamente en contrato de alquiler una vez confirmado.

## Paso a paso

1. En el pedido de venta (Ventas), pestaña **"Detalles del Alquiler"**: elegí **Vehículo** (solo disponibles) y las fechas de alquiler.
2. Confirmá el pedido normalmente (queda en estado "Pedido de venta").
3. Botón **"Crear Contrato de Vehículo"** (aparece junto a "Enviar por correo", solo visible en pedidos confirmados que todavía no tienen contrato).
4. Se abre un asistente con cliente, vehículo y fechas precargados (editables). Confirmá con **"Crear Contrato de Vehículo"**.
5. Se crea el contrato, vinculado al pedido de venta.

!!! warning "Diferencia importante con los otros flujos de reserva"
    Este camino **no traslada ningún precio** al contrato — a diferencia de reservar desde el wizard de reserva o desde una consulta web, acá el precio del alquiler queda en blanco (o se autocompleta con la tarifa estándar de la categoría, si hay una cargada). Después de crear el contrato, revisá y completá el precio a mano, o usá el botón interno de recalcular tarifa.

## Requisitos

- El pedido de venta debe estar **confirmado** — no se puede generar el contrato desde un presupuesto en borrador.
- Solo puede existir **un** contrato por pedido de venta; si ya tiene uno, el sistema te lo indica en vez de crear un duplicado.

Ver también: **[Crear un contrato manual](../contratos/crear-contrato.md)**, **[Reglas de tarifas](../tarifas/reglas-tarifas.md)**.
