# Depósito de garantía

## Cómo se calcula (modo automático, por defecto)

El contrato trae marcado **"Use Deposit From Rule"** (usar depósito calculado por regla) por defecto. Con esto activo:

1. Elegís el **Tipo de tarjeta** (`deposit_card_type`): **Tarjeta de Débito** o **Tarjeta de Crédito**.
2. El sistema busca en **[Reglas de depósito](../tarifas/reglas-deposito.md)** la regla vigente para la categoría del vehículo + tipo de tarjeta + fecha de hoy.
3. Esa regla define el depósito como **importe fijo**, **porcentaje sobre el alquiler**, o la **suma** o el **máximo** de ambos (según cómo esté configurada la regla), respetando un mínimo y máximo.
4. El campo **Deposit** se calcula solo y queda en **solo lectura**.
5. Si cambiás el vehículo o el tipo de tarjeta, el depósito se recalcula automáticamente.

## Modo manual

Desmarcá **"Use Deposit From Rule"** para escribir el importe del depósito (**Deposit**) a mano. Útil para casos excepcionales que no encajan en ninguna regla.

!!! info
    Si no hay ninguna regla de depósito calculable para ese vehículo/tarjeta, el sistema desactiva automáticamente **"¿Hay depósito?"** — no se cobra depósito por defecto en ese caso, salvo que lo actives y lo cargues a mano.

## Cómo se cobra

El depósito **no se factura por separado**: su importe se incluye como una línea más dentro de la **primera factura de cuota** que generes para el contrato (botón "Create Invoice" de la cuota, ver **[Facturación](facturacion.md)**). No hace falta ningún paso extra para cobrarlo — simplemente aparece sumado en esa factura.

## Devolver el depósito

Una vez el contrato está **Devuelto** y ya existe la factura que incluyó el depósito, aparece el botón **"Return Deposit Invoice"**. Abre un asistente simple:

1. Muestra el **Total del depósito** cobrado (solo lectura).
2. Campo **Importe a devolver** — viene precargado con el total, pero podés reducirlo si retenés parte por algún cargo (daños, limpieza, etc.).
3. Botón **"Create Invoice"** genera una **nota de crédito** por ese importe, vinculada al contrato.

Ver el flujo completo de cierre en **[Devolución y cierre](devolucion-cierre.md)**.
