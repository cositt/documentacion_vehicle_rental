# Guía de usuario — Vehicle Rental

Bienvenido a la documentación funcional del sistema de alquiler de vehículos de **Sunsetrent**, construido sobre el módulo Odoo `vehicle_rental`.

Esta guía explica **qué hace cada pantalla, qué botón apretar y qué pasa cuando lo apretás**, con ejemplos paso a paso de los flujos más habituales: reservar un vehículo, crear un contrato, ampliarlo, sustituir el vehículo, cobrar el depósito, gestionar mantenimiento y recibir reservas desde la web pública con pago online.

!!! info "Para quién es esta guía"
    Está escrita para el equipo que opera el día a día del alquiler (recepción, gestión de flota, administración) — no asume conocimiento previo de Odoo.

## Cómo está organizada

<div class="grid cards" markdown>

- :material-car-multiple:{ .lg .middle } **Flota de vehículos**

    ---

    Alta de vehículos, ubicación (Málaga/Córdoba/Sevilla), categorías y tarifas.

    [:octicons-arrow-right-24: Ver sección](flota/ficha-vehiculo.md)

- :material-calendar-check:{ .lg .middle } **Reservas**

    ---

    Disponibilidad, reserva individual, reserva múltiple y consultas de clientes.

    [:octicons-arrow-right-24: Ver sección](reservas/reservar-vehiculo.md)

- :material-file-document-edit:{ .lg .middle } **Contratos**

    ---

    Ciclo de vida completo: nueva → en curso → devuelto, firma, depósito, ampliaciones.

    [:octicons-arrow-right-24: Ver sección](contratos/ciclo-de-vida.md)

- :material-web:{ .lg .middle } **Reserva web pública**

    ---

    Lo que ve el cliente final en el sitio web y cómo paga online con Redsys.

    [:octicons-arrow-right-24: Ver sección](web-publica/flujo-cliente.md)

</div>

## Si nunca usaste el sistema

Empezá por **[Acceso y navegación](primeros-pasos/navegacion.md)** para orientarte en el menú, y por **[Glosario de estados](primeros-pasos/glosario.md)** para entender los estados de vehículo y contrato que vas a ver todo el tiempo.

Si ya conocés el sistema y buscás cómo hacer algo puntual, andá directo a **[Flujos completos paso a paso](flujos/index.md)** — ahí están todos los procedimientos habituales con ejemplos concretos.

## Convenciones usadas en esta guía

- Los nombres de menú, botón y campo aparecen tal como se ven en pantalla, en **negrita**.
- Los pasos numerados son la secuencia exacta a seguir en la interfaz.
- Los cuadros de aviso (⚠️) marcan reglas de negocio que el sistema valida y que pueden bloquear una acción si no se cumplen.

!!! warning "Reglas de negocio"
    Cuando el sistema impide hacer algo (por ejemplo, poner un vehículo en mantenimiento con un contrato activo), esta guía lo explica junto al procedimiento correspondiente — no son errores del sistema, son validaciones intencionales.
