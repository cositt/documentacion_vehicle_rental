# Ubicación, categorías y estado

## Ubicación

Campo **Ubicación** en la ficha del vehículo (ciudad: Málaga, Córdoba, Sevilla...). Se actualiza automáticamente cada vez que un contrato de ese vehículo cambia su **ciudad de devolución** — es decir, la ubicación "oficial" del vehículo en el sistema sigue siempre el último lugar donde se devolvió.

Esta ubicación es la que se muestra como columna en el wizard **[Reservar Vehículo](../reservas/reservar-vehiculo.md)**, y la que se usa como ciudad de recogida por defecto al crear un contrato desde ese wizard.

## Categoría

**Categoría de Vehículo** (`fleet.vehicle.model.category`, ej. "Tipo A", "Tipo B - Furgoneta 22m³ plataforma"). Es el dato **más importante** del vehículo para que el sistema funcione: de ella dependen las [tarifas](../tarifas/reglas-tarifas.md), el [seguro](../tarifas/tarifas-seguro.md) y el [depósito](../tarifas/reglas-deposito.md) automáticos.

!!! danger "Sin categoría, no se puede alquilar"
    Un vehículo sin categoría asignada **no puede usarse en ningún contrato** — el sistema bloquea el guardado con: *"El vehículo seleccionado no tiene una categoría asignada..."*. Es lo primero a revisar si un vehículo "no aparece" o "no deja avanzar" en un contrato.

## Estado — Operativo / En Mantenimiento

| Estado | Qué significa |
|---|---|
| **Operacional** (`available`) | Se puede reservar/asignar a un contrato |
| **En Mantenimiento** (`in_maintenance`) | No aparece como disponible en ningún wizard de reserva |

Botones en la ficha del vehículo:

- **"Under Maintenance"** — pasa a En Mantenimiento. **Bloqueado si el vehículo tiene un contrato En curso**: *"Ya existe un contrato en progreso para este vehículo. Por favor, asegúrese de que el coche sea devuelto antes de cambiar el estado a 'En Mantenimiento'."*
- **"Operational"** — vuelve a Operacional, sin ninguna validación.

!!! warning "El estado no se actualiza solo"
    Tener un contrato En curso **no** pone automáticamente el vehículo en un estado distinto de "Operacional" — son cosas independientes. La disponibilidad real para nuevas reservas la calcula cada wizard cruzando fechas de contratos, no este campo de estado. El estado "Operacional/Mantenimiento" es exclusivamente para sacar de circulación un vehículo por motivos mecánicos.

## Tipo de vehículo

Además de coche/moto estándar, hay soporte para **Furgoneta** como tipo de vehículo en la ficha del **modelo** (no del vehículo individual) — al elegir Furgoneta, aparecen también los campos de asientos y motor igual que en un coche.
