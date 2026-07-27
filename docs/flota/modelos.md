# Modelos de vehículo

Los **Modelos de Vehículo** (`fleet.vehicle.model`) son la ficha técnica reutilizable (Mercedes/Benz, marca/modelo/asientos/motor) que después se asigna a cada vehículo individual.

## Tipo de vehículo

Incluye la opción **Furgoneta** (`van`), además de los tipos estándar de Odoo. Al elegir Furgoneta como tipo, se muestran también los grupos **MODELO** (asientos) y **MOTOR** — antes esos campos quedaban ocultos para cualquier tipo que no fuera coche.

## Categorías de modelo

Las **Categorías** (`fleet.vehicle.model.category` — "Tipo A", "Tipo B - Furgoneta 22m³ plataforma", etc.) son las que efectivamente usa el sistema para calcular [tarifas](../tarifas/reglas-tarifas.md), [seguro](../tarifas/tarifas-seguro.md) y [depósito](../tarifas/reglas-deposito.md). Asigná siempre categoría tanto al modelo como, si hace falta, directamente al vehículo — sin categoría, el vehículo no se puede alquilar (ver **[Ubicación, categorías y estado](ubicacion-categorias-estado.md)**).
