# Encargo: auditoría de comprensión de la práctica C de la sesión 22 (edad y millas de un coche) (03-12-2026)

Lee primero `doc/prompts/Encargo-2026-12-03-auditoria-comprension-S22-comun.md` y síguelo entero:
reglas, material, la pregunta, qué buscar, contexto y formato del informe. Este fichero añade lo
específico de la práctica C, que es la que más ha cambiado.

## Qué se audita

`org-pract/S22-Prct-C-ramanathan-coches.org`, con sus salidas en
`org-pract/S22-Prct-C-ramanathan-coches/` y su guion en
`org-pract/guiones/S22-Prct-C-ramanathan-coches.inp`. PDF de 15 páginas.

## Zonas tocadas desde la auditoría anterior

Lee la práctica entera con el mismo cuidado, y comprueba además que cada frase de estas líneas es
correcta, se entiende y encaja con el texto vecino, con el código, con la salida y con las preguntas
y respuestas que tratan lo mismo: líneas 4, 100, 102, 107, 109–110, 116–117, 179, 184, 219, 226,
310, 317, 319, 349, 356, 388, 390, 392–400, 404, 436–480, 490, 492, 513, 515, 517, 519, 521, 523,
530 y 552. Fuera de la práctica: `org-lessons/S21-Lecc14.org`, líneas 316, 332, 336, 403, 411, 415
y 419, y el resumen de la práctica C en `index.org` (línea 937).

## Comprobaciones específicas

1. Qué son los datos. Hasta el 03-12 la práctica describía `data3-7` como 57 coches; ahora, como 57
   observaciones de un mismo coche ordenadas en el tiempo. Comprueba con el propio fichero de Gretl
   (su descripción, `labels`, los valores) cuál de las dos cosas es cierta y si todo lo que la
   práctica afirma de los datos lo es (qué mide cada variable, que el coste y las millas son
   acumulados, el orden de las filas, la duración del periodo). Busca después cualquier frase que
   siga tratando la muestra como un conjunto de coches distintos, o que solo tenga sentido si lo
   fuera, en esta práctica, en las otras tres, en la lección 14, en `index.org` y en cualquier otro
   `.org` de `org-lessons/` y `org-pract/`.
2. Con un solo coche observado en el tiempo, revisa una a una las interpretaciones: «a igual edad»,
   «dos situaciones del coche», las dos mitades (actividad 5), «un coche de 300 semanas y 45 mil
   millas» y «uno de 300 semanas y 10 mil millas» (predicción, pregunta 4 y respuesta 4), «en otra
   muestra», la lectura de las pendientes $0{,}134$ y $7{,}43$ de las dos regresiones auxiliares.
   Señala las que sean falsas, las que el alumno no pueda entender y las que afirmen más de lo que
   los datos permiten.
3. Actividad 6, «Lo que debe observar» (reescrito). Comprueba la sustitución de
   $\texttt{age}=a_0+7{,}43\,\texttt{miles}+\texttt{uhatAge}$ en la ecuación ajustada de la actividad
   2: que la igualdad es correcta, que los tres coeficientes que resultan (incluida la constante)
   son los de `ortogonal.txt` con las cifras de `conjunto.txt`, lo que el texto dice del redondeo, y
   si el alumno puede seguir el paso. Comprueba que la lectura con «dos situaciones del coche» se
   entiende y es correcta.
4. Actividad 7 (nueva, líneas 438–480). Comprueba que la descripción del bloque coincide línea a
   línea con el código; que `--simple-print` está explicado y lo que imprime es lo que el texto
   dice (incluido el rótulo de la suma de residuos al cuadrado, y cómo lo llama el resto de la
   práctica); todas las cifras contra `invertir.txt`; la identidad con $0{,}134$; la tabla de los
   tres modelos, coeficiente a coeficiente y error estándar a error estándar, contra `conjunto.txt`,
   `ortogonal.txt` e `invertir.txt`; y el párrafo final: si lo que afirma de cada asignación
   (reparaciones que proceden del uso o del paso del tiempo), de los errores estándar pequeños y de
   la precisión es correcto, si se sigue de lo que la práctica ha mostrado, y si el alumno lo
   entiende. Di también si la actividad encaja con la 6 y con «La predicción con los dos modelos»,
   que queda entre las dos.
5. Coherencia interna tras los cambios: objetivos, lista de «Comandos nuevos», preguntas 1 a 6 y
   respuestas 1 a 6. La pregunta 6 y su respuesta se han ampliado con la actividad 7.
6. Enlaces: las actividades 1 a 6 deben seguir en las páginas 2 a 7 del PDF y la 7 está en la 9.
   Comprueba todos los `#page=` y anclas que llegan a esta práctica desde la lección 14, desde la
   práctica D y desde `index.org`, y el enlace de la línea 349 a la actividad 2 de la práctica A
   (página 5). Comprueba que la práctica D (línea 100) sigue describiendo bien la actividad 6.
7. Saltos de página del PDF: señala títulos o líneas que queden solos al pie o al principio de una
   página.

## Qué entregas

Informe en `doc/prompts/Informe-2026-12-03-auditoria-comprension-S22-C.org`.

## Aplicado

03-12-2026, Claude (Fable 5.2). Informe en
`doc/prompts/Informe-2026-12-03-auditoria-comprension-S22-C.org`. Recuento: 0 graves, 3 medios
(C-1, C-2, C-3), 12 leves (C-4 a C-15) y 3 incoherencias leves con las otras prácticas y la
lección 14. No se ha editado ninguna práctica, lección ni guion, y no hay commits. Las prácticas A,
B y D no se han leído enteras: solo los pasajes que la C cita o comparte (lo dice el informe).

03-12-2026, decisiones del autor sobre el informe, aplicadas por Fable en la sesión principal. C-1: opción (a), advertencia al final de «Lo que debe observar» de la actividad 4 (los $t$ suponen el muestreo aleatorio de la lección 11, que los costes acumulados de un mismo coche no cumplen; el coste pasa de 1 609 a 2 825 dólares entre las observaciones 42 y 43) y, en la actividad 5, la reparación de 1 216 dólares en lugar de «una diferencia real». La remisión del informe a «las lecciones 15 y 16» no se ha seguido: ninguna lección trata la dependencia entre observaciones. C-2: opción (a), ecuación ajustada con la constante, el guion imprime `a0` y `a1` (cambia la primera línea de `ortogonal.txt`), y la constante −625,9 nombrada en la actividad 7. C-3: opción (a), en la actividad 7 y en la respuesta 6; la pregunta 6 pasa a «¿Cuándo es razonable asignar…?». Leves C-4 a C-14 aplicados como proponía el informe (C-9 con las cifras 4,7 y 4,3, verificadas). C-15: sin saltos nuevos, porque desplazarían las actividades 4 a 6; se ha quitado el `\pagebreak` de la actividad 7, que ya no hacía falta. El PDF pasa a 16 páginas: actividades 1 a 6 en las páginas 2 a 7 y actividad 7 en la 10 (enlaces de D y de la lección 14 actualizados). Incoherencias: «no ha creado información» también en C; la lección 14 cita la actividad 7 y sustituye «cada contraste $t$ rechaza al 5 %» por la remisión a la advertencia de la actividad 4 (sigue en 18 páginas, mismos comienzos). Aviso al banco: punto 15 de `Encargo-2026-12-03-qbank-S22-un-coche.md`. Sin commitear ni desplegar.

Corrección de la nota anterior (03-12, noche): las «16 páginas» y la «actividad 7 en la 10 con una página de ocho líneas» eran de un PDF sin regenerar; un enlace mío a un ancla inexistente (`#partes-propias`) abortaba la exportación y no lo vi por descartar la salida de `make`. Corregido tras la segunda auditoría: C tiene 15 páginas (actividad 2 en la 4, 3 y 4 en la 5, 5 en la 6, 6 en la 7, 7 en la 10).
