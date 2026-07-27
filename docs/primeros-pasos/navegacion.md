# Acceso y navegación

## Entrar al módulo

El sistema es una app dentro de Odoo. Entrá desde el selector de apps (ícono de cuadrícula, arriba a la izquierda) y elegí **Vehicles Rental** (ícono del logo de Sunsetrent).

## Menú principal

La barra superior tiene estos ítems, en este orden:

| Menú | Para qué sirve |
|---|---|
| **Panel** | Dashboard con KPIs y vistas de análisis de flota (Gantt, gráficos, tabla dinámica). |
| **Consultas de Reserva** | Bandeja de consultas (leads de CRM) que llegan de la web o se cargan a mano, antes de convertirse en contrato. |
| **Disponibilidad** | Vista de calendario/ocupación de toda la flota, para ver qué vehículo está libre en qué fechas. |
| **Reservar Vehículo** | Asistente para reservar un vehículo puntual: elegís cliente, fechas y categoría, el sistema te muestra los vehículos disponibles. |
| **Reserva Múltiple** | Igual que el anterior pero para reservar varios vehículos a la vez (mismo cliente/evento). |
| **Vehículos** | Ficha de cada vehículo de la flota (matrícula, ubicación, categoría, tarifas, estado). |
| **Contratos** | Todos los contratos de alquiler, en cualquier estado. |
| **Contratos Grupo** | Contratos que agrupan varios vehículos bajo una misma reserva. |
| **Ampliaciones** | Extensiones de contratos ya existentes (alargar la fecha de devolución, agregar cargos). |
| **Clientes** | Agenda de contactos estándar de Odoo (clientes del alquiler). |
| **Solicitudes de mantenimiento** | Solicitudes de mantenimiento abiertas sobre vehículos de la flota. |
| **Sustituciones de Vehículos** | Historial de cambios de vehículo dentro de un contrato activo (por avería, etc.). |
| **Tarifas de Vehículos** | Reglas de precio que el sistema usa para calcular la tarifa diaria según categoría/duración. |
| **Tarifas de Seguros** | Tipos de seguro disponibles (ej. *Seguro Básico - Franquicia 300€*) y su costo. |
| **Reglas de Depósitos** | Cómo se calcula el depósito de garantía según vehículo/categoría. |

Dentro de **Configuraciones** (al final del menú):

| Submenú | Para qué sirve |
|---|---|
| **Políticas de Cancelación** | Textos/condiciones de cancelación que se pueden asignar a un contrato. |
| **Términos de Acuerdo de Alquiler** | Términos y condiciones legales del contrato. |
| **Informes de Rayones** | Registros de daños/rayones detectados en vehículos. |
| **Horarios de Mantenimiento** | Planes de mantenimiento periódico (ej. limpieza) asignables a un vehículo. |

## Recorrido recomendado según tu rol

- **Recepción / atención al cliente** → *Reservar Vehículo*, *Reserva Múltiple*, *Contratos*, *Depósito*, *Devolución*.
- **Gestión de flota** → *Vehículos*, *Disponibilidad*, *Solicitudes de mantenimiento*, *Sustituciones*.
- **Administración / precios** → *Tarifas de Vehículos*, *Tarifas de Seguros*, *Reglas de Depósitos*, *Panel*.
- **Marketing / web** → *Consultas de Reserva*, sección [Reserva web pública](../web-publica/flujo-cliente.md).

Seguí con el **[Glosario de estados](glosario.md)** para entender los estados que vas a ver en vehículos y contratos.
