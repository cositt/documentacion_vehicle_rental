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

- En el wizard **[Reservar Vehículo](../reservas/reservar-vehiculo.md)**, el precio mostrado busca una coincidencia **exacta** entre categoría + duración + km + tipo elegidos por vos en los filtros. Si no hay ninguna tarifa cargada con esa combinación exacta, muestra 0,00 €.
- Dentro de la ficha del contrato, el precio automático (botón **"Recalcular Precio"**) usa un criterio más simple: toma la tarifa **Estándar** activa más reciente de la categoría del vehículo, sin mirar el rango de km/duración.

!!! tip "Por qué puede haber una pequeña diferencia de precio entre el wizard y el contrato"
    Son dos cálculos distintos con propósitos distintos: el wizard busca la tarifa exacta para lo que estás cotizando; el contrato, si necesitás recalcular después, toma la tarifa estándar vigente más reciente de esa categoría. En la práctica esto rara vez importa porque el precio que trae el wizard queda guardado en el contrato tal cual — el recálculo interno solo entra en juego si vos mismo pedís "Recalcular Precio".

FLEXIRENT solo aparece como opción elegible si la duración del contrato alcanza el mínimo de la tarifa FLEXIRENT más corta cargada para esa categoría; si no llega, el sistema lo revierte solo a Estándar.

## Vigencia y filtros

Por defecto la lista se filtra a **Activas** + **Vigentes Hoy**. Podés filtrar también por Estándar/FLEXIRENT.

Ver también: **[Tarifas de seguro](tarifas-seguro.md)**, **[Reglas de depósito](reglas-deposito.md)**.
