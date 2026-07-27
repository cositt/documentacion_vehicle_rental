# Daños y rayones

Hay dos formas distintas de registrar daños en un vehículo, con propósitos distintos.

## 1. Facturar un daño al devolver el contrato

Botón **"Damage Invoice"**, visible solo cuando el contrato está **Devuelto** y todavía no se facturó un daño en ese contrato.

1. Se abre un formulario simple: **Descripción** del daño y **Importe**.
2. Botón **"Create Invoice"** — genera la factura por ese importe y la **publica automáticamente** (a diferencia del resto de facturas del módulo, que quedan en borrador).
3. El contrato queda marcado como "daño facturado", así que el botón no vuelve a aparecer.

## 2. Editor gráfico de daños ("pintar" sobre el vehículo)

Pestaña **"Daños del Vehículo"** en el contrato → botón **"Abrir Editor de Daños"**. Se abre un lienzo interactivo donde podés:

- Dibujar a mano libre (**Marcador**) o agregar **Texto** (con un cuadro para escribir la nota).
- Borrar con la herramienta **Borrador**.
- Elegir color (dos tonos predefinidos), grosor de línea y tamaño de fuente.
- **Descargar** la imagen resultante, o **Guardar** para dejarla adjunta al contrato.

Una vez guardada, la imagen queda visible en esa pestaña con opción de **"Limpiar Imagen"** para borrarla y empezar de nuevo.

!!! info "Durante una sustitución de vehículo"
    El asistente de **[Sustitución de vehículo](sustitucion-vehiculo.md)** tiene su propia versión de este editor (con más herramientas: círculo, rectángulo, flecha, deshacer) para documentar el estado del vehículo que se retira y del que entra, por separado.

## 3. Informe de Rayones (catálogo por vehículo)

Menú **Configuraciones → Informes de Rayones** — un catálogo simple (nombre + imagen) de informes de rayones ya conocidos de un vehículo, independiente del sistema de daños de arriba. Para vincularlo a un contrato: marcá la casilla **"Custom Scratch Report"** en el contrato y elegí el informe correspondiente al vehículo.

Sirve para documentar el estado de rayones **ya conocido** del vehículo antes de la entrega (por ejemplo, para no cobrarle al cliente algo preexistente), no para registrar un daño nuevo del alquiler actual.
