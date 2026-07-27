# Reserva múltiple

Permite armar en un solo "carrito" varios vehículos para el mismo cliente (por ejemplo, una furgoneta + un turismo para el mismo evento), y al confirmar genera de una vez un **[Contrato Grupo](../contratos/contratos-grupo.md)** más un contrato individual por cada vehículo.

Menú **Reserva Múltiple**.

## Paso a paso

1. Crear un registro nuevo (queda "Borrador" hasta confirmarse).
2. Completar **Cliente** (obligatorio), **Tipo de Pago** y **Tipo de Tarjeta** (para el cálculo del depósito) a nivel general de la reserva.
3. Botón **"Añadir Vehículo"** — abre el mismo asistente de **[Reservar Vehículo](reservar-vehiculo.md)**, con un aviso azul: *"Modo Reserva Múltiple: Al pulsar 'Reservar' el vehículo se añadirá a la reserva múltiple"*. Cliente y Compañía quedan bloqueados (ya vienen de la reserva múltiple).
4. Dentro de ese wizard, filtrás fechas/categoría/duración/km/tarifa igual que en una reserva individual, y pulsás **"Reservar"** sobre el vehículo — en vez de crear un contrato, se agrega como una **línea** a la tabla "Vehículos seleccionados".
5. Repetí el paso 3-4 tantas veces como vehículos necesites (cada vehículo puede tener sus propias fechas, no tienen por qué coincidir).
6. La tabla muestra: Vehículo, Matrícula, Categoría, Recogida, Devolución, Tipo Tarifa, Precio/día. No se edita directo en la tabla — para corregir algo, borrá la línea y volvé a añadir el vehículo con otros filtros.
7. Botón **"Crear Reserva Múltiple"** (pide confirmación): crea el Contrato Grupo (con las fechas mínima/máxima de todas las líneas) y **un contrato por cada línea**, todos vinculados al grupo. Te lleva directo a la ficha del grupo recién creado.

!!! warning
    Tiene que haber al menos un vehículo agregado antes de confirmar. No hay validación de que dos líneas no compartan vehículo o se solapen entre sí — el control de disponibilidad ocurre al momento de añadir cada línea, no al confirmar el conjunto.

## Cancelar

Botón **"Cancelar"** (solo en Borrador, pide confirmación) — pasa el estado a Cancelada. No hay vuelta atrás desde Completada/Cancelada.

Ver también: **[Contratos grupo](../contratos/contratos-grupo.md)**.
