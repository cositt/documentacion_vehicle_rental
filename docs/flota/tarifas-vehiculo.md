# Tarifas por vehículo

La ficha del vehículo (menú **Vehículos**) tiene dos grupos de campos de tarifa propios:

- **Rent Details**: Alquiler por Hora, por Día, Semana, Mes, Año, Km, Milla.
- **Extra Charge Details**: el mismo desglose para recargos extra.

## Cómo se relacionan con el precio real del contrato

**No son la fuente de precio automático.** El precio que se calcula solo en el wizard de reserva y en el contrato viene de las **[Reglas de tarifas por categoría](../tarifas/reglas-tarifas.md)**, no de estos campos del vehículo individual.

Estos campos de la ficha del vehículo funcionan como valores de referencia manual — útiles si necesitás consultar rápido "cuánto sale este coche puntual", pero cargarlos acá **no** cambia lo que el sistema calcula automáticamente al reservar o crear un contrato.

!!! tip "Dónde cargar el precio real"
    Para que el precio se calcule solo al reservar, la tarifa tiene que estar cargada en **[Tarifas de Vehículos](../tarifas/reglas-tarifas.md)**, asociada a la **categoría** del vehículo — no en la ficha individual del vehículo.
