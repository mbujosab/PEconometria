# Encargo: segunda auditoría de comprensión de las cuatro prácticas de la sesión 22, leídas juntas (03-12-2026)

Lee primero `doc/prompts/Encargo-2026-12-03-auditoria-comprension-S22-comun.md` y síguelo entero
(reglas, material, la pregunta, qué buscar, contexto y formato del informe), con las tres
diferencias que siguen. Este fichero manda donde no coincida con la parte común.

1. Auditas las cuatro prácticas, no una. Léelas enteras y en el orden en que las hace el alumno:
   A, B, C, D. La parte común dice «auditas una sola práctica»: aquí no.
2. De `doc/prompts/` solo puedes abrir la parte común, este fichero, `GuiaDeEstilo.org` y el modelo
   de formato. No abras ningún otro fichero cuyo nombre contenga `S22`, `L14` o `qbank`, tampoco los
   cuatro encargos por práctica ni sus informes: hoy se ha hecho una primera auditoría de cada
   práctica y se han aplicado sus correcciones, y esta lectura tiene que ser independiente de ellas.
3. Entregas un solo informe, con los hallazgos numerados por práctica (A-1, …, B-1, …, C-1, …,
   D-1, …) y un apartado propio para lo que afecta a varias a la vez (X-1, …).

## Qué se audita

- `org-pract/S22-Prct-A-colinealidad-montecarlo.org` (PDF de 10 páginas)
- `org-pract/S22-Prct-B-hprice2-vif.org` (PDF de 9 páginas)
- `org-pract/S22-Prct-C-ramanathan-coches.org` (PDF de 16 páginas)
- `org-pract/S22-Prct-D-hprice1-tasacion.org` (PDF de 11 páginas)

con sus salidas, sus guiones en `org-pract/guiones/` y los pasajes de la lección 14
(`org-lessons/S21-Lecc14.org`, PDF de 18 páginas) y de `index.org` que las citan.

## Zonas tocadas

Las cuatro prácticas y la lección 14 tienen cambios sin commitear. Las zonas tocadas hoy son las que
muestra `git diff HEAD -- <fichero>` (solo lectura: no ejecutes ninguna otra orden de git). Lee las
prácticas enteras con el mismo cuidado y mira además con atención cada frase nueva del diff y sus
vecinas: una frase nueva puede haber dejado una pregunta, una respuesta, un objetivo o una frase de
otra práctica diciendo lo de antes.

## Comprobaciones específicas

1. **Remisiones cruzadas entre las cuatro prácticas y con la lección 14.** Son lo que más ha
   cambiado. Para cada una, abre el destino y comprueba que la página `#page=` del PDF local, el
   ancla del HTML y lo que se atribuye al destino son correctos. En particular: la actividad 2 de A
   empieza en la página 5; en C, las actividades 1 a 6 empiezan en las páginas 2 a 7 y la 7 en la
   10 (ancla `invertir`); D remite a las actividades 6 y 7 de C y al apartado «Qué hacer» de la
   lección 14; la lección 14 remite a las actividades 4, 5, 6 y 7 de C y a las 3 y 4 de D.
   Comprueba también los enlaces a prácticas de sesiones anteriores añadidos hoy (S18-A, actividad
   4; S20-A, actividad 2).
2. **Qué son los datos de C.** `data3-7` contiene 57 observaciones de un solo coche, ordenadas en
   el tiempo, con coste y millas acumulados. Comprueba que ninguna de las cuatro prácticas, ni la
   lección 14 ni `index.org`, los trata como 57 coches, y que las frases sobre «otra muestra» y
   sobre la predicción se entienden con un solo coche.
3. **La advertencia de la actividad 4 de C** dice que los $t$ de esa práctica suponen el muestreo
   aleatorio de la lección 11, que estos datos no cumplen. Comprueba (a) que lo que afirma es
   correcto y que la lección 11 dice lo que se le atribuye; (b) que el resto de C, sus preguntas y
   respuestas, D, la lección 14 (apuntes y transparencias) e `index.org` no sacan del coche
   conclusiones que la advertencia desautoriza, o que lo hacen con la salvedad a la vista; y (c)
   que un alumno entiende, tras leerla, para qué sirven entonces las actividades 4 y 5.
4. **Las sustituciones.** La actividad 6 de C escribe la ecuación ajustada con la constante y
   sustituye la edad por su descomposición; la 7 hace lo mismo con los papeles cambiados; la
   actividad 4 de D hace la cuenta equivalente con la tasación. Rehaz las tres cuentas con las
   cifras de las salidas (coeficientes y constantes) y di si el alumno puede seguirlas con lo que
   tiene delante y si las tres se cuentan del mismo modo.
5. **La lectura económica de las asignaciones** (actividad 7 y respuesta 6 de C; actividades 3 y 4
   y respuestas de D; párrafos de «Qué hacer» de la lección 14). Comprueba que dicen lo mismo, con
   los mismos términos («asignar la variación compartida», «no crea información», «parte propia»),
   y que ninguna afirma más de lo que las tablas muestran.
6. **La tabla de la actividad 1 de A.** Tiene una columna nueva, `var(b3)`, y un apartado «Cómo se
   calcula cada columna». Comprueba cada entrada de ese apartado contra el guion y cada cifra del
   texto contra `montecarlo.txt`, rehaciendo las sumas y
   diferencias de varianzas y covarianzas que el texto escribe.
7. **Los contrastes de B y de D.** Para cada decisión, comprueba que se da con su nivel, que la
   hipótesis es sobre coeficientes, y que el estadístico, los grados de libertad y el valor crítico
   citados son los de la salida. En B, comprueba que el texto no confunde los dos $F$ que usa (cada
   uno con su valor crítico). En D, que queda claro qué restricciones hace Wooldridge y cuáles la
   práctica.
8. **Notación y vocabulario entre las cuatro.** $\rho$ frente a $\rho_{\boldsymbol x_2\boldsymbol
   x_3}$ (o la correlación escrita con su cifra), VIF, «longitud de la parte propia», «regresión
   auxiliar», $\mathrm{SRC}$ frente a los rótulos de Gretl, «en el ajuste». Di dónde la misma cosa
   se llama de dos maneras.
9. **Guiones.** Ejecuta los cuatro con `gretlcli -b` sobre copias en un directorio temporal fuera
   del repositorio, compara las salidas con los `.txt` y comprueba que cada `.inp` coincide con los
   bloques de código de su `.org`.
10. **Composición de los PDF.** Títulos de actividad o de apartado al pie de una página, recuadros
    o salidas partidos de modo que se pierda la lectura, páginas casi vacías (la 10 de C tiene ocho
    líneas: di si molesta al leer). Solo lo que estorbe al alumno.

## Contexto adicional para no señalar falsos problemas

Decisiones del autor tomadas hoy, que no se reabren salvo que produzcan un error o una
contradicción:

- En C, la advertencia sobre los $t$ es breve y está solo en la actividad 4; la práctica sigue
  usando esos datos y no añade una actividad con la variable que vale 1 desde la observación 43.
- En A, la columna `formula` se calcula con los regresores de una réplica y el texto lo dice una
  vez; no se repite.
- En A, la aproximación de la varianza de la suma se ha sustituido por la cuenta completa con
  `var(b3)`.
- En la lección 14, la remisión a la advertencia de C está en los apuntes y no en la transparencia.
- Los anuncios de las lecciones 15 y 16 se dejan; ninguna lección del curso trata la dependencia
  entre observaciones, y la advertencia de C no remite a ninguna.

## Qué entregas

Informe en `doc/prompts/Informe-2026-12-03-auditoria-comprension-S22-segunda-pasada.org`, con el
formato de la parte común y, además:

- En el veredicto, una línea por práctica y una para el conjunto: si las cuatro se leen como una
  sesión coherente.
- Para cada hallazgo, di si cae en una frase del diff de hoy («zona tocada») o en texto anterior.
- Un apartado final «Lo que no he podido comprobar».

Sé estricto: tras una primera auditoría aplicada, lo esperable son pocos hallazgos. No rellenes el
informe con preferencias; si una práctica no tiene hallazgos, dilo.

## Aplicado

2026-12-03, 21:45, Claude (Opus 5.5), en una sesión aparte. Informe en
`doc/prompts/Informe-2026-12-03-auditoria-comprension-S22-segunda-pasada.org`: 0 graves, 3 medios
(C-1, C-2, B-1) y 10 leves. No se ha editado ninguna práctica, lección ni guion, ni se ha tocado git;
las compilaciones y ejecuciones de prueba se hicieron sobre copias en un directorio temporal.

03-12-2026, decisiones del autor, aplicadas por Fable en la sesión principal. C-1: ancla corregida (`#partes-propias-ee`) y C recompilada: 15 páginas; el dato de 16 páginas de este encargo era de un PDF sin regenerar. C-2: opción (a), salvedad en la respuesta 5 y remisión a la advertencia en la actividad 2; la predicción no se toca. B-1: opción (b), «no depende de 𝔰, solo de los regresores. La nube de la práctica A mostraba una correlación así con dos mil réplicas…». Leves A-1, C-3, C-4, D-1, D-2, D-3, X-2, X-3 aplicados como proponía el informe (el pie de A-1, acortado para mantener las 10 páginas). X-1: enlace de la lección 14 a la actividad 2 de C, a la página 4; el salto de página antes de la salida de la actividad 5 se probó y se retiró (dejaba suelto el rótulo del recuadro en la página 7). X-4: «𝔰 apenas cambia» y «con ρ = 0,99» en la lección 14; «el coeficiente mide» se deja. Estado final: A 10 páginas, B 9, C 15, D 11, lección 14 en 18; salidas de los guiones sin cambios. Aviso al banco: punto 16 de `Encargo-2026-12-03-qbank-S22-un-coche.md`. Sin commitear ni desplegar.
