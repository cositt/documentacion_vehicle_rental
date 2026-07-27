# Clientes y documentos

## Ficha de cliente

Menú **Clientes** abre directamente la agenda de Contactos estándar de Odoo — no hay una ficha de "cliente de alquiler" separada. Cualquier contacto (empresa o persona) puede usarse como cliente en un contrato.

## Datos de identidad en el contrato

El contrato guarda directamente estos datos como texto (sin archivo adjunto): **DNI/NIE**, **Fecha de Expiración del DNI**, **Domicilio**, **Carnet de Conducir** (número), **Fecha Expedición Carnet**, **Fecha Caducidad Carnet**.

## Subir el documento escaneado/foto

Botón contador **"Documents"** en la cabecera del contrato. Abre una lista donde podés subir archivos (imagen o PDF) clasificados por **Tipo de documento**:

- Driving license (carnet de conducir)
- Passport (pasaporte)
- Aadhaar card
- Voter ID card
- Ration card
- Photo ID card

!!! warning "No hay opción literal 'DNI' ni 'NIE' en este desplegable"
    La lista de tipos de documento viene de la plantilla original del módulo (documentos de identidad de India) y no se adaptó a España. Para subir un DNI/NIE español hoy tenés que clasificarlo como **"Photo ID card"** o **"Driving license"**, según corresponda — no hay una opción específica. Si esto molesta en el uso diario, se puede agregar "DNI"/"NIE" como opciones nuevas con un cambio menor al módulo; avisame si querés que lo prioricemos.

Los documentos quedan siempre ligados al **contrato**, no a la ficha del cliente directamente — si el mismo cliente alquila de nuevo, hay que volver a subir su documentación en el contrato nuevo.

!!! info "Una vez devuelto el contrato"
    No se pueden subir documentos nuevos a un contrato ya en estado **Devuelto** — hacelo antes de cerrar el alquiler.
