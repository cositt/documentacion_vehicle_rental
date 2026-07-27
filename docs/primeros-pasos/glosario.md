# Glosario de estados

## Estado del vehículo (ficha en menú **Vehículos**)

| Estado | Significado |
|---|---|
| **Disponible** | El vehículo está operativo y se puede reservar/asignar a un contrato. |
| **En mantenimiento** | El vehículo está fuera de circulación. No aparece como disponible en el wizard de reserva. |

!!! warning "Regla de negocio"
    No se puede pasar un vehículo a **En mantenimiento** si tiene un contrato en curso (`status = En Progreso`) sobre él — el sistema lo bloquea con: *"Ya existe un contrato en progreso para este vehículo. Por favor, asegúrese de que el coche sea devuelto antes de cambiar el estado a 'En Mantenimiento'."*

## Estado del contrato (barra de estado en la ficha de **Contratos**)

El contrato avanza en una secuencia de 4 estados. La barra de estado solo muestra 3 pasos (`Nueva → En curso → Devuelto`); **Cancelado** es un estado aparte que se sale de esa secuencia.

| Estado (pantalla) | Valor interno | Cómo se llega | Botón que dispara la transición |
|---|---|---|---|
| **Nueva** | `a_draft` | Valor inicial al crear cualquier contrato | — |
| **En curso** | `b_in_progress` | Se activó el contrato | **In Progress** (solo visible en "Nueva") |
| **Devuelto** | `c_return` | Se cerró el alquiler | **Return** (solo visible en "En curso", y solo si ya se generó al menos una cuota de pago) |
| **Cancelado** | `d_cancel` | Se canceló el contrato | **Cancel** (solo visible en "En curso" — **no** se puede cancelar un contrato "Nueva" ni uno "Devuelto") |

!!! info "Por qué "Cancel" solo aparece En curso"
    Es intencional: un contrato "Nueva" todavía no comprometió el vehículo (se puede simplemente borrar o dejar así), y uno "Devuelto" ya se cerró — cancelar en ese punto no tiene sentido de negocio. Si necesitás anular un contrato ya devuelto, hacelo por nota de crédito de las facturas correspondientes.

### Qué te deja hacer cada estado

- **Nueva**: todo editable (vehículo, fechas, precio, seguro, depósito). Todavía no se validó solapamiento de fechas contra otros contratos.
- **En curso**: la mayoría de campos de precio/vehículo/conductor pasan a solo lectura una vez que se generaron las cuotas de pago (`installment_created`). Podés sustituir el vehículo, ampliar el contrato, facturar cuotas y servicios extra.
- **Devuelto**: ya no se edita el alquiler. Podés facturar daños, devolver el depósito y ver el historial.
- **Cancelado**: solo queda disponible generar el cargo de cancelación (si corresponde) y ver la pestaña "Política de Cancelación".

## Estado de la Ampliación de contrato

`Borrador` (draft) → `Enviado a firmar` (sent) → `Firmado` (signed) → `Facturado` (invoiced), o `Cancelado` en cualquier punto antes de facturar. Ver detalle en **[Ampliaciones](../contratos/ampliaciones.md)**.

## Estado del Contrato Grupo

`Borrador`, `Activo`, `Devolución Parcial`, `Finalizado`, `Cancelado` — se calcula automáticamente según el estado de los contratos individuales que agrupa. Ver **[Contratos grupo](../contratos/contratos-grupo.md)**.

## Tipo de tarifa (`pricing_type`)

- **Tarifa Estándar** — precio por rango de km y rango de días/horas, según categoría del vehículo.
- **FLEXIRENT** — tarifa de larga temporada (paquetes desde ~21 días) con km incluidos y precio fijo por km extra. Solo se activa si la duración del contrato alcanza el mínimo de la tarifa FLEXIRENT más corta disponible para esa categoría; si no, el sistema la revierte solo a Estándar.

## Tipo de seguro (`insurance_type`)

- **Seguro Básico** — franquicia de 300€ en caso de daños.
- **Seguro Sin Franquicia** — sin franquicia (más caro por día).

El precio por día depende también de si el conductor es "especial" (**Conductor Especial -25 años o +60 años**, casilla en el contrato) — sube la tarifa de seguro.
