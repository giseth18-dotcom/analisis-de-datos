# Tablero final

Equipo E6 · Análisis de Datos Básico · Estud-IA

**Ver el tablero:** [Llegadas de extranjeros a Medellín en temporada alta (Data Studio)](https://datastudio.google.com/reporting/7da0593d-67a0-4eea-8c4d-9eb6cf90a28d/page/jVMFG)

## Para quién y para qué

- **Usuario:** mercadeo y comunicaciones del Hostal Pacífico Encanto.
- **Pregunta:** ¿De qué países de residencia vienen los extranjeros que llegan a Medellín en las temporadas de vacaciones y eventos?
- **Fuente:** MinCIT · Extranjeros no residentes ([datos.gov.co/d/7wm8-w5ad](https://www.datos.gov.co/d/7wm8-w5ad)), copia limpia en `datos/limpios/extranjeros_limpio.csv`.
- **Población:** extranjeros no residentes llegados a Medellín en julio, agosto, diciembre y enero de 2023 a 2025 (1.642 filas; cada fila es un país en un mes de un año).

## Qué contiene

1. **Encabezado:** título, pregunta de negocio y fuente.
2. **Filtros:** Año, Mes y País. Empiezan vacíos para que el tablero muestre toda la población.
3. **Seis tarjetas** (los mismos valores del cuaderno `notebooks/03_indicadores.ipynb` de la sesión 6):

   | Tarjeta | Valor |
   |---|---|
   | Visitantes en temporada alta | 1.109.398 personas |
   | Países de origen | 206 países |
   | Promedio por país y mes | 675,64 personas |
   | Mediana por país y mes | 14,5 personas |
   | Peso de Estados Unidos | 32,98 % |
   | Crecimiento 2023 → 2025 | +46,21 % |

   El promedio es mucho mayor que la mediana porque unos pocos países (sobre todo EE. UU.) mandan muchísimos visitantes, y la mayoría manda muy pocos.
4. **Tabla detalle:** País | Año | Mes | Visitantes (1.642 filas).
5. **Barras · top 10 países:** EE. UU., México, Costa Rica, Panamá, República Dominicana, Ecuador, Perú, Venezuela, Puerto Rico y España. Juntos suman cerca del 79 % de los visitantes.
6. **Columnas por año:** 2023 = 292.056, 2024 = 390.313, 2025 = 427.029.
7. **Línea de los 12 meses (2023 a 2025):** los picos son julio y diciembre, y el bajón es septiembre y octubre. Observación: noviembre (≈ 270 mil) supera a enero (≈ 244 mil), aunque nuestra temporada alta usa enero.
8. **Mapa de burbujas:** los 10 países principales.
9. **Conclusiones para el hostal.**

## Cómo se construyó la población

- **Filtro de página «Años 2023-2025»:** deja solo esos años en toda la página.
- **Filtro reutilizable «Solo temporada alta»:** mes en Jul, Ago, Dic, Ene. Se aplicó a las tarjetas, la tabla, las barras, las columnas y el mapa. **No** se aplicó a la línea, porque la línea necesita los 12 meses para comparar la temporada alta con el resto del año.
- **Filtro «Top 10 países»** en el mapa.
- **Campos calculados con `CASE WHEN`:**
  - *Peso EE. UU.* = personas de Estados Unidos ÷ total de personas × 100.
  - *Crecimiento* = (personas de 2025 − personas de 2023) ÷ personas de 2023 × 100.
  - *Número de mes* = convierte Ene, Feb… en 1, 2… para que la línea quede en orden de calendario y no en orden alfabético.

## Límites

- **Tarjeta «Países de origen» (206):** es un texto fijo. Data Studio no calcula bien el recuento distinto de países cuando hay filtros sobre un archivo CSV (error de reagregación: mostraba 1.642, que son filas). El valor 206 se comprobó en Colab y en la tabla del tablero (1-100 / 206). Por eso esa tarjeta no cambia al usar los filtros.
- La base solo dice el **país de residencia**: no trae edad, sexo, motivo del viaje ni dónde se hospedaron.
- **Hacer clic en una barra filtra toda la página** (filtro cruzado). Para volver a ver todo, usa **Restablecer** arriba a la derecha.
- 1 fila de la población (agosto de 2023) quedó a revisión en la limpieza y no se sumó (ver el README principal).
