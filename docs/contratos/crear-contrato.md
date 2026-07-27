# Crear un contrato manual

La forma más rápida de crear un contrato es a través del wizard **[Reservar Vehículo](../reservas/reservar-vehiculo.md)**, que te muestra los vehículos disponibles y crea el contrato con un clic. Esta página describe cómo cargarlo **a mano**, campo por campo, desde el menú **Contratos → Nuevo**.

## Paso a paso

1. Menú **Contratos → Nuevo**.
2. **Cliente**, **Compañía** — la compañía trae por defecto la actual; si no completás ubicación de recogida/devolución, el sistema las autocompleta con la dirección de la compañía (país por defecto **España**).
3. **Vehículo**: al elegirlo, se autocompletan conductor, odómetro, año de modelo, transmisión, combustible y matrícula desde la ficha del vehículo.
    !!! danger "Requisito obligatorio"
        El vehículo elegido **debe tener categoría asignada** (`fleet.vehicle.category_id`). Si no la tiene, el sistema bloquea el contrato — sin categoría no puede calcular precio, seguro ni depósito automáticos.
4. **Tipo de tarifa por unidad** (`rent_type`): horas / días / semanas / meses / años / km / millas. Define cómo se calcula `total_days` y cómo se cobra.
5. **Rent** (precio unitario): se autocompleta desde las tarifas del vehículo o desde el motor de reglas de precio (ver **[Reglas de tarifas](../tarifas/reglas-tarifas.md)**) si está vacío. Si lo cambiás a mano y difiere del precio calculado, el sistema exige completar **Motivo del Descuento/Modificación**.
6. **Tipo de Tarifa** (`pricing_type`): **Estándar** o **FLEXIRENT** (solo si la duración alcanza el mínimo para esa categoría).
7. **Tipo de Seguro** (obligatorio): **Seguro Básico - Franquicia 300€** o **Seguro Sin Franquicia**. Marcá **Conductor Especial (-25 años o +60 años)** si corresponde — sube la tarifa de seguro.
8. **Fecha de inicio** / **Fecha final**: la fecha de inicio no puede ser anterior a ahora; la final debe ser posterior a la de inicio.
9. Depósito: por defecto se calcula automáticamente según **[Reglas de depósito](../tarifas/reglas-deposito.md)** y el **Tipo de tarjeta** (débito/crédito) — ver **[Depósito de garantía](deposito.md)**.
10. Guardar. El contrato queda en estado **Nueva**.
11. Botón **"In Progress"** para activarlo → ver **[Ciclo de vida](ciclo-de-vida.md)**.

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

Ver también: **[Facturación](facturacion.md)**, **[Depósito de garantía](deposito.md)**, **[Firma electrónica](firma-electronica.md)**.
