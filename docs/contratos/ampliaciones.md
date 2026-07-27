# Ampliaciones (extender un contrato)

Una **Ampliación** extiende la **fecha de devolución** de un contrato ya activo, cobrando los días adicionales a una tarifa diaria. No cambia el vehículo ni agrega otros cargos — es específicamente para alargar la duración.

## Cómo crear una

1. Desde la ficha del contrato (estado distinto de Devuelto/Cancelado), botón **"Ampliar contrato"**.
2. Se abre un formulario nuevo con **Fecha de fin actual** (solo lectura) y **Tarifa diaria** precargada con el precio del contrato (editable).
3. Cargá la **Nueva fecha de fin** — tiene que ser posterior a la fecha de fin actual.
4. El sistema calcula solo: **Días de ampliación** × **Tarifa diaria** = **Importe de la ampliación**.

## Estados de la ampliación

`Borrador` → `Enviado a firmar` → `Firmado` → `Facturado` (o `Cancelado` en cualquier punto antes de facturar).

## Flujo de firma

- Botón **"Enviar a firmar"**: intenta abrir un envío de **Odoo Sign** al cliente del contrato. Si el módulo Sign no está disponible, el sistema lo marca directamente como "Enviado" y avisa que uses **"Marcar como firmado"** manualmente cuando el cliente firme en papel/otro medio.
- Botón **"Marcar como enviado"**: pasa a "Enviado" sin usar Sign (por si lo mandás por otro canal).
- Botón **"Marcar como firmado"**: para firma presencial, sin pasar por Sign.
- Si se usó Odoo Sign y el cliente completa la firma electrónica, el estado pasa a **Firmado** automáticamente, sin que tengas que hacer nada.

!!! danger "Requisito"
    Para enviar a firmar, el contrato debe tener cliente asignado. Sin cliente: *"El contrato no tiene cliente asignado."*

## Facturar la ampliación

Botón **"Crear factura"** (solo disponible cuando el estado es **Firmado**, y solo una vez). Al facturar:

- Se genera la factura por los días de ampliación a la tarifa acordada.
- **La fecha de fin del contrato original se actualiza automáticamente** a la nueva fecha — este es el efecto real de "ampliar" el contrato.

!!! warning
    No se puede facturar una ampliación que no esté firmada (*"Solo se puede facturar una ampliación que esté firmada."*), ni facturarla dos veces.

## Cancelar una ampliación

Botón **"Cancelar"** — disponible en cualquier estado excepto "Facturado" (una ampliación ya facturada no se puede cancelar).

## Ver todas las ampliaciones de un contrato

Pestaña **"Ampliaciones"** en la ficha del contrato, o botón contador **"Ampliaciones"** en la cabecera. También hay un menú global **Ampliaciones** (filtra por defecto solo borradores) para gestionar todas las del sistema — aunque el punto de entrada normal es siempre el botón "Ampliar contrato" desde el contrato en cuestión.
