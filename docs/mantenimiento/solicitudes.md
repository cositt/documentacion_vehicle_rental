# Solicitudes de mantenimiento

Menú **Solicitudes de mantenimiento** — muestra únicamente solicitudes vinculadas a vehículos de la flota.

!!! info "No se crean a mano"
    Este menú es de **consulta y gestión**, no de creación: las solicitudes se generan automáticamente desde el botón **"Crear Solicitud de Mantenimiento"** de cada vehículo, o desde el proceso automático diario según el **[Horario de Mantenimiento](horarios.md)** asignado. No hay botón "Nuevo" disponible acá.

## Qué trae cada solicitud

Vehículo asociado, horario de mantenimiento y próxima fecha calculada (todo de solo lectura), más los campos estándar de una solicitud de mantenimiento de Odoo.

### Kilometraje en la Intervención

Registra **con cuántos km entró el vehículo al taller**. Se propone la lectura de la ficha del vehículo y podés corregirla si el contador avanzó desde la última anotación. Solo aparece en solicitudes de un vehículo de flota.

!!! info "No modifica el odómetro del vehículo"
    El histórico de lecturas de la ficha lo alimenta la devolución del contrato. Acá solo queda constancia de con cuántos km entró cada vez, para poder seguir el historial del coche.

## Requisitos para crearlas

Desde la ficha del vehículo, el botón **"Crear Solicitud de Mantenimiento"** necesita que el vehículo tenga relleno el campo **Horario de Mantenimiento** — hace falta para calcular la fecha de la próxima revisión. Si está vacío, el botón avisa indicando en qué campo completarlo y no crea nada.

El botón **"En mantenimiento"** de la ficha no funciona si el coche está alquilado en ese momento: el aviso indica **qué contrato** hay que devolver primero. Al volver del taller, *Operativo* lo devuelve al circuito y vuelve a ofrecerse al crear contratos y reservas.

## Cargar repuestos y servicios usados

Pestaña **"Piezas y Servicios Usados"**:

- **Repuestos de Vehículo Requeridos**: producto (solo consumibles/almacenables), descripción, cantidad, precio unitario — el subtotal se calcula solo.
- **Servicios de Vehículo Requeridos**: producto de tipo servicio, descripción, cargo — también con precio autocompletado desde el producto.

Al pie: totales de repuestos, servicios y total general.

## Facturar al proveedor

Botón **"Create Bill"** (solo aparece si cargaste al menos un repuesto o servicio, y todavía no facturaste esta solicitud):

1. Se abre un asistente simple: elegís el **Proveedor**.
2. Botón **"Create Bill"** genera la factura de proveedor con dos secciones ("Vehicle Maintenance Parts" y "Vehicle Maintenance Services"), y te lleva directo a esa factura.

!!! warning
    Una vez generada la factura, **ya no se pueden editar ni agregar** repuestos/servicios a esa solicitud — si falta algo, hay que cargarlo en una solicitud nueva.

Botón contador **"Maintenance Bill"** — accede directo a la factura de proveedor generada, si ya existe.

Ver también: **[Horarios de mantenimiento](horarios.md)**, **[Gastos del vehículo](gastos.md)**.
