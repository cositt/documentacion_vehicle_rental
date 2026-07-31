# Daños y rayones

Hay dos formas distintas de registrar daños en un vehículo, con propósitos distintos.

## 1. Registrar daños al devolver el vehículo

Lo habitual es hacerlo **dentro del asistente de devolución**: marcás *El vehículo presenta daños*, los señalás en el editor gráfico y los describís. Ver **[Devolución y cierre](devolucion-cierre.md)**.

Para facturarlos hay dos momentos:

- **En el acto**, si ya conocés el importe: escribilo en el asistente y marcá *Facturar los daños ahora*.
- **Más adelante**, si falta el peritaje: confirmá la devolución con el importe en cero y, cuando llegue la valoración, abrí **Devoluciones de Vehículos** → la devolución → poné el importe → **Crear Factura de Daños**.

!!! tip "El importe puede quedar a cero"
    Confirmar con cero es la forma prevista de cerrar cuando la valoración llega después. El acta y el historial usan la redacción de *importe pendiente de valorar* en vez de afirmar un importe que no existe.

El sistema no deja facturar dos veces los mismos daños: si la devolución ya tiene factura, avisa.

También existe el botón **"Damage Invoice"** en el contrato devuelto, con un formulario simple de descripción e importe, que publica la factura automáticamente. Exige un importe mayor que cero.

## 2. Editor gráfico de daños ("pintar" sobre el vehículo)

Se abre desde el asistente de devolución (**Marcar daños sobre imagen**), desde el asistente de sustitución, o desde la pestaña **"Daños del Vehículo"** del contrato (**Abrir Editor de Daños**). Es un lienzo interactivo donde podés:

- Dibujar a mano libre (**Marcador**) o agregar **Texto** (con un cuadro para escribir la nota).
- Borrar con la herramienta **Borrador**.
- Elegir color (dos tonos predefinidos), grosor de línea y tamaño de fuente.
- **Descargar** la imagen resultante, o **Guardar** para dejarla adjunta al contrato.

Una vez guardada, la imagen queda visible con opción de borrarla y empezar de nuevo.

En el asistente de devolución, además:

- Al salir del editor volvés al asistente con **todo lo tecleado intacto** — kilometraje, combustible, inspección, notas.
- Con marcas ya guardadas, el botón se reemplaza por **Editar marcas**, que reabre el editor **con lo pintado** para añadir o borrar encima, y **Quitar marcas**, que empieza de cero.
- El lápiz y la papelera propios de Odoo no aparecen sobre la imagen: usá esos dos botones.

!!! info "Durante una sustitución de vehículo"
    El asistente de **[Sustitución de vehículo](sustitucion-vehiculo.md)** tiene su propia versión de este editor (con más herramientas: círculo, rectángulo, flecha, deshacer) para documentar el estado del vehículo que se retira y del que entra, por separado.

## 3. Informe de Rayones (catálogo por vehículo)

Menú **Configuraciones → Informes de Rayones** — un catálogo simple (nombre + imagen) de informes de rayones ya conocidos de un vehículo, independiente del sistema de daños de arriba. Para vincularlo a un contrato: marcá la casilla **"Custom Scratch Report"** en el contrato y elegí el informe correspondiente al vehículo.

Sirve para documentar el estado de rayones **ya conocido** del vehículo antes de la entrega (por ejemplo, para no cobrarle al cliente algo preexistente), no para registrar un daño nuevo del alquiler actual.
