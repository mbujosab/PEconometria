# Aviso al banco de preguntas: `data3-7` es un solo coche; actividad 7 nueva en la práctica C de la sesión 22 (03-12-2026)

Origen: lectura del autor del 03-12 de las prácticas A y C de la sesión 22. Cambios hechos en el curso el 03-12 (sin commitear todavía al escribir este aviso; el commit se anotará aquí). Revisa las preguntas del banco (`preguntas/*.json`, incluida `reserva/`) afectadas por los puntos siguientes y adáptalas; si no hay ninguna, anótalo en «Aplicado».

## Corrección de fondo: los datos son de un solo coche

1. `data3-7` de Ramanathan no son 57 coches. Son 57 observaciones de un mismo coche (un Toyota familiar) a lo largo de unos diez años, ordenadas en el tiempo. `cost` es el coste acumulado de reparaciones hasta cada observación (dólares), `age` la edad del coche en semanas desde su compra y `miles` las millas recorridas hasta entonces (en miles). La descripción del fichero dice «Data for a Toyota station wagon (57 observations)».

2. Busca en el banco «coches», «57 coches», «cincuenta y siete coches», «coche típico», «coches jóvenes», «coches viejos», `data3-7`, `age`, `miles`, «millas» y «reparaciones». Toda pregunta, opción o retroalimentación que describa la muestra como un conjunto de coches distintos debe corregirse:
   - «57 coches» → «57 observaciones de un coche» o «un coche observado en 57 momentos».
   - «dos coches de la misma edad, uno con mil millas más» → «a la misma edad, con mil millas más» o «dos situaciones del coche».
   - «el coche típico, de 300 semanas y 45 mil millas» → «un coche de 300 semanas y 45 mil millas, valores próximos a los observados». El de 300 semanas y 10 mil millas es «un uso mucho menor que el observado».
   - Las dos mitades de la muestra (observaciones 1–28 y 29–57) no son «coches jóvenes y coches viejos», sino «los primeros años del coche y los últimos».
   - «en la muestra casi no hay coches con la misma edad y distinto kilometraje» → «los datos, de un solo coche, casi no permiten comparar la misma edad con distinto kilometraje».
   - La pendiente de `miles` sobre `age`, 0,134, es «cuántas mil millas recorre el coche, según la recta ajustada, en una semana más»; la de `age` sobre `miles`, 7,43, «las semanas que transcurren por cada mil millas adicionales». Ninguna de las dos es la media del cociente (la media de `age/miles` es 6,45).
   - Edad y millas van juntas porque las observaciones son de un mismo coche con un uso semanal parecido. Lo que las separaría es una muestra con otros coches de otro uso.

3. No ha cambiado ninguna cifra de las actividades 1 a 6 de la práctica C ni de la lección 14. El guion de la práctica no ha cambiado en esas actividades.

## Práctica C de la sesión 22

4. Las tres preguntas de reserva de la práctica (R1, R2 y R3) no mencionan los coches y no han cambiado.

5. Actividad 6, «Lo que debe observar»: sustituye al punto 11 de `Encargo-2026-12-02-qbank-verbos-S22-L14.md`. La explicación de 53,45 se hace ahora sustituyendo la descomposición age = a0 + 7,43·miles + uhatAge en la ecuación ajustada de la actividad 2: 28,02·age − 154,6·miles = 28,02·a0 + (28,02·7,43 − 154,6)·miles + 28,02·uhatAge. Cada coeficiente es la diferencia de coste ajustado entre dos situaciones del coche que difieren en una unidad de ese regresor y coinciden en el otro; con `uhatAge` fijo, en la situación con mil millas más han transcurrido además 7,43 semanas, y 53,45 = −154,6 + 28,02·7,43 (con las cifras redondeadas da 53,6). Ya no se dice que mil millas más «implican» 7,43 semanas. `uhatAge` es cuántas semanas más (o menos) tiene el coche en cada observación de las que corresponden a las millas que lleva recorridas.

6. Actividad 7, nueva («Los papeles invertidos: sustituir `miles` por su parte propia», ancla `invertir`, página 9 del PDF). Regresión auxiliar de `miles` sobre `age` (pendiente 0,134), residuo `uhatMiles`, y `ols cost const age uhatMiles --simple-print`. Cifras:
   - coeficiente de `age`: 7,34 (ee 0,23), el de su regresión simple;
   - coeficiente de `uhatMiles`: −154,6 (ee 20,69), los de `miles` en la actividad 2;
   - constante −625,9; SRC 3 637 880 y R² 0,950980, los de la actividad 2.
   - Tabla de los tres modelos: `age` y `miles`, 28,02 y −154,6 (ee 2,78 y 20,69); `miles` y `uhatAge`, 53,45 y 28,02 (ee 1,74 y 2,78); `age` y `uhatMiles`, 7,34 y −154,6 (ee 0,23 y 20,69).
   - Lectura: asignar la variación compartida a `miles` describe un coste que se acumula con las millas recorridas y equivale a suponer que las reparaciones proceden del uso; asignarla a `age` describe un coste que se acumula con el tiempo y equivale a suponer que proceden del paso del tiempo. El ajuste es el mismo y los datos no eligen: la asignación la decide el problema económico. Ninguna de las dos regresiones auxiliares añade información; los errores estándar pequeños (1,74 y 0,23) son de coeficientes que responden a otra pregunta.
   - La pregunta 6 de la práctica y su respuesta incluyen ahora esa lectura. El objetivo 5 menciona las dos sustituciones. `--simple-print` está en «Comandos nuevos».

7. El PDF de la práctica C tiene ahora 15 páginas. Las actividades 1 a 6 empiezan en las mismas páginas que antes (2, 3, 4, 5, 6 y 7); la actividad 7 está en la 9 y las preguntas de interpretación en la 10.

## Práctica A de la sesión 22

8. Actividad 1: apartado nuevo «Cómo se calcula cada columna», con una entrada por columna de la tabla. No cambia ninguna cifra. Definiciones, por si una pregunta del banco las usa: `var(b2)` es la varianza de las R = 2 000 estimaciones (divisor R − 1); `formula` es σ²/‖x̃₂‖², calculada una vez por fila con los regresores de ese experimento; `cov(b2,b3)` es la covarianza de las R parejas de estimaciones; `var(b2+b3)` y `var(b2-b3)` aplican la regla de la varianza de una suma a esas varianzas y covarianza; `SRC` y `R2` son medias de las R réplicas; `%|t|>tc` es el porcentaje de réplicas en que se rechaza β₂ = 0 al nivel del 5 % (t_c = 1,985, t con 97 grados de libertad).

9. La actividad 2 de la práctica A pasa de la página 4 a la 5 del PDF. Si alguna retroalimentación del banco enlaza `S22-Prct-A-colinealidad-montecarlo.pdf#page=4`, debe ser `#page=5`. La actividad 1 sigue en la página 2.

## Lección 14 y portada

10. Lección 14: «en el coche de la práctica C» en lugar de «en los coches»; el coste acumulado es «de un coche en 57 momentos»; las dos mitades son «los primeros años del coche y los últimos»; edad y millas van juntas «porque las observaciones son de un mismo coche, con un uso semanal parecido»; «por cada semana más de edad el coche ha recorrido, en promedio, 134 millas más». Sin cambios de cifras ni de páginas (18 páginas, mismos comienzos de página).

11. Portada: el resumen de la práctica C dice «Coste acumulado de reparaciones de un coche, observado en 57 momentos» y menciona la actividad 7.

## Aplicado

(pendiente)
