# Ejercicio 5 — Embedding vs. Referencing

## Alternativa 1 — Embedding

En esta alternativa, las reseñas se almacenan directamente dentro del
documento de la película. Esto permite acceder a la película y sus reseñas
en el mismo documento.

## Alternativa 2 — Referencing

En esta alternativa, las películas y las reseñas se almacenan en documentos
separados. Cada reseña utiliza `peliculaId` para referenciar la película y
`usuarioId` para identificar al usuario que realizó la reseña.

## Recomendación

Para este caso seria mas recomendable utilizar referencing. Una película puede tener
miles de reseñas, por lo que almacenarlas todas dentro de la película
generaría un documento demasiado grande. Además, existe el riesgo del
antipatrón de "array ilimitado", ya que el array de reseñas podría crecer
continuamente sin un límite práctico. Separar las reseñas permite mantener
los documentos en un tamaño manejable y agregar nuevas reseñas sin modificar
constantemente el documento principal de la película.
