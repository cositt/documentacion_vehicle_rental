# Reservar vehículo (individual)

Es la forma más rápida de reservar un vehículo puntual: filtrás por fecha/categoría/tarifa, el sistema te muestra los vehículos realmente disponibles, y con un clic creás el contrato.

Menú **Reservar Vehículo** — se abre como ventana modal.

## Paso a paso

1. **Cliente** y **Compañía** (obligatorios).
2. **Fecha de inicio** y **Fecha final** (obligatorios).
3. **Tipo de Vehículo** (categoría, obligatorio).
4. **Duración**: al elegirla junto con la fecha de inicio, el sistema autocompleta la fecha final según el rango elegido (podés ajustarla después a mano).
5. (Opcional) **Search Vehicle** — busca por marca o modelo dentro de los resultados.
6. **Rango de Km** (obligatorio).
7. **Tipo de Tarifa**: Estándar o FLEXIRENT.
8. El campo **Tarifa (€/día)** se calcula solo según los 4 filtros anteriores.
9. Aparece la pestaña **"Vehículos Disponibles"** con la lista de vehículos que cumplen todos los filtros: Nombre, Modelo, Matrícula, **Ubicación**, Combustible, Categoría, y un botón **"Reservar"** por fila.
10. Click en **"Reservar"** sobre el vehículo elegido → se crea el contrato (estado **Nueva**) y se abre directamente su ficha.

## Cómo decide qué vehículos mostrar

Un vehículo aparece en la lista solo si:

- Está **Disponible** (no en mantenimiento).
- Es de la categoría elegida.
- No tiene otro contrato **En curso** o **Devuelto** cuyas fechas se crucen con las que pediste.
- No tiene otro contrato **Nueva** (borrador) con vehículo ya asignado que se cruce en fechas — este wizard es más estricto que crear un contrato a mano: también evita ofrecerte un vehículo que otra persona ya está por confirmar.

Si escribiste algo en "Search Vehicle", además filtra por texto en nombre o modelo.

!!! info "Si la tarifa da 0,00 €"
    Significa que no hay ninguna [tarifa cargada](../tarifas/reglas-tarifas.md) que coincida exactamente con la categoría + duración + km + tipo elegidos. El sistema no avisa con un error, simplemente muestra 0 — revisá **Tarifas de Vehículos** o cargá el precio a mano una vez creado el contrato.

## Qué datos trae el contrato creado

Al reservar, el contrato se crea con: vehículo, conductor y datos técnicos (odómetro, año, transmisión, combustible, matrícula) desde la ficha del vehículo, **ciudad de recogida = ubicación actual del vehículo**, datos del cliente, fechas, y el precio calculado en el wizard (siempre como tarifa **por día**, sin importar si elegiste un rango de horas).

Ver también: **[Reserva múltiple](reserva-multiple.md)** (para varios vehículos a la vez), **[Crear contrato manual](../contratos/crear-contrato.md)** (control total campo por campo).
