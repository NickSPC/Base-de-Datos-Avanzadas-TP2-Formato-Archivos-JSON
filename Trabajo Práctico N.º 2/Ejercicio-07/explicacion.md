# Ejercicio 7 — Caso integrador — modelado de un e-commerce

## Relaciones embebidas

La dirección del usuario se modeló como un objeto embebido porque pertenece
directamente al usuario y normalmente se consulta junto con sus datos.

La dirección de envío también se embebió dentro del pedido porque representa
la dirección utilizada específicamente para esa compra.

Los datos básicos de los productos comprados también se embeben dentro del
pedido para conservar información como el nombre y el precio utilizado en
el momento de la compra.

## Relaciones referenciadas

El pedido referencia al usuario mediante `usuarioId`, ya que un usuario puede
tener muchos pedidos y no sería conveniente duplicar sus datos en cada uno.

Los productos se identifican mediante `productoId`, porque un mismo producto
puede aparecer en numerosos pedidos. De esta forma evitamos duplicar el
documento completo del producto.

## Criterio de diseño

Se utiliza embedding cuando los datos tienen una relación directa con el
documento principal y suelen consultarse juntos. Se utiliza referencing
cuando los datos pueden crecer, reutilizarse en muchos documentos o necesitan
mantenerse de forma independiente.

## JSON Schema

Se adjunta `pedido-schema.json`, que valida la estructura de los pedidos,
sus tipos de datos, campos obligatorios y valores permitidos para `estado`.
