# Flujo del cliente en la web

Lo que ve y hace un cliente final en el sitio público, de punta a punta.

## 1. Entrada

El punto de entrada real al flujo de reserva es el enlace de menú **"Booking Enquiry"** del sitio web, que lleva a la página de categorías.

## 2. Elegir categoría de vehículo

Se listan las categorías disponibles (con foto), excluyendo bicicletas eléctricas y furgonetas de ese listado público. Clic en una categoría → página de detalle.

## 3. Página de detalle y formulario de reserva

En una sola página:

1. **Ubicación de recogida**: desplegable con las ciudades donde hay vehículos de esa categoría (Málaga, Córdoba, Sevilla...). Si no hay stock en ninguna ubicación, avisa que no hay disponibilidad.
2. **Tipo de tarifa**: "Ofertas Fijas" (paquetes predefinidos de duración/km/precio) o "Tarifas Dinámicas" (el cliente elige duración y km, y el precio se calcula en vivo contra las [reglas de tarifas](../tarifas/reglas-tarifas.md)).
3. **Datos personales**: nombre, email, teléfono, empresa (opcional), DNI/NIE + caducidad, dirección completa, carnet de conducir (número + fechas), fecha de nacimiento.

    !!! danger "Validaciones que el sistema exige antes de continuar"
        El cliente debe ser **mayor de 18 años**, y las fechas del carnet de conducir deben ser coherentes (expedición no futura, caducidad no vencida). Si no, el sistema no deja avanzar.

4. **Datos de tarjeta**: solo se pide el **número de tarjeta** en esta página (para detectar si es débito o crédito y calcular el depósito correcto) — los datos completos de pago (CVV, caducidad) se cargan después, ya en la pasarela segura de Redsys, nunca en este formulario.
5. **Fechas** de recogida y devolución.
6. El sistema muestra cuántos vehículos hay disponibles para esa categoría/ubicación/fechas (un contador, no una lista de vehículos concretos — **el vehículo específico se asigna más adelante, al confirmar el contrato desde el back-office**, no en la web).
7. Botón **"Continuar con la reserva"** → lleva al pago.

## 4. Pago

Ver **[Pago online con Redsys](pago-redsys.md)**.

## 5. Después de pagar

- El cliente vuelve a una página de "Pago realizado correctamente" o "Pago cancelado", que redirige sola a la home en pocos segundos.
- **No se crea el contrato automáticamente.** Lo que se crea es una **[Consulta de Reserva](../reservas/consultas-reserva.md)** (lead de CRM) con todos los datos cargados, lista para que alguien del equipo la revise, le asigne el vehículo concreto y genere el contrato.
- **No se envía ningún email automático de confirmación al cliente** en este paso — el email del contrato se manda manualmente desde el back-office una vez creado (botón "Enviar Contrato").

!!! warning "Limitaciones conocidas del flujo web actual"
    - Algunas páginas de la web (`/sunset/categoria/…`, `/sunset/delegacion/…`) no filtran realmente por la categoría o ciudad de la URL — siempre muestran el mismo contenido genérico.
    - Dos rutas del sitio Pinveco (categoría y delegación) apuntan a plantillas que no existen — hoy darían error si se visitan.
    - Si el pago se confirma pero el cliente cierra el navegador antes de volver a la página de éxito, **no hay ningún proceso automático que recupere esa reserva** — habría que revisarla a mano contra Redsys. Ver aviso completo en **[Pago online con Redsys](pago-redsys.md)**.

    Estos puntos no afectan el uso diario normal del sistema por el equipo interno, pero conviene tenerlos en cuenta si algo "no aparece" desde la web pública.
