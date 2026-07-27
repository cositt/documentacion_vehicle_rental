# Gastos del vehículo

Además de las [solicitudes de mantenimiento](solicitudes.md) (que generan facturas de proveedor), podés registrar **gastos sueltos** asociados a un vehículo (combustible, peajes, multas, lo que sea) usando el módulo de Gastos de Odoo integrado en la ficha del vehículo.

## Cómo cargarlos

1. En la ficha del vehículo (menú **Vehículos**), marcá la casilla **"¿Hay Gastos del Vehículo?"**.
2. Aparece la pestaña **"Vehicle Expenses"** con la grilla completa de gastos — es el mismo formulario de Gastos estándar de Odoo, embebido acá.
3. Al crear un gasto desde esta pestaña, el **conductor** del vehículo se precarga automáticamente; si ese conductor tiene un único empleado vinculado, también se autocompleta el empleado responsable.
4. Cargá producto de gasto, importe, y adjuntá el recibo si corresponde.

## Dónde más aparecen

Los gastos también pueden quedar vinculados a un **contrato de alquiler** concreto (campo interno del gasto), y en la búsqueda estándar de Gastos de Odoo podés agrupar por Vehículo, Conductor o Contrato una vez que estos campos están cargados.
