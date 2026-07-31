# Crear un contrato manual

La forma más rápida de crear un contrato es a través del wizard **[Reservar Vehículo](../reservas/reservar-vehiculo.md)**, que te muestra los vehículos disponibles y crea el contrato con un clic. Esta página describe cómo cargarlo **a mano**, campo por campo, desde el menú **Contratos → Nuevo**.

## Paso a paso

1. Menú **Contratos → Nuevo**.
2. **Cliente**, **Compañía** — la compañía trae por defecto la actual; si no completás ubicación de recogida/devolución, el sistema las autocompleta con la dirección de la compañía (país por defecto **España**).
3. **Categoría del Vehículo**, **Fecha de inicio** y **Fecha final** — en ese orden, **antes** de elegir vehículo.
5. **Vehículo**: al elegirlo, se autocompletan conductor, odómetro, año de modelo, transmisión, combustible y matrícula desde la ficha del vehículo.
    !!! danger "Requisito obligatorio"
        El vehículo elegido **debe tener categoría asignada** (`fleet.vehicle.category_id`). Si no la tiene, el sistema bloquea el contrato — sin categoría no puede calcular precio, seguro ni depósito automáticos.
4. **Tipo de tarifa por unidad** (`rent_type`): horas / días / semanas / meses / años / km / millas. Define cómo se calcula `total_days` y cómo se cobra.
6. **Rent** (precio unitario): se autocompleta desde las tarifas del vehículo o desde el motor de reglas de precio (ver **[Reglas de tarifas](../tarifas/reglas-tarifas.md)**) si está vacío. Si lo cambiás a mano y difiere del precio calculado, el sistema exige completar **Motivo del Descuento/Modificación**.
7. **Tipo de Tarifa** (`pricing_type`): **Estándar** o **FLEXIRENT** (solo si la duración alcanza el mínimo para esa categoría).
8. **Tipo de Seguro** (obligatorio): **Seguro Básico - Franquicia 300€** o **Seguro Sin Franquicia**. Marcá **Conductor Especial (-25 años o +60 años)** si corresponde — sube la tarifa de seguro.
9. **Fecha de inicio** / **Fecha final**: la fecha de inicio no puede ser anterior a ahora; la final debe ser posterior a la de inicio.
10. Depósito: por defecto se calcula automáticamente según **[Reglas de depósito](../tarifas/reglas-deposito.md)** y el **Tipo de tarjeta** (débito/crédito) — ver **[Depósito de garantía](deposito.md)**.
11. Guardar. El contrato queda en estado **Nueva**.
12. Botón **"In Progress"** para activarlo → ver **[Ciclo de vida](ciclo-de-vida.md)**.

## Elegir la tarifa

Dentro de *Detalles del Alquiler*, además del **Tipo de Tarifa** (Estándar o FLEXIRENT) y el **Tipo de Alquiler**, hay dos campos que deciden el precio:

- **Kilómetros Incluidos** — el paquete contratado. **Hay que elegirlo**; si queda vacío, el precio sale 0,00 €.
- **Tramo de Duración** — se propone según las fechas y podés ajustarlo.

Las opciones salen de la tabla de **[Reglas de tarifas](../tarifas/reglas-tarifas.md)**: solo se ofrecen los tramos que tengan tarifa cargada.

!!! warning "Alquileres de más de 29 días"
    Las tarifas estándar llegan hasta el tramo 21-29 días. Si el contrato dura más, el formulario avisa: corresponde una tarifa **FLEXIRENT**.

## Control de disponibilidad

El bloque *Detalles del Vehículo* está pensado para que no puedas comprometer un coche que no esté libre. Mientras falte la **categoría** o alguna de las dos **fechas**, el campo *Vehículo* queda **bloqueado** y un aviso azul explica qué falta.

Con los tres datos puestos, el desplegable ofrece **solo los vehículos de esa categoría libres en esas fechas**.

Un vehículo no se ofrece si, en esas fechas, ya está comprometido por:

- un contrato **En curso**, o
- una reserva en **Nueva** (borrador) — aunque no esté activada, el coche está apalabrado.

**No bloquean** los contratos **Devueltos** ni los **Cancelados**: en ambos casos el coche ya volvió. Tampoco se ofrecen los vehículos **en mantenimiento**; al pasarlos de nuevo a *Operativo* reaparecen.

!!! tip "Si cambiás la categoría o las fechas"
    Si con los datos nuevos el vehículo elegido deja de estar libre, el campo se vacía solo. Es a propósito: evita guardar un contrato con un coche que ya no está disponible.

Es la misma lógica que aplica el wizard **[Reservar Vehículo](../reservas/reservar-vehiculo.md)**, así que reserva y contrato manual ofrecen siempre lo mismo.

## Errores comunes al guardar

| Mensaje | Causa | Cómo resolverlo |
|---|---|---|
| *"The Rent per [Tipo] must be greater than zero."* | `rent` en 0 o vacío para el `rent_type` elegido | Cargar un precio, o dejar que se autocalcule eligiendo una categoría con tarifa vigente |
| *"El vehículo seleccionado no tiene una categoría asignada..."* | Falta categoría en la ficha del vehículo | Asignar categoría en **Vehículos** antes de crear el contrato |
| *Motivo del Descuento/Modificación requerido* | El precio se editó a mano y difiere del calculado | Completar el campo, o dejar el precio calculado |
| *"Rent Type 'X' requires at least N days duration."* | Elegiste semana/mes/año pero la duración no alcanza (7/28/365 días) | Ajustar fechas o cambiar el tipo de tarifa |
| *"Ensure start date is greater than or equal to today's date."* | Fecha de inicio en el pasado | Corregir la fecha |
| *"Please ensure that the Drop-off Date is greater than the Pick-up Date"* | Fecha final anterior o igual a la de inicio | Corregir fechas |
| *"The selected driver must be one of the allowed employees."* | El conductor elegido no está vinculado a un empleado | Elegir otro conductor o vincularlo como empleado primero |
| El campo *Vehículo* está en gris | Falta la categoría o alguna fecha | Completar Categoría del Vehículo, Fecha de inicio y Fecha final |
| El precio queda en **0,00 €** | Falta elegir *Kilómetros Incluidos*, o no hay tarifa para esa combinación | Elegir el paquete de km; si sigue en cero, revisar la tabla de tarifas |
| El desplegable de vehículos dice *"Sin registros"* | Ningún vehículo de esa categoría está libre en esas fechas | Revisar que haya vehículos en la categoría, que no estén en mantenimiento y que no tengan contrato En curso o reserva en borrador que solape |

Ver también: **[Facturación](facturacion.md)**, **[Depósito de garantía](deposito.md)**, **[Firma electrónica](firma-electronica.md)**.
