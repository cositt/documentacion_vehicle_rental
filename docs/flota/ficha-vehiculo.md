# Ficha de vehículo

Menú **Vehículos**. Cada vehículo es un registro `fleet.vehicle` con todos los campos estándar de Odoo (Modelo, Matrícula, Etiquetas, Conductor) más las secciones propias de Sunsetrent.

## Cabecera

- **Barra de estado**: **Operacional** / **En Mantenimiento** (ver **[Ubicación, categorías y estado](ubicacion-categorias-estado.md)**).
- Cinta visual verde "OPERACIONAL" o roja "EN MANTENIMIENTO" sobre la foto del vehículo.
- Botones: **"Under Maintenance"**, **"Operational"**, **"Crear Solicitud de Mantenimiento"**.

## Botones contadores (arriba a la derecha)

| Botón | Qué abre |
|---|---|
| **Rental Contracts** | Todos los contratos de alquiler de este vehículo |
| **M. Requests** | Solicitudes de mantenimiento de este vehículo (solo visible si hay alguna) |
| **Maintenance Bills** | Facturas de proveedor generadas por mantenimiento (solo visible si hay alguna) |

## Campos propios de Sunsetrent en el formulario

- **Ubicación** (ciudad donde está el vehículo — Málaga/Córdoba/Sevilla) y **Horario de Mantenimiento**, justo después de los campos estándar.
- **¿Hay Gastos del Vehículo?** — al marcarla aparece una pestaña **"Vehicle Expenses"** con la grilla completa de gastos (`hr.expense`) asociados a este vehículo, con el conductor precargado.
- Grupo **"Rent Details"**: tarifas de referencia del vehículo (Alquiler por Día, por Semana, Mes, Año, Km, Milla, Hora).
- Grupo **"Extra Charge Details"**: recargos equivalentes por unidad extra.

!!! info "Sobre las tarifas del vehículo"
    Estos campos de tarifa están disponibles para consulta/edición directa en la ficha, pero **el motor de precios automático del contrato no los usa** — usa las **[Reglas de tarifas](../tarifas/reglas-tarifas.md)** por categoría. Tratalos como referencia manual, no como la fuente de precio real del sistema.

Ver también: **[Tarifas por vehículo](tarifas-vehiculo.md)**, **[Solicitudes de mantenimiento](../mantenimiento/solicitudes.md)**.
