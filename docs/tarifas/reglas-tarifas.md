# Reglas de tarifas de vehículos

Es la tabla maestra de precios de alquiler por categoría de vehículo. Menú **Tarifas de Vehículos**.

## Crear una tarifa

1. Nuevo registro (el **Nombre** se genera solo).
2. **Categoría de Vehículo** (obligatorio).
3. **Tipo de Tarifa**: **Estándar** o **FLEXIRENT - Larga Temporada**.
4. **Vigencia**: **Válida desde** (obligatorio, hoy por defecto) y **Válida hasta** (opcional — vacío = sin fecha límite).
5. Según el tipo elegido, completás una de estas dos pestañas:

### Tarifa Estándar

- **Rango de Kilometraje**: 100 / 350 / 500 / 650 / 850 Km, o Sin límite.
- **Rango de Duración**: 4 horas / 1-2 días / 3-5 días / 6-10 días / 11-20 días / 21-29 días.
- **Precio** (con IVA incluido) — se aplica **por día** de alquiler, multiplicado por el total de días del contrato.

### FLEXIRENT (Larga Temporada)

- **Km totales incluidos** en el paquete.
- **Días del paquete** (30 por defecto).
- **Precio por km extra** (0,21€ por defecto, editable).
- **Precio total del paquete** (con IVA incluido) — no es por día, es el precio cerrado de todo el período.

## Duplicar una tarifa con nuevas fechas

Botón **"Duplicar con Nuevas Fechas"** — abre una copia con todos los valores (categoría, tipo, rangos, precios) para crear rápido una versión con otra vigencia, por ejemplo para subir precios en temporada alta sin tocar la tarifa vieja.

## Archivar

Ícono de archivo para desactivar tarifas que ya no aplican, sin borrarlas (se pueden reactivar después).

## Cómo se usa este precio

Tanto el wizard **[Reservar Vehículo](../reservas/reservar-vehiculo.md)** como la ficha del contrato buscan la tarifa con **el mismo criterio**: categoría del vehículo + tramo de kilómetros + tramo de duración + vigencia + activa.

### Los tramos se eligen en el contrato

En la ficha del contrato, dentro de *Detalles del Alquiler*, hay dos campos que deciden la tarifa:

- **Kilómetros Incluidos** — el paquete que le vendés al cliente: 100 / 350 / 500 / 650 / 850 Km o Sin límite. **Hay que elegirlo**: no se puede deducir de las fechas, es una decisión comercial.
- **Tramo de Duración** — se propone según las fechas del contrato y podés ajustarlo.

Las opciones que se ofrecen salen de esta misma tabla: solo aparecen los tramos que tengan alguna tarifa dada de alta. Si cargás un tramo nuevo, aparece solo en el contrato.

!!! warning "Sin kilómetros elegidos no hay tarifa"
    Si dejás vacío *Kilómetros Incluidos*, el precio queda en 0,00 €. Es el motivo más habitual de que un contrato creado a mano no tome la tarifa.

Es el mismo criterio que usa el wizard **[Reservar Vehículo](../reservas/reservar-vehiculo.md)**, donde elegís esos mismos tramos en los filtros.

### Cómo se deducen los tramos si no se eligen

Para contratos que ya existían, o mientras no se eligen los campos de arriba, los tramos se deducen así:

| Kilómetros del alquiler | Tramo |
|---|---|
| hasta 100 | 100 Km |
| hasta 350 | 350 Km |
| hasta 500 | 500 Km |
| hasta 650 | 650 Km |
| hasta 850 | 850 Km |
| más de 850 | Sin límite |

| Duración | Tramo |
|---|---|
| medio día o menos | 4 horas |
| hasta 2 días | 1-2 días |
| hasta 5 días | 3-5 días |
| hasta 10 días | 6-10 días |
| hasta 20 días | 11-20 días |
| más de 20 días | 21-29 días |

La tarifa encontrada aparece como **Tarifa Aplicada** y su precio rellena **Alquiler / Día**.

### Al cambiar las fechas cambia la tarifa

El tramo se recalcula cada vez que tocás las fechas, y **el precio por día se ajusta al tramo que corresponde**. Alargar el alquiler abarata el día, que es justo para lo que está pensada la tabla.

Ejemplo con *Tipo B – Furgoneta 22m³* y 350 km:

| Duración | Tramo | Precio/día |
|---|---|---|
| 1 día | 1-2d | 135,00 € |
| 4 días | 3-5d | 117,00 € |
| 8 días | 6-10d | 105,00 € |
| 15 días | 11-20d | 95,00 € |

!!! tip "Si pactaste un precio a mano, se respeta"
    Cuando cambiás el precio manualmente, el sistema te exige el **Motivo del Descuento/Modificación**. A partir de ahí el importe pactado no se pisa: aunque después alargues las fechas y cambie de tramo, se mantiene el que pusiste.

### Alquileres de más de 29 días

El tramo más largo de la tabla estándar es **21-29 días**. Un alquiler más largo se sale de esa tabla: el contrato lo avisa y corresponde cargar una tarifa **FLEXIRENT**, que es el producto pensado para larga temporada (paquetes de 30 días con km incluidos).

!!! warning "Un precio en 0,00 € casi siempre significa que falta la tarifa"
    Si no existe una tarifa cargada para esa combinación de categoría, tramo de km y tramo de duración, el precio queda a cero y no se bloquea el formulario. Antes de cerrar el contrato, revisá que la combinación esté dada de alta en esta tabla.

FLEXIRENT solo aparece como opción elegible si la duración del contrato alcanza el mínimo de la tarifa FLEXIRENT más corta cargada para esa categoría; si no llega, el sistema lo revierte solo a Estándar.

## Vigencia y filtros

Por defecto la lista se filtra a **Activas** + **Vigentes Hoy**. Podés filtrar también por Estándar/FLEXIRENT.

Ver también: **[Tarifas de seguro](tarifas-seguro.md)**, **[Reglas de depósito](reglas-deposito.md)**.
