# Ciclo de vida de un contrato

Un contrato de alquiler (`vehicle.contract`, menú **Contratos**) pasa por hasta 4 estados. Ver la tabla completa en el **[Glosario de estados](../primeros-pasos/glosario.md)**.

```mermaid
stateDiagram-v2
    [*] --> Nueva
    Nueva --> EnCurso: botón "In Progress"
    EnCurso --> Devuelto: botón "Return"
    EnCurso --> Cancelado: botón "Cancel"
    Devuelto --> [*]
    Cancelado --> [*]
```

## 1. Nueva

Estado inicial. Todo es editable: cliente, vehículo, fechas, tipo de tarifa, seguro, depósito. Podés crear el contrato a mano (**[Crear un contrato manual](crear-contrato.md)**) o que se genere automáticamente desde un wizard de reserva, una consulta web o un presupuesto.

## 2. Activar el contrato — botón "In Progress"

Antes de dejar pasar a **En curso**, el sistema valida:

1. Que el **tipo de tarifa por unidad** (`rent_type`: horas/días/semanas/meses/años/km/millas) esté definido.
2. Que **Fecha de inicio** y **Fecha final** estén cargadas.
3. **Solapamiento de fechas**: busca otros contratos del mismo vehículo que estén "En curso" y cuyo rango de fechas se cruce con el nuevo. Si encuentra alguno, bloquea la activación:

    !!! danger "Mensaje real del sistema"
        *"No se puede activar este contrato porque las fechas se solapan con otro(s) contrato(s) en curso para el mismo vehículo..."* (muestra hasta 3 contratos en conflicto con sus fechas).

Si todo está en regla, el contrato pasa a **En curso** y el sistema **abre automáticamente el compositor de correo** con la plantilla de confirmación de reserva, lista para enviar al cliente — solo hay que revisar y pulsar enviar (o cancelar si no querés mandar el mail en ese momento).

!!! tip
    Esta misma validación de solapamiento se revisa de nuevo cada vez que edites las fechas de un contrato ya activo, no solo al activarlo.

## 3. En curso

Con el contrato activo podés:

- Generar cuotas de pago y facturar → **[Facturación](facturacion.md)**
- Ampliar la fecha de devolución → **[Ampliaciones](ampliaciones.md)**
- Cambiar el vehículo asignado → **[Sustitución de vehículo](sustitucion-vehiculo.md)**
- Cargar servicios/gastos extra y facturarlos con el botón **"Create Extra Service Invoice"**

Una vez que se generaron cuotas de pago (`installment_created`), los campos de precio, vehículo y conductor quedan **de solo lectura** — para cambiar el vehículo a partir de ahí usá el flujo de sustitución, no la edición directa.

## 4. Devolver el vehículo — botón "Return"

Visible solo si el contrato está **En curso** y ya se generó al menos una cuota de pago. Pasa el contrato a **Devuelto**. A partir de acá:

- Se habilita **"Damage Invoice"** para facturar daños si los hay → **[Daños y rayones](danos-rayones.md)**
- Se habilita **"Return Deposit Invoice"** para devolver la fianza → **[Devolución y cierre](devolucion-cierre.md)**

## 5. Cancelar — botón "Cancel"

Solo visible mientras el contrato está **En curso** (no se puede cancelar uno "Nueva" ni uno "Devuelto"). Pasa a **Cancelado**. Ahí se habilita **"Cancellation Charge"** para facturar un cargo por cancelación si corresponde, usando la política de cancelación asignada (`cancellation_policy_id`).

## Otras acciones disponibles en cualquier momento

- **"Imprimir Contrato"** — genera el PDF del contrato.
- **"Enviar Contrato"** — genera el PDF y abre el compositor de correo con la plantilla del contrato.
- Botón contador **"Documents"** — documentos del cliente asociados (DNI, carnet).
- Botón contador **"Invoices"** — todas las facturas generadas desde este contrato (alquiler, seguro, depósito, daños, extras, cancelación, ampliaciones).

## Validaciones que pueden bloquearte al guardar

El sistema no te deja guardar/activar un contrato si:

- El precio (**Rent**) es 0 o vacío para el tipo de tarifa elegido.
- La **Fecha de inicio** es anterior al momento actual.
- La **Fecha final** no es posterior a la **Fecha de inicio**.
- El vehículo elegido **no tiene categoría asignada** — necesaria para calcular precio, seguro y depósito automáticos.
- Elegiste `rent_type` = semana/mes/año pero la duración no alcanza el mínimo (7/28/365 días respectivamente).
- Modificaste el precio a mano (distinto del calculado por las tarifas) sin completar **Motivo del Descuento/Modificación** — excepto si el contrato viene de una reserva web.
- Marcaste conductor requerido pero no cargaste su cargo (`driver_charge`).
- El conductor elegido no es también un empleado de la empresa.

Cada una de estas reglas aparece como mensaje de error concreto en pantalla — no son bugs, son validaciones intencionales para evitar contratos mal cargados.
