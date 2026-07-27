# Firma electrónica

El sistema tiene dos formas de capturar firma, según el documento:

## Firma directa (contrato principal y sustitución de vehículo)

El **contrato de alquiler** tiene un campo de firma simple (se dibuja en pantalla, sin envío por email) en la parte inferior del formulario. El asistente de **[Sustitución de vehículo](sustitucion-vehiculo.md)** funciona igual: firma del cliente y de la empresa capturadas directamente en el paso final, in situ (por ejemplo, en una tablet en el mostrador).

## Odoo Sign (solo Ampliaciones de contrato)

Las **[Ampliaciones](ampliaciones.md)** sí pueden usar el flujo completo de firma electrónica remota vía **Odoo Sign**:

1. Botón **"Enviar a firmar"** en la ampliación intenta abrir el asistente de Sign, con el cliente del contrato como firmante.
2. El cliente recibe el enlace, firma online, y en cuanto completa la firma, la ampliación pasa automáticamente a estado **Firmado** — no hace falta que nadie del equipo la marque a mano.
3. Si el módulo Sign no estuviera disponible en el sistema, el botón cae a un modo manual: marca la ampliación como "Enviado" y avisa que uses **"Marcar como firmado"** cuando el cliente firme por otro medio (papel, etc.).

!!! info "Alcance"
    Esta integración con Odoo Sign está limitada a las Ampliaciones. El contrato principal y las sustituciones de vehículo usan firma directa en pantalla, no un envío de Sign por separado.
