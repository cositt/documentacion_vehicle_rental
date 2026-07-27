# Facturación

El contrato **no se factura de una sola vez** por defecto — el flujo estándar es por **cuotas de pago** (installments), que después se facturan individualmente e incluyen automáticamente todos los conceptos pendientes (alquiler, seguro, depósito, km extra, servicios extra).

## 1. Definir el tipo de pago

En el contrato, campo **Payment Type**: **Diario**, **Semanal**, **Mensual**, **Trimestral**, **Anual** o **Pago Completo**.

## 2. Generar las cuotas — botón "Create Installment"

- Requiere: **Payment Type** elegido y que el total del alquiler sea mayor a cero.
- El sistema reparte el importe total en N cuotas (`vehicle.payment.option`, visibles en la pestaña **"Vehicle Payment Details"**) según el tipo elegido — por ejemplo, un pago por cada día, o cuotas mensuales prorrateando los días de cada mes, con un ajuste final si sobra importe.
- Una vez generadas, el contrato marca **`installment_created`** y **bloquea la edición** de precio, vehículo y conductor — para esos cambios usá **[Sustitución de vehículo](sustitucion-vehiculo.md)** o **[Ampliaciones](ampliaciones.md)**.

## 3. Facturar cada cuota

Cada fila de la pestaña "Vehicle Payment Details" tiene su propio botón **"Create Invoice"**. Al facturar una cuota, la factura generada incluye automáticamente, si corresponde:

- El importe de alquiler de esa cuota.
- El **seguro** del período (si el contrato tiene seguro contratado).
- El **depósito de garantía** completo — solo en la primera factura que se genere (ver **[Depósito](deposito.md)**).
- Los **km extra** de FLEXIRENT, si se excedió lo incluido en el paquete.
- Los **servicios extra** pendientes de facturar.

## 4. Facturación automática por cron

Existe una tarea programada que revisa diariamente todos los contratos **En curso** y, para las cuotas cuya fecha de pago es hoy, genera la factura automáticamente — no hace falta entrar al contrato y apretar el botón si no querés.

## 5. Otras facturas puntuales del contrato

| Botón | Cuándo aparece | Qué genera |
|---|---|---|
| **Create Extra Service Invoice** | Hay servicios extra cargados sin facturar | Factura con todas las líneas de la pestaña "Extra Services" |
| **Extra Charge Invoice** | Hay cargos extra activados | Factura por los cargos extra del contrato |
| **Damage Invoice** | Contrato **Devuelto** y sin factura de daños aún | Ver **[Daños y rayones](danos-rayones.md)** |
| **Cancellation Charge** | Contrato **Cancelado** y sin factura de cancelación | Cargo según la política de cancelación asignada |
| **Return Deposit Invoice** | Contrato Devuelto, con depósito ya facturado | Nota de crédito por la devolución del depósito |

## Dónde ver todas las facturas de un contrato

Botón contador **"Invoices"** en la cabecera del contrato — agrupa **todas** las facturas generadas desde cualquiera de los botones anteriores (alquiler, seguro, depósito, daños, extras, cancelación, ampliaciones, sustituciones).

## Aviso automático de pago

Cuando cualquier factura vinculada a un contrato se marca como **pagada** en Odoo, el sistema publica automáticamente un mensaje en el historial del contrato (💰 *Factura Pagada*) con el importe y un enlace a la factura — no hace falta ir a buscarlo a Contabilidad.

## Contratos Grupo: factura consolidada

Si el contrato pertenece a un **[Contrato Grupo](contratos-grupo.md)**, además de facturar cada contrato individual existe el botón **"Facturar Período"** en el grupo, que genera **una única factura** con los conceptos pendientes de todos los vehículos del grupo, cada línea identificada con `[Vehículo XYZ]`.

## Requisito técnico

Para poder facturar (cualquiera de los botones anteriores) tiene que existir un **diario de ventas** configurado en la compañía. Si no existe, el sistema avisa: *"No se puede crear la factura: no existe un diario de ventas configurado para la compañía..."* — revisar Contabilidad → Configuración → Diarios.
