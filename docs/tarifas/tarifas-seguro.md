# Tarifas de seguro

El seguro es **obligatorio** en todo contrato de alquiler. Menú **Tarifas de Seguros** define cuánto cuesta por día según tipo de seguro, duración y tipo de conductor.

## Tipos de seguro

- **Seguro Básico - Franquicia 300€** (por defecto) — el cliente asume los primeros 300€ en caso de daño. Es el más económico.
- **Seguro Sin Franquicia** — cobertura total, el cliente no paga nada en caso de daño. Más caro por día.

## Crear una tarifa de seguro

1. Nuevo registro (nombre autogenerado).
2. **Tipo de Seguro**: Básico o Sin Franquicia.
3. **Rango de Duración**: 1-3 / 4-7 / 8-15 / 16-30 / 31-60 / 61-180 / 181-365 días.
4. **Tipo de Conductor**: **Normal** o **Especial (-25 años o +60 años)** — los conductores especiales pagan más.
5. **Precio por Día** (con IVA incluido).
6. Vigencia (**Válida desde** / **Válida hasta**).

## Cómo se aplica

En el contrato, marcás **Tipo de Seguro** y, si corresponde, la casilla **Conductor Especial (-25 años o +60 años)**. El sistema busca automáticamente la tarifa que coincide con tipo de seguro + duración real del contrato + tipo de conductor, y calcula:

```
Total del seguro = Precio por día × días del contrato
```

Si no hay ninguna tarifa que coincida, al facturar el sistema usa un precio de reserva: **8€/día** para Básico, **12€/día** para Sin Franquicia — para que nunca quede un contrato con seguro obligatorio pero sin precio.

Ver también: **[Reglas de tarifas](reglas-tarifas.md)**, **[Reglas de depósito](reglas-deposito.md)**.
