# Contratos grupo

Un **Contrato Grupo** agrupa varios contratos de vehículo individuales bajo un mismo cliente, para gestionarlos y **facturarlos de forma consolidada** — útil cuando un cliente alquila varios vehículos a la vez (flota para un evento, empresa, etc.).

Se crea automáticamente desde **[Reserva Múltiple](../reservas/reserva-multiple.md)**, o podés añadir vehículos a uno existente.

## Cómo se ve

- **Referencia**: autogenerada con prefijo `GRP-` (ej. `GRP-0001`).
- **Cliente**, fechas generales, tipo de pago y tarjeta de depósito — se pueden fijar a nivel de grupo y se propagan a los contratos hijos.
- Pestaña **"Vehículos / Contratos"**: lista de los contratos individuales del grupo (solo lectura, no se crean/editan desde ahí).
- **Total** y **Depósito total**: suma automática de todos los contratos hijos.

## Estado del grupo (se calcula solo, no hay botón manual)

| Estado | Cuándo se da |
|---|---|
| **Borrador** | Ningún contrato hijo activado todavía |
| **Activo** | Hay contratos hijos en curso |
| **Devolución Parcial** | Coexisten contratos activos y ya devueltos |
| **Finalizado** | Todos los contratos hijos están devueltos |
| **Cancelado** | Todos los contratos hijos están cancelados |

## Añadir un vehículo al grupo

Botón **"Añadir Vehículo"** (visible salvo si el grupo está Finalizado/Cancelado) — abre el mismo wizard de **[Reservar Vehículo](../reservas/reservar-vehiculo.md)**, precargado con cliente/fechas/tarifa del grupo. Cada vehículo que reservás desde ahí se agrega como un nuevo contrato hijo vinculado al grupo.

## Facturar el grupo — botón "Facturar Período"

Genera **una única factura** que junta:

- Cuotas pendientes de todos los contratos activos/devueltos del grupo.
- Contratos sin cuotas generadas: una línea directa de alquiler.
- Depósito, seguro y servicios extra de cada uno.

Cada línea queda identificada con el vehículo entre corchetes, ej. `[Mercedes/Benz/1213123] Alquiler`. Requiere que haya al menos un contrato activo y al menos un concepto pendiente de facturar.

!!! tip
    Cambiar el **Tipo de tarjeta** en el grupo actualiza automáticamente el tipo de tarjeta (y por lo tanto el depósito calculado) en **todos** los contratos hijos.

Ver también: **[Reserva múltiple](../reservas/reserva-multiple.md)**, **[Facturación](facturacion.md)**.
