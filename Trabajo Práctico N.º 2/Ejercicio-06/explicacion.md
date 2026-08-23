# Ejercicio 6 — JSON Schema

El JSON Schema para validar la orden de compra del Ejercicio 3.

El esquema define campos obligatorios mediante `required`, establece el tipo
de dato de cada propiedad y utiliza `enum` para limitar los valores posibles
del campo `estado`.

Además, `cantidad`, `precioUnitario` y `total` utilizan `minimum: 0` para
evitar valores negativos.

NOTA!
Usé minimum: 0 porque la consigna dice que no pueden ser negativos. Eso permite 0, pero no valores menores que cero. En cantidad además puse integer, porque no tendría sentido comprar 2.5 unidades.
