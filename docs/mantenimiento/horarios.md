# Horarios de mantenimiento

Menú **Configuraciones → Horarios de Mantenimiento**. Es la configuración base: define **cada cuántos días** corresponde el próximo mantenimiento de un tipo dado.

## Crear un horario

1. **Nombre** (ej. "Cada 30 días", "Limpieza").
2. **Días de Mantenimiento** — cada cuántos días se repite. Tiene que ser mayor a cero.

## Cómo se usa

Se asigna en la ficha de cada vehículo (campo **Horario de Mantenimiento**, junto a Ubicación). A partir de ahí:

- El botón **"Crear Solicitud de Mantenimiento"** del vehículo calcula la próxima fecha sumando estos días a la última solicitud (o a hoy, si es la primera).
- Un proceso automático diario revisa todos los vehículos y, cuando llega la fecha calculada, **genera la siguiente solicitud sola** — no hace falta crear cada mantenimiento periódico a mano.

!!! info
    Configurás el horario **una sola vez** por vehículo; el día a día de las solicitudes que se van generando se gestiona en **[Solicitudes de mantenimiento](solicitudes.md)**, que es un menú aparte (no dentro de Configuraciones).
