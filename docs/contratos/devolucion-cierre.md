# Devolución y cierre de contrato

## 1. Devolver el vehículo — botón "Return"

Visible solo si el contrato está **En curso** y ya se generó al menos una cuota de pago. Al pulsarlo, el contrato pasa a **Devuelto**.

## 2. Actualizar datos del vehículo (opcional, antes o después de devolver)

Botón **"Update Vehicle Data"** — vuelca al vehículo (año de modelo, transmisión, combustible, odómetro) los valores capturados en el contrato.

!!! warning
    Exige que el **odómetro final** (`last_odometer`) sea mayor al odómetro actual del vehículo — si no, avisa: *"Por favor, añada un valor de odómetro final mayor que el valor actual"*.

## 3. Facturar daños, si los hay

Ver **[Daños y rayones](danos-rayones.md)** — botón "Damage Invoice".

## 4. Devolver el depósito

Ver **[Depósito de garantía](deposito.md)** — botón "Return Deposit Invoice", genera una nota de crédito por el importe a devolver (podés ajustarlo si retenés parte).

## 5. Checklist de cierre completo

1. ☐ Registrar kilometraje final y estado del vehículo.
2. ☐ Pulsar **"Return"** para pasar el contrato a Devuelto.
3. ☐ Si hay daños: **"Update Vehicle Data"** y/o **"Damage Invoice"**.
4. ☐ **"Return Deposit Invoice"** para devolver la fianza (total o parcial).
5. ☐ Revisar el botón contador **"Invoices"** — todas las facturas del contrato deberían estar pagadas o gestionadas.
6. ☐ Si el vehículo necesita mantenimiento, usá **"Under Maintenance"** en su ficha (menú **Vehículos**) — recordá que solo se puede si no queda ningún contrato en curso sobre ese vehículo.

## Cancelar en vez de devolver

Si el alquiler se cancela (no llegó a devolverse por uso normal), usá **"Cancel"** en vez de "Return" — solo disponible mientras el contrato está **En curso**. Ver **[Ciclo de vida](ciclo-de-vida.md)** y el botón **"Cancellation Charge"** para cobrar un cargo según la política de cancelación asignada.
