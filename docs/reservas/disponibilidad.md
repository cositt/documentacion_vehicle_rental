# Disponibilidad

Menú **Disponibilidad** — un diagrama de Gantt de solo lectura para ver de un vistazo qué vehículo está ocupado en qué fechas.

## Cómo leerlo

- Las filas se agrupan **por vehículo**: la primera vez que aparece un vehículo se crea una fila padre; cada reserva/contrato de ese vehículo aparece debajo como una barra en el tiempo.
- Cada barra corresponde a un contrato con fechas cargadas, en cualquier estado excepto **Cancelado** (incluye Nueva, En curso y Devuelto).
- Columnas: Vehículo, Fecha de inicio, Fecha de fin, Duración (calculada sola).
- Clic en una barra abre directamente la ficha de ese contrato (en modo consulta).

!!! info "Qué NO muestra"
    No hay selector de rango de fechas ni filtro por categoría — se ven todos los contratos activos de la compañía a la vez. Tampoco distingue con color el estado del contrato (Nueva vs En curso vs Devuelto se ven igual).

## Para qué usarla

Es la vista rápida para responder "¿tengo algo libre esta semana?" antes de ir al wizard **[Reservar Vehículo](reservar-vehiculo.md)** — ahí el sistema ya filtra automáticamente por disponibilidad real, pero esta pantalla te da el panorama completo de toda la flota de un vistazo.
