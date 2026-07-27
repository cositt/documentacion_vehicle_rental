# Pago online con Redsys

Cuando el cliente pulsa **"Continuar con la reserva"** en la web, el sistema lo manda a pagar con tarjeta a través de **Redsys** (pasarela de pago española, la misma que usan bancos como CaixaBank/Santander/etc. para comercios).

## Qué pasa técnicamente (resumen para el equipo)

1. El sistema calcula el precio total y el **depósito** (según la categoría y si la tarjeta es débito/crédito, usando las [Reglas de depósito](../tarifas/reglas-deposito.md)).
2. Se genera una operación de pago (`payment.transaction`) con el importe total (alquiler + depósito).
3. El navegador del cliente se redirige automáticamente a la pantalla de pago de Redsys, donde carga los datos completos de su tarjeta (esto **no** pasa por nuestro sitio, es la pasarela del banco).
4. Redsys confirma el pago de dos formas en paralelo:
    - Le avisa a nuestro sistema por detrás (servidor a servidor) que el pago fue aprobado.
    - Redirige al navegador del cliente de vuelta a nuestra página de "Pago realizado correctamente".
5. Con el pago confirmado, se crea automáticamente la **[Consulta de Reserva](../reservas/consultas-reserva.md)** con todos los datos, y si correspondía depósito, se genera y marca como pagada su factura.

## Qué NO pasa automáticamente

- No se crea el contrato ni se asigna un vehículo concreto — eso lo hace el equipo desde **Consultas de Reserva**.
- No se envía ningún email de confirmación al cliente en este paso.

!!! danger "Revisar antes de operar con clientes reales"
    El endpoint de Redsys configurado en el código apunta hoy al **entorno de pruebas (sandbox)** de Redsys, no al de producción. Esto significa que, tal como está el sistema ahora mismo, **los cobros con tarjeta reales podrían no estar procesándose de verdad** contra el banco. Antes de anunciar el pago online a clientes reales, hay que confirmar con el proveedor/pasarela que la URL de cobro está apuntando al entorno de producción y no al de test. Avisame si querés que lo revisemos juntos.

!!! warning "Si el pago se confirma pero el cliente no vuelve a la página de éxito"
    (por ejemplo, cierra el navegador o se corta la conexión antes de volver). Hoy **no existe un proceso automático que recupere esa reserva** — el pago quedaría hecho en Redsys pero sin la Consulta de Reserva generada en el sistema. Si sospechás que pasó esto (cliente dice que pagó pero no aparece su consulta), hay que revisarlo a mano contra el panel de Redsys y crear el registro manualmente.

Ver también: **[Flujo del cliente en la web](flujo-cliente.md)**, **[Consultas de reserva](../reservas/consultas-reserva.md)**.
