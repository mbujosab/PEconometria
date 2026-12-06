# Encargo: auditoría de comprensión de las dos prácticas de la lección 15 (06-12-2026)

Las dos prácticas de Gretl que se hacen en el laboratorio del viernes 11-12-2026, después de la
lección 15 (formas funcionales con logaritmos):

- `org-pract/S25-Prct-B-greene-cobb-douglas.org` (Cobb–Douglas con `greene9_1`), en adelante «S25-B»;
- `org-pract/S26-Prct-B-vote1-gasto-electoral.org` (gasto electoral con `vote1`), en adelante «S26-B».

En clase se hacen en ese orden. El encargo lo ejecutan dos agentes, uno por práctica: quien te
lanza te dice cuál es la tuya. Lee también la otra para juzgar la coherencia entre las dos.

## Reglas

Trabaja en español. NO edites ninguna práctica, lección ni guion: solo lees y escribes un informe.
No hagas commits ni toques git.

De `doc/prompts/` solo puedes abrir este fichero, `GuiaDeEstilo.org` y el modelo de formato que se
cita al final. No abras ningún otro informe ni encargo: hay auditorías anteriores de la lección 15
y avisos al banco de preguntas, y la lectura tiene que ser independiente de todo eso.

Audita los ficheros tal como están en el directorio de trabajo. Los PDF y HTML compilados están
junto a los `.org`.

## Material

Las salidas de Gretl que cada práctica incluye con `#+include:` están en el directorio del mismo
nombre sin extensión (ficheros `.txt`). Léelas: el alumno las ve en el documento. Los guiones
completos están en `org-pract/guiones/S25-Prct-B-greene-cobb-douglas.inp` y
`org-pract/guiones/S26-Prct-B-vote1-gasto-electoral.inp`.

Las dos prácticas se escribieron antes de la última revisión de la lección 15: los `.org` de las
prácticas son del 23-11-2026 y la lección 15 (`org-lessons/S23-Lecc15.org`) se revisó frase a frase
el 04 y el 05-12-2026 (cambió la redacción, alguna cifra redondeada y la paginación del PDF, ahora
de 20 páginas). Coteja por eso con especial cuidado todo lo que las prácticas atribuyen a la
lección 15: cifras, nombres, notación, títulos de apartado y páginas.

## La pregunta

¿Entenderá un estudiante esta práctica leyéndola por su cuenta, después de la lección 15?

Lee como ese estudiante: segundo o tercer curso de un grado de Economía, con poca base matemática,
ha seguido el curso hasta la lección 15 inclusive (contraste $t$, intervalo de confianza, contraste
$F$, colinealidad, logaritmos) y ha hecho las prácticas hasta la sesión 22. NO ha visto la lección
16 (variables indicadoras, interacciones, contraste de Chow) ni ha hecho la práctica A de la sesión
25 ni las prácticas A y C de la sesión 26. No conoce la jerga econométrica más allá de lo que el
curso le ha dado, NO ha programado nunca, y usa Gretl solo desde este curso.

Lo que el curso le ha dado está en `org-lessons/` (`S01-Lecc01.org` a `S23-Lecc15.org`, y el
apéndice `Apendice-geometria.org`) y en las prácticas anteriores de `org-pract/` (S04 a S22).
Consulta esos ficheros cuando necesites saber si un término, un símbolo o un comando ya se le ha
explicado, en lugar de suponerlo. En las lecciones, el texto bajo `* Título` es la transparencia y
el texto bajo `*** Título` son los apuntes.

Busca, en concreto:

1. Pasos que el texto da por sabidos y el alumno no sabe: un término, un símbolo, un comando o una
   opción de Gretl usados sin explicación ni remisión, o una remisión que no lleva a donde dice.
   Para cada remisión a una lección o a una práctica, abre el destino y comprueba que allí está lo
   que se le atribuye, con el mismo nombre y la misma notación. Comprueba todos los enlaces: que el
   ancla del HTML existe (`CUSTOM_ID` en el `.org` de destino) y que la página `#page=` del PDF es
   la del pasaje o la actividad citados (usa `pdftotext -f N -l N`). Comprueba también los enlaces
   que llegan a tu práctica desde las lecciones, desde otras prácticas y desde `index.org`.
2. Frases que no se entienden a la primera lectura: referentes sin antecedente claro («ello», «esa
   diferencia», «lo mismo», «los demás»), frases demasiado largas, afirmaciones que el alumno no
   puede comprobar con lo que tiene delante.
3. Saltos entre el código, la salida y el comentario: algo que el texto dice que se ve en la salida
   y no se ve (o se ve con otra cifra u otro rótulo); una línea de código que el texto no explica;
   una salida que nadie comenta; una cifra del texto que no coincide con la salida. Comprueba las
   cifras una a una contra los `.txt`, y recalcula las que el texto deriva de otras (sumas,
   cocientes, cuadrados, $e^{\beta}$, productos por $\log 2$, porcentajes, intervalos, el $F$ con
   las dos sumas de cuadrados).
4. Si un alumno que no ha programado puede saber cómo se ha calculado cada número de una línea de
   salida sin tener que interpretar el código: que el texto lo diga con palabras o con una fórmula.
5. Coherencia con la lección 15: el mismo objeto con el mismo nombre (las cuatro formas, «elasticidad»,
   «semielasticidad», la lectura «en la fracción $p$», los títulos de los apartados que las prácticas
   citan), las mismas cifras para los mismos modelos (el Cobb–Douglas de la lección es el de S25-B),
   y ninguna afirmación de la práctica que choque con lo que la lección dice.
6. Contradicciones entre las dos prácticas (la misma cosa nombrada de dos maneras, una afirmación
   que choca con otra), y dentro de la tuya entre el cuerpo, los objetivos, las preguntas y las
   respuestas.
7. Errores de contenido: afirmaciones estadísticas, algebraicas, geométricas o econométricas falsas
   o imprecisas, e identidades enunciadas sin la condición bajo la que valen.
8. Sitios donde el alumno previsiblemente se atascará al ejecutar el guion en Gretl. Ejecuta el
   guion de tu práctica con `DIRECTORIO=<dir> gretlcli -b <copia del .inp>` sobre una copia en un
   directorio temporal fuera del repositorio (no escribas nada en `org-pract/`) y compara sus
   salidas con los `.txt`. Comprueba también que el `.inp` coincide con los bloques de código del
   `.org`.
9. Preguntas de interpretación y sus respuestas: si la pregunta se puede contestar con lo que la
   práctica y las lecciones hasta la 15 han dado, y si la respuesta contesta lo que se pregunta.

No hagas una revisión de estilo general ni propongas reescribir lo que se entiende. No propongas
cambios en las matemáticas de las lecciones. Sé estricto con lo que es un problema real para el
alumno y deja fuera las preferencias.

## Lo que depende de la lección 16 (apartado propio del informe)

Este curso la lección 16 no se imparte, y su sesión (S24), la práctica A de la sesión 25 y las
prácticas A y C de la sesión 26 dejan de estar enlazadas desde la portada. Las dos prácticas
auditadas se escribieron para el curso completo, en el que van después de la lección 16. No lo
trates como un error de las prácticas, pero haz el inventario: en un apartado propio del informe,
lista cada pasaje de tu práctica (fichero, línea, cita literal) que remite a la lección 16, a
S25-A, a S26-A o a S26-C, o que usa algo que solo esas explican (por ejemplo la indicadora `democA`
de la actividad 5 de S26-B). Para cada uno di si el alumno descrito arriba puede seguir el pasaje
con lo que el propio texto dice, o si se queda sin poder seguirlo.

## Contexto para no señalar falsos problemas

- Las prácticas anuncian o citan lecciones que este curso no se imparten; va al inventario del
  apartado anterior, no a los hallazgos.
- Las prácticas son tutoriales de Gretl: cada bloque de código va precedido de la descripción de sus
  comandos y seguido de su salida y de un «Lo que debe observar» con cifras. Un comando ya explicado
  en una práctica anterior puede ir solo con un enlace a esa actividad. Los hiperenlaces solo van en
  la primera mención de cada destino dentro de un apartado.
- El guion completo añade a algunas órdenes `outfile … end outfile` para guardar las salidas y un
  `printf "%s", readfile(...)` tras cada `end outfile`; el texto del guion lo dice. No es una
  discrepancia entre el `.inp` y el bloque que se muestra.
- «Datos como estos serían raros si…» es la lectura del valor $p$ que el curso usa desde la lección
  12; no es lenguaje coloquial.
- Las reglas de redacción del curso están en `doc/prompts/GuiaDeEstilo.org`. Algunas que afectan a
  estas prácticas: el curso no dice que un contraste o un intervalo sean «compatibles» con un valor;
  al leer una salida concreta se dice «se rechaza / no se rechaza al nivel α»; las hipótesis son
  sobre coeficientes, no sobre regresores; la constante es uno de los regresores; la geometría
  (ángulo, proyección, ortogonal) se aplica a vectores de datos, o a variables aleatorias con el
  producto $E[XY]$, no a listas de variables aleatorias; condicionar no es fijar; «muestra» son los
  datos y «muestra aleatoria» la lista de variables aleatorias; «media» es de los datos, «valor
  esperado» de una variable aleatoria; $\widehat\beta$ debe decir en cada uso si es el estimador o
  la estimación; el curso dice «$R^2$ ajustado» («corregido» solo como rótulo de Gretl); el texto no
  usa lenguaje coloquial ni personifica (un modelo no «reparte», un contraste no «dice»); un
  coeficiente «se estima con precisión», no «se mide»; una aproximación no se califica de buena o
  mala: se da el valor exacto y el tamaño del error; los números que el texto nombra tienen que
  estar en la salida a la que acompañan, o en la práctica o lección que cita. Un incumplimiento de
  estas reglas sí es un hallazgo (leve, salvo que confunda).

## Qué entregas

Informe en org-mode, en español:

- S25-B: `doc/prompts/Informe-2026-12-06-auditoria-comprension-S25-B.org`
- S26-B: `doc/prompts/Informe-2026-12-06-auditoria-comprension-S26-B.org`

Modelo de formato: `doc/prompts/Informe-2026-11-18-auditoria-comprension-S18.org` (mira solo su
estructura). Contenido:

- Un párrafo inicial con el estado leído (fecha y hora de los ficheros) y la lista de lo comprobado
  de forma sistemática sin hallazgo (cifras cotejadas, enlaces seguidos, guion ejecutado), para que
  se sepa qué se ha mirado.
- Un apartado «Veredicto»: si un alumno entiende la práctica sola, cuál es el obstáculo principal si
  lo hay, y el recuento de hallazgos por gravedad.
- Los hallazgos, numerados con el código de la práctica (S25B-1, S25B-2, …; S26B-1, …), ordenados de
  más a menos grave. Cada hallazgo con: gravedad (grave = el alumno no puede seguir o aprende algo
  falso; media = se atasca o malentiende; leve), el fichero y la línea, la frase o el código citados
  literalmente, por qué es un problema para ese alumno, qué has comprobado, y una corrección
  concreta propuesta en una o dos frases.
- El apartado «Lo que depende de la lección 16».
- Un apartado final de incoherencias con la otra práctica y con la lección 15.
- Distingue siempre lo que has comprobado (una cifra cotejada contra la salida, un comando buscado
  en las prácticas anteriores) de lo que es una apreciación tuya.

Al terminar, resume en tu respuesta final: el veredicto, el número de hallazgos por gravedad, los
graves y medios en una línea cada uno, con fichero y línea, y lo que no hayas podido comprobar. No
toques el apartado «Aplicado» de este fichero: lo rellena quien te lanza.

## Aplicado

06-12-2026, dos agentes Claude (Opus), uno por práctica, lanzados desde la sesión principal (Fable). Informes en `doc/prompts/Informe-2026-12-06-auditoria-comprension-S25-B.org` (0 graves, 4 medios, 10 leves) e `Informe-2026-12-06-auditoria-comprension-S26-B.org` (0 graves, 3 medios, 10 leves). Guiones ejecutados con salidas idénticas a los `.txt`; todos los enlaces comprobados sin fallo. Ninguna práctica, lección ni guion editados; sin commits. Decisiones del autor: pendientes.

06-12-2026, aplicación por Fable en la sesión principal, por orden del autor («si lo señalado por los agentes es correcto, corrígelo»). Verificado antes de aplicar: álgebra de S25B-1, fórmula del error estándar de la lección 14 (S25B-4), intervalo exacto [0,96605; 1,13517], primeros usos de `$test`, `$pvalue`, `$vcv[3:4,3:4]`, `exp` y `log()` en las prácticas anteriores, texto de «Lo que cambia y lo que no» (S26B-2), 4 empates en `voteA`, `shareA` = 100·r/(1+r), cuasivarianza 59,50.

Aplicado en S25-B: S25B-1 a S25B-9 y S25B-11 a S25B-14 (de S25B-9, todo salvo el enlace de `series`), y el rótulo del menú de S25B-10 («Abrir archivo de datos», el del Gretl instalado y el de S04-A y S20-B). La respuesta 4 se ha reescrito sin las cifras −0,95 y 0,230, que no están en ninguna salida: usa los errores estándar 0,041 frente a 0,126 y 0,107. Aplicado en S26-B: S26B-1 a S26B-13 (en S26B-12, sin la cifra de los 4 empates, que no está en la salida) y el mismo rótulo de menú.

No aplicado: las remisiones a la lección 16 y a S25-A de los dos inventarios (no son errores; decisión del autor); el enlace de `series`; el rótulo «Abrir datos» en S22-D y S25-A, fuera de esta auditoría.

Guiones y salidas sin cambios (comparados con `diff`). PDF: S25-B sigue en 7 páginas, con las actividades 1 y 2 una página después (2 y 3); corregidos los dos enlaces `#page=` que llegaban a ellas (S26-B línea 111 y S26-C línea 111); S26-B sigue en 9. `comprobar-paginas.py` sobre todo el curso: todos correctos. Aviso al banco: `Encargo-2026-12-06-qbank-practicas-L15.md`. Sin commitear ni desplegar.
