# Flujos completos paso a paso

Esta página junta, con ejemplos concretos, todos los procedimientos habituales del sistema. Cada flujo enlaza a la página de referencia con el detalle completo de cada pantalla.

## Flujo 1 — Reservar un vehículo puntual

> Cliente llama pidiendo una furgoneta del 28/07 al 09/08 en Málaga.

1. Menú **[Reservar Vehículo](../reservas/reservar-vehiculo.md)**.
2. Cliente, fechas 28/07–09/08, Tipo de Vehículo = "Tipo B - Furgoneta", Duración "6-10d" o similar, Rango de Km, Tipo de Tarifa Estándar.
3. En "Vehículos Disponibles" aparece la furgoneta libre en esas fechas, con su columna **Ubicación** mostrando Málaga.
4. Clic en **"Reservar"** → se crea el contrato en estado **Nueva**, con ciudad de recogida ya precargada = Málaga.
5. Revisar seguro y depósito (se calculan solos), y pulsar **"In Progress"** para activar → dispara el mail de confirmación al cliente.

Detalle: **[Reservar vehículo](../reservas/reservar-vehiculo.md)**, **[Crear contrato manual](../contratos/crear-contrato.md)**.

## Flujo 2 — Reservar varios vehículos a la vez (evento/empresa)

1. Menú **[Reserva Múltiple](../reservas/reserva-multiple.md)** → nuevo, cargar cliente y tipo de pago.
2. **"Añadir Vehículo"** las veces que haga falta (una por cada vehículo, con sus propias fechas si difieren).
3. **"Crear Reserva Múltiple"** → se genera el **Contrato Grupo** con todos los contratos individuales adentro.

Detalle: **[Reserva múltiple](../reservas/reserva-multiple.md)**, **[Contratos grupo](../contratos/contratos-grupo.md)**.

## Flujo 3 — Consulta web que se convierte en contrato

1. La consulta llega a **[Consultas de Reserva](../reservas/consultas-reserva.md)** (o se carga a mano).
2. Si falta vehículo concreto, **"Convertir a Oportunidad"** (busca/crea cliente y asigna vehículo disponible).
3. **"Crear Contrato"** — si el cliente ya pagó online, el precio y los días se completan solos desde el pago.

Detalle: **[Consultas de reserva](../reservas/consultas-reserva.md)**.

## Flujo 4 — De presupuesto a contrato

1. Presupuesto de venta con vehículo y fechas cargados en la pestaña "Detalles del Alquiler".
2. Confirmar el pedido.
3. **"Crear Contrato de Vehículo"** → completar el precio a mano en el contrato resultante (este camino no lo trae automático).

Detalle: **[Presupuesto a contrato](../reservas/presupuesto-a-contrato.md)**.

## Flujo 5 — Ciclo completo de un contrato: activar, cobrar y devolver

1. Contrato en **Nueva** → completar tipo de tarifa, fechas, seguro → **"In Progress"**.
2. Elegir **Payment Type** → **"Create Installment"** para generar las cuotas.
3. Facturar cada cuota con su botón **"Create Invoice"** (incluye alquiler + seguro + depósito en la primera).
4. Al devolver el vehículo: **"Return"**.
5. Si hay daños: **"Damage Invoice"**. Si no: directo a **"Return Deposit Invoice"** para devolver la fianza.

Detalle: **[Ciclo de vida](../contratos/ciclo-de-vida.md)**, **[Facturación](../contratos/facturacion.md)**, **[Depósito](../contratos/deposito.md)**, **[Devolución y cierre](../contratos/devolucion-cierre.md)**.

## Flujo 6 — Ampliar un contrato en curso

> El cliente quiere quedarse 5 días más.

1. Desde el contrato En curso, **"Ampliar contrato"** → nueva fecha de fin, tarifa diaria.
2. **"Enviar a firmar"** (o "Marcar como enviado" si no usás Sign) → el cliente firma → estado **Firmado**.
3. **"Crear factura"** → se factura la ampliación y **la fecha de fin del contrato original se actualiza sola**.

Detalle: **[Ampliaciones](../contratos/ampliaciones.md)**.

## Flujo 7 — Sustituir el vehículo por avería

1. Contrato En curso, botón **"Sustituir Vehículo"**.
2. Paso 1: kilometraje y combustible del vehículo que se retira.
3. Paso 2: motivo "Avería del Vehículo" + elegir el sustituto entre los disponibles.
4. Paso 3: inspección del vehículo nuevo.
5. Paso 4: confirmar, con firma de cliente y empresa → **"Confirmar Sustitución"**.
6. El contrato queda apuntando al vehículo nuevo; el viejo vuelve a estar disponible.

Detalle: **[Sustitución de vehículo](../contratos/sustitucion-vehiculo.md)**.

## Flujo 8 — Registrar y facturar un daño

1. Contrato **Devuelto** → pestaña "Daños del Vehículo" → **"Abrir Editor de Daños"** para marcar dónde está el daño.
2. Botón **"Damage Invoice"** → cargar descripción e importe → **"Create Invoice"** (se publica sola).

Detalle: **[Daños y rayones](../contratos/danos-rayones.md)**.

## Flujo 9 — Contrato grupal con factura consolidada

1. Se generó el grupo desde una [Reserva Múltiple](../reservas/reserva-multiple.md), o agregás vehículos a uno existente con **"Añadir Vehículo"**.
2. Activar cada contrato hijo individualmente ("In Progress").
3. Al final del período, **"Facturar Período"** en el grupo → una sola factura con todos los vehículos.

Detalle: **[Contratos grupo](../contratos/contratos-grupo.md)**.

## Flujo 10 — Mantenimiento preventivo de un vehículo

1. Configurar una vez el **[Horario de Mantenimiento](../mantenimiento/horarios.md)** (ej. "Cada 90 días") y asignarlo en la ficha del vehículo.
2. El sistema genera solo las solicitudes periódicas — no hace falta crearlas a mano.
3. En **[Solicitudes de mantenimiento](../mantenimiento/solicitudes.md)**, cargar repuestos/servicios usados → **"Create Bill"** para facturar al proveedor.
4. Mientras el vehículo está en el taller: en su ficha, **"Under Maintenance"** (bloqueado si tiene un contrato en curso).
5. Al terminar: **"Operational"**.

Detalle: **[Horarios de mantenimiento](../mantenimiento/horarios.md)**, **[Solicitudes de mantenimiento](../mantenimiento/solicitudes.md)**.

## Flujo 11 — Cancelar un contrato

1. Contrato **En curso** (no se puede cancelar uno Nueva ni uno Devuelto) → botón **"Cancel"**.
2. Elegir la **Política de Cancelación** aplicable en la pestaña correspondiente.
3. **"Cancellation Charge"** para facturar el cargo de cancelación, si corresponde.

Detalle: **[Ciclo de vida](../contratos/ciclo-de-vida.md)**, **[Políticas de cancelación](../tarifas/politicas-cancelacion.md)**.

## Flujo 12 — Reserva desde la web pública con pago online

1. Cliente entra por el enlace "Booking Enquiry" del sitio, elige categoría, ubicación y fechas.
2. Completa sus datos personales, DNI y carnet, y el número de tarjeta (para calcular el depósito según débito/crédito).
3. **"Continuar con la reserva"** → pasa a la pasarela de **Redsys** a cargar los datos completos de la tarjeta.
4. Tras el pago, vuelve a una pantalla de confirmación. En el sistema se crea automáticamente una **[Consulta de Reserva](../reservas/consultas-reserva.md)** con todos sus datos (y la factura de depósito ya pagada, si corresponde).
5. El equipo revisa la consulta en **Consultas de Reserva**, le asigna el vehículo concreto y pulsa **"Crear Contrato"** — el precio y los días pagados se completan solos desde el pago.

!!! danger
    Antes de operar con clientes reales, confirmar que Redsys está apuntando a producción y no a sandbox — ver el aviso completo en **[Pago online con Redsys](../web-publica/pago-redsys.md)**.

Detalle: **[Flujo del cliente en la web](../web-publica/flujo-cliente.md)**, **[Pago online con Redsys](../web-publica/pago-redsys.md)**.
