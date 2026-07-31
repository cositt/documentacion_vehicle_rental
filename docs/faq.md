# Preguntas frecuentes

## "No encuentro categoría del vehículo, no me deja guardar el contrato"

El vehículo no tiene **categoría** asignada. Es obligatoria: de ella dependen tarifa, seguro y depósito automáticos. Asignala en **Vehículos** → ficha del vehículo. Ver **[Ubicación, categorías y estado](flota/ubicacion-categorias-estado.md)**.

## "El precio da 0,00 € en el wizard de reserva"

No hay ninguna [tarifa](tarifas/reglas-tarifas.md) cargada que coincida exactamente con la categoría + duración + rango de km + tipo elegidos. Revisá **Tarifas de Vehículos** o cargá el precio a mano en el contrato.

## "No me deja poner el vehículo en mantenimiento"

Tiene un contrato **En curso**. El aviso indica la referencia exacta del contrato: hay que devolverlo (botón "Devuelto") antes de poder marcarlo En Mantenimiento. Ver **[Ubicación, categorías y estado](flota/ubicacion-categorias-estado.md)**.

## "Me pide 'Motivo del Descuento' y no sé qué poner"

Cambiaste el precio del contrato a mano y quedó distinto al que el sistema calcula solo. Completá brevemente por qué (ej. "Descuento cliente frecuente"), o dejá el precio calculado automáticamente. No aplica si el contrato viene de una reserva web o de una consulta.

## "No me aparece el botón Cancel/Return en el contrato"

- **"Cancel"** solo aparece con el contrato **En curso** (no en Nueva ni en Devuelto).
- **"Devuelto"** solo aparece **En curso** y con al menos una cuota de pago ya generada. Y "Crear cuota" necesita antes una **forma de pago** elegida y que los cargos de alquiler sumen más de cero.

Ver **[Ciclo de vida de un contrato](contratos/ciclo-de-vida.md)**.

## "¿Cómo cobro el depósito?"

No se cobra aparte: se incluye solo en la **primera factura de cuota** que generes del contrato. Ver **[Depósito de garantía](contratos/deposito.md)**.

## "El cliente dice que pagó en la web pero no veo la reserva"

Puede ser un caso de pago confirmado por Redsys pero sin retorno del navegador (el cliente cerró la pestaña antes de volver a la página de éxito) — hoy eso no se recupera solo. Revisá el pago en el panel de Redsys y cargá la reserva a mano si corresponde. Ver **[Pago online con Redsys](web-publica/pago-redsys.md)**.

## "¿Dónde subo el DNI/carnet del cliente?"

Botón **"Documents"** en la ficha del contrato. El desplegable de tipo de documento no tiene una opción literal "DNI" — usá "Photo ID card" mientras tanto. Ver **[Clientes y documentos](clientes/documentos-cliente.md)**.

## "Quiero cambiar el vehículo de un contrato ya activo"

No lo edites directo desde el campo Vehículo (queda bloqueado una vez generadas las cuotas) — usá **[Sustitución de vehículo](contratos/sustitucion-vehiculo.md)**.

## "Necesito alargar la fecha de devolución de un contrato"

Usá **[Ampliaciones](contratos/ampliaciones.md)**, no edites la fecha final directamente en el contrato.

## "¿Cómo agrupo varios vehículos en una sola reserva/factura?"

**[Reserva múltiple](reservas/reserva-multiple.md)** para crear todo de una, o **[Contratos grupo](contratos/contratos-grupo.md)** → "Añadir Vehículo" si el grupo ya existe.

## "El campo Vehículo está bloqueado al crear un contrato"

Falta la **categoría** o alguna de las dos **fechas**. Sin esos tres datos no se puede saber qué coches están libres. Ver **[Crear un contrato manual](contratos/crear-contrato.md)**.

## "El desplegable de vehículos dice Sin registros"

Ningún vehículo de esa categoría está libre en esas fechas. Revisá que haya vehículos en la categoría, que no estén en mantenimiento, y que no tengan un contrato **En curso** o una reserva en borrador que solape.

Los contratos **Devueltos** y **Cancelados** no bloquean: el coche ya volvió.

## "Amplié el contrato y quiero saber si cambia el precio"

Sí. Al cambiar las fechas, el tramo de duración se recalcula y el precio por día se ajusta al que corresponde. Si en su momento pactaste un precio a mano (con su motivo de descuento), ese se respeta y no se pisa. Ver **[Reglas de tarifas](tarifas/reglas-tarifas.md)**.

## "Hice el contrato a mano y el precio sale 0,00 €"

Casi siempre falta elegir **Kilómetros Incluidos** en *Detalles del Alquiler*. Es el paquete de km contratado y no se puede deducir de las fechas, así que hay que indicarlo para que se aplique la tarifa.

Si ya lo elegiste y sigue en cero, es que no hay ninguna tarifa cargada para esa combinación de categoría, tramo de km y tramo de duración. Ver **[Reglas de tarifas](tarifas/reglas-tarifas.md)**.

## "El contrato dura más de 29 días"

Las tarifas estándar llegan hasta el tramo 21-29 días. Para larga temporada corresponde **FLEXIRENT**, con sus paquetes de 30 días y km incluidos. El formulario del contrato lo avisa.

