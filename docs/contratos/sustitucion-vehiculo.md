# Sustitución de vehículo

Permite **reemplazar el vehículo asignado a un contrato en curso** por otro, sin cancelar ni recrear el contrato — por ejemplo, si el coche se avería, tiene un accidente, entra a mantenimiento programado, el cliente pide cambio de categoría, o cualquier otro motivo.

## Cuándo se puede usar

Solo con el contrato en estado **En curso**. Botón **"Sustituir Vehículo"** en la ficha del contrato.

## El asistente tiene 4 pasos

### Paso 1 — Inspección del vehículo actual
Registrás el estado del vehículo que se retira: **kilometraje**, **nivel de combustible** (Vacío / 1-4 / 2-4 / 3-4 / Lleno), si tiene daños (descripción + monto), y podés usar **"Pintar Daños"** para marcarlos sobre una imagen.

!!! warning
    El kilometraje de devolución no puede ser menor al último odómetro registrado en el contrato.

### Paso 2 — Elegir el vehículo sustituto
Elegís el **Motivo**: Avería del Vehículo, Accidente, Mantenimiento Programado, Mejora de Categoría, Reducción de Categoría, Solicitud del Cliente, Otro Motivo. Después el **Vehículo Sustituto** — la lista solo muestra vehículos disponibles, distintos al actual y sin contratos que se solapen con el período del contrato.

### Paso 3 — Inspección del vehículo sustituto
Kilometraje de entrega (viene precargado del odómetro del vehículo), nivel de combustible, daños previos con opción de "Pintar Daños".

### Paso 4 — Confirmación y documentos
Resumen completo, diferencia de precio calculada (si aplica), y dos casillas:

- **Aplicar diferencia de precio al contrato** (marcada por defecto)
- **Generar Addendum al Contrato** (marcada por defecto)

Más firma del cliente y de la empresa.

## Qué pasa al confirmar

1. Se crea el registro histórico de la sustitución (queda guardado permanentemente, no se puede editar después).
2. El **vehículo original vuelve a estar disponible** en la flota.
3. Se registran los movimientos de kilometraje de ambos vehículos.
4. **El contrato pasa a apuntar directamente al vehículo nuevo** — es el mismo contrato, solo cambia el vehículo asignado.
5. Si hubo daños con monto, se genera automáticamente una factura de daños.
6. Si hay diferencia de precio y la aplicaste, se genera automáticamente una factura (o nota de crédito, si la diferencia es a favor del cliente) por ese ajuste.
7. Si pediste el addendum, se genera el PDF y queda adjunto en el historial del contrato.
8. Queda un mensaje en el historial del contrato con fecha, motivo, vehículos (con matrículas), kilometraje y enlace al registro de la sustitución.

## Historial de sustituciones

Botón contador **"Sustituciones"** en la cabecera del contrato, o menú global **Sustituciones de Vehículos** para ver todas las del sistema (con filtros por daños, diferencia de precio, addendum generado y motivo).
