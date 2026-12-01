# Bitácora

Una línea por decisión: qué decidimos y por qué. Lo más reciente arriba.

## Decisiones

-24-11-24 · Elegimos la tabla «Bases de Datos General.csv» del MinCIT porque es solo de Medellín.
«Entradas_de_extranjeros_a_Colombia.csv» queda para después, porque es de todo Colombia.

## Limpieza (desde la sesión 4)

- Departamento sin especificar con país y mes repetido · 1 fila · revisar · Estados Unidos, mayo 2015, aparece dos veces: una con 5693 y otra con 1 sin departamento; no sabemos cuál es la buena
- País sin especificar · 6 filas · revisar · 6 filas no dicen de qué país viene la persona; no se puede inventar el país
- Cifra de control (temporada alta 2023-2025): antes 1134496 personas · después 1134495 · cambió por 1 persona: la regla "País sin especificar" mandó a revisión una fila de agosto 2023 que no dice de qué país viene

## Uso de IA

- 2026-11-26 y 2026-12-01 · Le pedimos a Claude que nos guiara paso a paso en la limpieza con el cuaderno 02_limpieza.ipynb (qué celdas correr, cuáles borrar y cómo arreglar errores de comillas en SQL) · Aceptamos sus explicaciones, pero las reglas y los motivos los escribimos nosotros a partir de lo que vimos en los datos · Lo verificamos reiniciando Colab y corriendo todo de nuevo: la Celda 9 volvió a decir «Cuadra» (16037 = 16030 + 0 + 7)
