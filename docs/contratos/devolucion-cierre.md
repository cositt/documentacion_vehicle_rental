# Devolución y cierre de contrato

## 1. Abrir el asistente — botón "Devuelto"

Visible solo si el contrato está **En curso** y ya se generó al menos una cuota de pago.

!!! info "Pulsarlo no cierra el contrato"
    El botón abre el **asistente de devolución**, una ventana donde se registra en qué estado vuelve el vehículo. El contrato sigue **En curso** hasta que pulsás *Confirmar Devolución*. Si cerrás la ventana sin confirmar, no pasó nada.

## 2. Rellenar el asistente

| Sección | Campo | ¿Obligatorio? |
|---|---|---|
| Kilometraje y combustible | **Kilometraje de Devolución** | Sí — no puede ser menor que el de la entrega |
| | Kilómetros Recorridos | Se calcula solo mientras escribís |
| | **Combustible en Devolución** | Sí |
| Inspección de daños | **He inspeccionado el vehículo** | Sí — hay que pronunciarse |
| | El vehículo presenta daños | Aparece al marcar la inspección |
| | Descripción de los daños | Sí, si marcaste que hay daños |
| | Importe estimado | **No** — puede quedar a cero |
| Firma | Solicitar firma del cliente | No, pero si la marcás no deja cerrar sin ella |
| Cierre | Enviar email de cierre al cliente | Marcado por defecto |

!!! tip "El importe puede quedar a cero"
    El peritaje suele llegar después de que el cliente se fue. Confirmá la devolución con el importe a cero y facturá los daños más adelante desde la ficha de la devolución. Mientras el importe sea cero, la casilla *Facturar los daños ahora* ni aparece.

### Orden de trabajo de la inspección

El formulario sigue el orden del mostrador: **marcar → describir → valorar**.

1. **Marcar daños sobre imagen** — abre el editor para señalarlos sobre el dibujo del vehículo. Aparece en cuanto marcás que hay daños; no hace falta rellenar antes ni importe ni descripción.
2. **Descripción** — qué se detectó.
3. **Importe** — al final, y solo si ya se conoce.

Sobre el editor de daños:

- Al salir se vuelve al asistente con **todo lo tecleado intacto**: kilometraje, combustible, inspección, notas.
- Con marcas ya guardadas, el botón se reemplaza por **Editar marcas** —reabre el editor con lo pintado, para añadir o borrar encima— y **Quitar marcas**, que empieza de cero.
- El lápiz y la papelera propios de Odoo no aparecen sobre la imagen: usá esos dos botones.

## 3. Confirmar la devolución

Al pulsar **Confirmar Devolución**, en una sola acción:

1. Se crea el **registro de devolución** con el estado del vehículo a la entrega y a la vuelta.
2. Se anota la lectura en el **histórico del odómetro** del vehículo.
3. El **vehículo queda liberado** y vuelve a ofrecerse para otros alquileres.
4. Se actualiza el kilometraje del contrato.
5. El contrato pasa a **Devuelto**.
6. Se genera el **acta de devolución en PDF** y se adjunta al contrato.
7. Se publica un **resumen en el historial** del contrato.
8. Se envía al cliente el **email de cierre** con el acta adjunta, si dejaste la casilla marcada.

!!! warning "Cliente sin email"
    Si el cliente no tiene correo configurado, el asistente lo avisa antes de confirmar y deja constancia en el historial en vez de fallar.

### El acta de devolución

Es el documento que se firma y se entrega: datos del alquiler, estado del vehículo comparando entrega y devolución, resultado de la inspección y firmas.

Cuando hay daños **sin valorar**, el acta no inventa importes — usa la cláusula de que la reparación *«se determinará mediante la correspondiente valoración y le será comunicado»*. El historial del contrato, en ese caso, dice **«importe pendiente de valorar»** en lugar de 0,00 €.

Las devoluciones quedan listadas en el menú **Devoluciones de Vehículos** y en el botón contador *Devoluciones* del contrato.

## 4. Actualizar datos del vehículo (opcional)

Botón **"Actualizar datos del vehículo"** — vuelca al vehículo (año de modelo, transmisión, combustible, odómetro) los valores capturados en el contrato.

!!! warning
    Exige que el **odómetro final** (`last_odometer`) sea mayor al odómetro actual del vehículo. Si no, el aviso indica cuál es el valor actual para que sepas qué poner.

## 5. Facturar daños

- **En el acto**: escribí el importe en el asistente y marcá *Facturar los daños ahora*.
- **Más adelante**: confirmá con importe cero y, cuando llegue la valoración, abrí **Devoluciones de Vehículos** → la devolución → poné el importe → **Crear Factura de Daños**.

No deja facturar dos veces los mismos daños. Ver también **[Daños y rayones](danos-rayones.md)**.

## 6. Devolver el depósito

Ver **[Depósito de garantía](deposito.md)** — botón "Return Deposit Invoice", genera una nota de crédito por el importe a devolver (podés ajustarlo si retenés parte).

## 7. Checklist de cierre completo

1. ☐ Pulsar **"Devuelto"** para abrir el asistente.
2. ☐ Registrar kilometraje, combustible y marcar la inspección.
3. ☐ Si hay daños: marcarlos en el editor y describirlos. El importe, si ya se conoce.
4. ☐ **"Confirmar Devolución"** — genera acta, libera el vehículo y avisa al cliente.
5. ☐ **"Return Deposit Invoice"** para devolver la fianza (total o parcial).
6. ☐ Revisar el botón contador **"Invoices"** — todas las facturas deberían estar pagadas o gestionadas.
7. ☐ Si el vehículo necesita taller, usá **"En mantenimiento"** en su ficha (menú **Vehículos**).

## Errores del asistente

| Mensaje | Qué falta |
|---|---|
| *"Debe indicar el kilometraje de devolución"* | El odómetro. Debe ser mayor o igual al de entrega |
| *"Debe indicar el nivel de combustible de la devolución"* | El combustible |
| *"Debe confirmar que ha inspeccionado el vehículo…"* | La casilla de inspección, obligatoria aunque no haya daños |
| *"Ha marcado que hay daños: describa los daños detectados"* | La descripción. El importe, en cambio, puede quedar a cero |
| *"Ha solicitado la firma del cliente…"* | Recoger la firma, o desmarcar la casilla |
| *"Solo se pueden devolver vehículos de contratos en progreso"* | El contrato ya no está En curso |

## Cancelar en vez de devolver

Si el alquiler se cancela (no llegó a devolverse por uso normal), usá **"Cancel"** en vez de "Devuelto" — solo disponible mientras el contrato está **En curso**. Ver **[Ciclo de vida](ciclo-de-vida.md)** y el botón **"Cancellation Charge"** para cobrar un cargo según la política de cancelación asignada.
