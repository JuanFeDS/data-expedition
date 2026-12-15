# Taller de Power BI: el tablero de la biblioteca de Lucía

Con el modelo que guardaste en el taller de pandas, ahora armas un tablero. Si tu cifra no coincide con la de control, revisa las relaciones y la medida antes de dudar del dato.

**Herramienta:** Power BI Desktop (Windows). Si tienes Mac, sigue los mismos ejercicios en Looker Studio con las notas marcadas como **Looker Studio**.

## Los datos

Tres CSV de la carpeta `datos/modelo/`. Si no alcanzaste el ejercicio 14 del taller de pandas, pídelos.

| Tabla | Qué representa una fila | Columnas |
|---|---|---|
| `fact_prestamos` | Un préstamo (el hecho) | `prestamo_id`, `socio_id`, `libro_id`, `fecha_prestamo`, `fecha_devolucion`, `dias_prestamo` |
| `dim_libro` | Un libro | `libro_id`, `titulo`, `autor`, `categoria`, `anio` |
| `dim_socio` | Una persona inscrita | `socio_id`, `barrio`, `fecha_alta`, `activo` |

## Nivel 1 · Cargar y relacionar

1. Carga los tres CSV (Obtener datos → Texto o CSV). En la vista previa, revisa que `fecha_prestamo` y `fecha_devolucion` sean de tipo fecha. ¿Cuántas filas tiene cada tabla?
2. En la vista de modelo, crea dos relaciones: `dim_libro[libro_id]` con `fact_prestamos[libro_id]` y `dim_socio[socio_id]` con `fact_prestamos[socio_id]`. Las dos son de uno a varios, y el filtro va de la dimensión al hecho.
3. Comprueba que las relaciones funcionan: arrastra `categoria` a una tabla junto con `prestamo_id` (resumido como Recuento). Si cada categoría muestra un número distinto, están bien. Si todas muestran el mismo, la relación está mal.

## Nivel 2 · Cinco medidas

Crea las cinco en una tabla de medidas, o dentro de `fact_prestamos`. Cada una con nombre claro.

4. **Total préstamos:** cuántas filas tiene el hecho.
5. **Socios que prestaron:** personas distintas en el hecho.
6. **Préstamos por socio:** el total dividido entre los socios que prestaron. Usa `DIVIDE`, no `/`.
7. **Sin devolver:** préstamos cuya `fecha_devolucion` está vacía.
8. **Tasa de devolución:** el porcentaje de préstamos ya devueltos. Dale formato de porcentaje con un decimal.

## Nivel 3 · Tarjetas y gráficos

9. Una **tarjeta** por cada medida de los ejercicios 4 a 8.
10. Un **gráfico de barras** con los préstamos por `categoria`, de mayor a menor.
11. Un **gráfico de líneas** con los préstamos por mes. Usa la jerarquía de fecha y deja solo el mes.
12. Una **tabla** con los cinco libros más prestados (filtro de N superiores sobre `titulo`).

## Nivel 4 · Que el tablero responda

13. Añade una **segmentación** por `barrio`. Elige «El Mirador»: ¿qué cambia en las tarjetas y en los gráficos? Anota la cifra de préstamos.
14. Añade una segunda segmentación por `activo`. ¿Hay diferencia entre los socios activos y los que no lo son?
15. Revisa que cada visual use la medida y no una columna sumada a ojo. Pasa el cursor por las tarjetas: deben mostrar el nombre de la medida.

## Nivel 5 · Que se entienda

16. Ponle título al tablero y a cada gráfico. Un título dice **qué se ve**, no el nombre del campo («Préstamos por categoría», no «Recuento de prestamo_id»).
17. Aplica las cuatro reglas del deck: una idea por visual, las cifras clave arriba y a la izquierda, un solo color de acento y nada que no aporte.
18. Guarda el archivo como `tablero_biblioteca.pbix` (Looker Studio: compártelo con tu correo).

## Desafío · Una recomendación

19. Con lo que muestra tu tablero, escribe en tres líneas una recomendación para Lucía. Puede ser sobre qué categorías comprar, en qué barrio insistir o qué hacer con los 579 préstamos sin devolver. Tiene que apoyarse en una cifra que se vea en el tablero.

## Para comprobar que vas bien

| Ejercicio | Cifra de control |
|---|---|
| 1 | `fact_prestamos` 3388 filas, `dim_libro` 40, `dim_socio` 120 |
| 4 | 3388 |
| 5 | 87 |
| 6 | 38,9 |
| 7 | 579 |
| 8 | 82,9 % |
| 10 | Novela 1145, Ciencia ficción 1007, Infantil 454 |
| 11 | Enero 879, febrero 795, marzo 854, abril 860 |
| 12 | Dune 431, Emma 210, 1984 129 |
| 13 | El Mirador: 560 préstamos, 14 socios que prestaron, 40,0 por socio |

Si una medida da algo distinto, mira primero las relaciones y el tipo de dato de las fechas.

## Pistas

- **Medidas:** pestaña Inicio → Nueva medida. Se escriben con `Nombre = fórmula`.
- **Contar filas:** `COUNTROWS(fact_prestamos)`.
- **Contar personas distintas:** `DISTINCTCOUNT(fact_prestamos[socio_id])`.
- **Dividir:** `DIVIDE([Total préstamos], [Socios que prestaron])`. Si el denominador es cero devuelve vacío, no un error.
- **Filas con la fecha vacía:** `CALCULATE(COUNTROWS(fact_prestamos), ISBLANK(fact_prestamos[fecha_devolucion]))`.
- **Tasa:** `DIVIDE([Total préstamos] - [Sin devolver], [Total préstamos])`.
- **Separador:** si tu Power BI está en español y marca error con comas, cambia las comas por punto y coma.
- **Top 5:** en el panel de filtros del visual, el filtro de tipo «N superiores».
- **Segmentación:** visual «Segmentación de datos» con el campo `barrio`.

## Looker Studio (para Mac)

- **Cargar:** sube los tres CSV como orígenes de datos (Crear → Origen de datos → Subir archivo).
- **Relaciones:** Looker Studio no tiene vista de modelo. Mezcla los datos (Mezclar datos): `fact_prestamos` como tabla izquierda, unida a `dim_libro` por `libro_id` y a `dim_socio` por `socio_id`, con unión izquierda.
- **Medidas:** se crean como campos calculados. Total: `COUNT(prestamo_id)`. Socios que prestaron: `COUNT_DISTINCT(socio_id)`. Préstamos por socio: la división de los dos. Sin devolver: `COUNT(CASE WHEN fecha_devolucion IS NULL THEN prestamo_id END)`.
- **Fechas:** revisa que `fecha_prestamo` esté como «Fecha» y `fecha_devolucion` también. Si las vacías llegan como texto vacío y no como nulas, el valor de «Sin devolver» saldrá en 0.
