# Reglas de depósito

Define cuánto dinero de garantía (fianza) se retiene según la categoría del vehículo y el tipo de tarjeta con la que paga el cliente. Menú **Reglas de Depósitos**.

## Crear una regla

1. Nuevo registro (nombre autogenerado: "Categoría - Tipo de Tarjeta").
2. **Categoría de Vehículo** y **Tipo de Tarjeta** (Débito / Crédito) — habitualmente con débito se pide más depósito, por el mayor riesgo de no poder revertir un cargo.
3. Vigencia (**Válida desde** / **Válida hasta**).
4. Configuración del depósito:
    - **Depósito Fijo**: monto fijo.
    - **Depósito %**: porcentaje sobre el precio del alquiler.
    - **Aplicar ambos**: si lo marcás, el depósito final es fijo **+** porcentaje. Si no, toma el **mayor** de los dos.
    - **Depósito mínimo** / **Depósito máximo**: acotan el resultado final (0 = sin límite en el máximo).

## Cómo se calcula

```
si "Aplicar ambos":  depósito = fijo + (precio_alquiler × % / 100)
si no:                depósito = máximo(fijo, precio_alquiler × % / 100)
luego se ajusta al mínimo/máximo configurados
```

El "precio de alquiler" usado como base es el subtotal del vehículo (sin seguro).

## Cómo se aplica al contrato

Ver **[Depósito de garantía](../contratos/deposito.md)** — el contrato busca automáticamente la regla vigente para categoría + tipo de tarjeta elegida, y calcula el depósito solo (queda de solo lectura salvo que desactivés el cálculo automático).

!!! info
    Solo puede haber una regla por combinación exacta de categoría + tipo de tarjeta + fecha de vigencia — si necesitás cambiar el depósito de una categoría, cargá una regla nueva con fecha de vigencia posterior en vez de editar la vieja.

Ver también: **[Reglas de tarifas](reglas-tarifas.md)**, **[Tarifas de seguro](tarifas-seguro.md)**.
