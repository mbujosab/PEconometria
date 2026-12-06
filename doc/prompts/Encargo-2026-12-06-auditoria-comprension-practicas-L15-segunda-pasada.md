# Encargo: segunda auditoría de comprensión de las dos prácticas de la lección 15 (06-12-2026)

Las dos prácticas de Gretl que se hacen en el laboratorio del viernes 11-12-2026, después de la
lección 15 (formas funcionales con logaritmos):

- `org-pract/S25-Prct-B-greene-cobb-douglas.org` (Cobb–Douglas con `greene9_1`), en adelante «S25-B»;
- `org-pract/S26-Prct-B-vote1-gasto-electoral.org` (gasto electoral con `vote1`), en adelante «S26-B».

En clase se hacen en ese orden. Quien te lanza te dice cuál es la tuya; si no te dice ninguna,
audita las dos, primero S25-B y después S26-B, y escribe un informe por práctica. Si auditas solo
una, lee también la otra para juzgar la coherencia entre las dos.

## Reglas

Trabaja en español. NO edites ninguna práctica, lección ni guion: solo lees y escribes un informe.
No hagas commits ni cambies nada con git (puedes usar `git diff` y `git log` para leer).

De `doc/prompts/` solo puedes abrir este fichero, `GuiaDeEstilo.org` y el modelo de formato que se
cita al final. No abras ningún otro informe ni encargo: hay auditorías anteriores de estas
prácticas y de la lección 15, y avisos al banco de preguntas, y esta lectura tiene que ser
independiente de todo eso. No leas tampoco la memoria del proyecto más allá de lo que se cargue
sola al empezar.

Audita los ficheros tal como están en el directorio de trabajo. Los PDF y HTML compilados están
junto a los `.org` (S25-B tiene 7 páginas y S26-B tiene 9).

## Estado del material

Las dos prácticas se escribieron el 23-11-2026 y se corrigieron el 06-12-2026 después de una
primera auditoría; las correcciones están sin commitear. `git diff -- org-pract/S25-Prct-B-greene-cobb-douglas.org`
y `git diff -- org-pract/S26-Prct-B-vote1-gasto-electoral.org` muestran qué frases son del 06-12.
Esas frases no las ha leído nadie más que quien las escribió: léelas con el mismo rigor que el
resto, y comprueba en particular que cada cifra, cada fórmula y cada remisión que introducen es
correcta y que no han roto la continuidad con las frases de alrededor. No des por bueno el resto
por haber pasado ya una auditoría.

La lección 15 (`org-lessons/S23-Lecc15.org`, PDF de 20 páginas) se revisó frase a frase el 04 y el
05-12-2026. Coteja con cuidado todo lo que las prácticas le atribuyen: cifras, nombres, notación,
títulos de apartado y páginas.

Las salidas de Gretl que cada práctica incluye con `#+include:` están en el directorio del mismo
nombre sin extensión (ficheros `.txt`). Léelas: el alumno las ve en el documento. Los guiones
completos están en `org-pract/guiones/S25-Prct-B-greene-cobb-douglas.inp` y
`org-pract/guiones/S26-Prct-B-vote1-gasto-electoral.inp`.

## La pregunta

¿Entenderá un estudiante esta práctica leyéndola por su cuenta, después de la lección 15, y lo que
entienda será correcto?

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

Busca, por este orden de prioridad:

1. Errores de contenido: afirmaciones estadísticas, algebraicas, geométricas o econométricas falsas
   o imprecisas; identidades enunciadas sin la condición bajo la que valen; una lectura de un
   coeficiente, de un intervalo, de un valor $p$ o de un contraste que no se sigue de la salida;
   una conclusión económica que la estimación no permite. Deriva tú cada resultado que el texto
   enuncia (por ejemplo la restricción de rendimientos constantes, el paso de una forma funcional a
   otra, la lectura de un coeficiente en cada una de las cuatro formas, el error estándar de una
   combinación lineal de coeficientes) y compara con lo que el texto dice.
2. Saltos entre el código, la salida y el comentario: algo que el texto dice que se ve en la salida
   y no se ve (o se ve con otra cifra u otro rótulo); una línea de código que el texto no explica;
   una salida que nadie comenta; una cifra del texto que no coincide con la salida. Comprueba las
   cifras una a una contra los `.txt`, y recalcula las que el texto deriva de otras (sumas,
   cocientes, cuadrados, $e^{\beta}$, productos por $\log 2$, porcentajes, intervalos, el $F$ con
   las dos sumas de cuadrados). Un número que el texto nombra tiene que estar en la salida a la que
   acompaña, o en la práctica o lección que cita.
3. Preguntas de interpretación y sus respuestas: si la pregunta se puede contestar con lo que la
   práctica y las lecciones hasta la 15 han dado, si la respuesta contesta lo que se pregunta, y si
   la respuesta es correcta y completa. Contesta tú cada pregunta antes de leer su respuesta y
   compara.
4. Pasos que el texto da por sabidos y el alumno no sabe: un término, un símbolo, un comando o una
   opción de Gretl usados sin explicación ni remisión, o una remisión que no lleva a donde dice.
   Para cada remisión a una lección o a una práctica, abre el destino y comprueba que allí está lo
   que se le atribuye, con el mismo nombre y la misma notación. Comprueba todos los enlaces: que el
   ancla del HTML existe (`CUSTOM_ID` en el `.org` de destino) y que la página `#page=` del PDF es
   la del pasaje o la actividad citados (usa `pdftotext -f N -l N`). Comprueba también los enlaces
   que llegan a la práctica desde las lecciones, desde otras prácticas y desde `index.org`.
5. Si un alumno que no ha programado puede saber cómo se ha calculado cada número de una línea de
   salida sin tener que interpretar el código: que el texto lo diga con palabras o con una fórmula.
6. Frases que no se entienden a la primera lectura: referentes sin antecedente claro («ello», «esa
   diferencia», «lo mismo», «los demás»), frases demasiado largas, afirmaciones que el alumno no
   puede comprobar con lo que tiene delante, un párrafo cuyo orden obliga a leerlo dos veces.
7. Coherencia con la lección 15: el mismo objeto con el mismo nombre (las cuatro formas,
   «elasticidad», «semielasticidad», la lectura «en la fracción $p$», los títulos de los apartados
   que las prácticas citan), las mismas cifras para los mismos modelos (el Cobb–Douglas de la
   lección es el de S25-B), y ninguna afirmación de la práctica que choque con lo que la lección
   dice.
8. Contradicciones entre las dos prácticas (la misma cosa nombrada de dos maneras, una afirmación
   que choca con otra), y dentro de cada una entre el cuerpo, los objetivos, las preguntas y las
   respuestas.
9. Sitios donde el alumno previsiblemente se atascará al ejecutar el guion en Gretl. Ejecuta el
   guion con `DIRECTORIO=<dir> gretlcli -b <copia del .inp>` sobre una copia en un directorio
   temporal fuera del repositorio (no escribas nada en `org-pract/`) y compara sus salidas con los
   `.txt`. Comprueba también que el `.inp` coincide con los bloques de código del `.org`.

No hagas una revisión de estilo general ni propongas reescribir lo que se entiende. No propongas
cambios en las matemáticas de las lecciones. Sé estricto con lo que es un problema real para el
alumno y deja fuera las preferencias. Si después de leer con este rigor una práctica no tiene
hallazgos graves ni medios, dilo así: un informe corto es un resultado válido.

## Contexto para no señalar falsos problemas

- Este curso la lección 16 no se imparte, y su sesión (S24), la práctica A de la sesión 25 y las
  prácticas A y C de la sesión 26 no están enlazadas desde la portada. Las dos prácticas auditadas
  se escribieron para el curso completo, en el que van después de la lección 16, y conservan
  remisiones a ella, a S25-A, a S26-A y a S26-C. El inventario de esas remisiones ya está hecho y
  la decisión de dejarlas está tomada: no las listes. Señala solo, como hallazgo, un pasaje que el
  alumno descrito arriba no pueda seguir con lo que el propio texto dice (por ejemplo, si la
  indicadora `democA` de la actividad 5 de S26-B se usa sin que el texto explique qué es y cómo se
  lee su coeficiente).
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
  mala: se da el valor exacto y el tamaño del error. Un incumplimiento de estas reglas sí es un
  hallazgo (leve, salvo que confunda).

## Qué entregas

Informe en org-mode, en español, uno por práctica:

- S25-B: `doc/prompts/Informe-2026-12-06-auditoria-comprension-S25-B-segunda-pasada.org`
- S26-B: `doc/prompts/Informe-2026-12-06-auditoria-comprension-S26-B-segunda-pasada.org`

Modelo de formato: `doc/prompts/Informe-2026-11-18-auditoria-comprension-S18.org` (mira solo su
estructura). Contenido:

- Un párrafo inicial con el estado leído (fecha y hora de los ficheros) y la lista de lo comprobado
  de forma sistemática sin hallazgo (cifras cotejadas, resultados derivados, enlaces seguidos, guion
  ejecutado), para que se sepa qué se ha mirado.
- Un apartado «Veredicto»: si un alumno entiende la práctica sola, cuál es el obstáculo principal si
  lo hay, y el recuento de hallazgos por gravedad.
- Los hallazgos, numerados con el código de la práctica y la pasada (S25B2-1, S25B2-2, …; S26B2-1,
  …), ordenados de más a menos grave. Cada hallazgo con: gravedad (grave = el alumno no puede seguir
  o aprende algo falso; media = se atasca o malentiende; leve), el fichero y la línea, la frase o el
  código citados literalmente, si la frase es del 06-12 (aparece en `git diff`) o anterior, por qué
  es un problema para ese alumno, qué has comprobado, y una corrección concreta propuesta en una o
  dos frases.
- Un apartado final de incoherencias con la otra práctica y con la lección 15.
- Distingue siempre lo que has comprobado (una cifra cotejada contra la salida, un resultado
  derivado, un comando buscado en las prácticas anteriores) de lo que es una apreciación tuya.

Al terminar, resume en tu respuesta final: el veredicto, el número de hallazgos por gravedad, los
graves y medios en una línea cada uno, con fichero y línea, y lo que no hayas podido comprobar. No
toques el apartado «Aplicado» de este fichero: lo rellena quien te lanza.

## Aplicado

06-12-2026, sesión independiente de Claude (Fable) lanzada por el autor; audita las dos prácticas. Informes en `doc/prompts/Informe-2026-12-06-auditoria-comprension-S25-B-segunda-pasada.org` (0 graves, 1 medio, 7 leves) e `…-S26-B-segunda-pasada.org` (0 graves, 1 medio, 7 leves). Guiones ejecutados con salidas idénticas a los `.txt`; enlaces comprobados sin fallo.

06-12-2026, aplicación por Fable en la sesión principal, tras cotejar los 16 hallazgos con las prácticas, la portada y las lecciones 9, 13 y 15 (todos correctos). Decisiones del autor, una a una los medios y por bloques los leves:

- S25B2-1: opción A. La actividad 1 de S25-B escribe el modelo en logaritmos y la actividad 3 remite a él.
- S26B2-1 y S25B2-2: opción A. La misma construcción en las dos prácticas: supuesto de exogeneidad del modelo empírico, «En esa lectura el término de error no es $U$ sino $V$…», $E[V\mid\boldsymbol X]=\mathit 0$.
- Leves de redacción (S25B2-3 a S25B2-7; S26B2-2, -3, -4, -5 y -7): opción A, las quince sustituciones propuestas. En S25B2-6 no se usó la corrección del auditor («de 0,560 a 0,421»), porque esas cifras no están en ninguna salida: la respuesta 4 dice «mejor la suma de las dos elasticidades que cada una de ellas».
- S25B2-8 (portada): «de 0,97 a 1,14» y, por indicación del autor (la frase tenía que decir qué no se permite concluir), «Con 25 observaciones, «no se rechaza» no permite concluir que los rendimientos son constantes».
- S26B2-6: texto y rótulo del `printf` cambiados («A con mas del 50 % del voto (voteA > 50)»); cambia una línea de `datos.txt` y la línea 29 del `.inp`; el resto de las salidas, idéntico (`diff`).
- S26B2-8: no aplicado; el enlace sigue en la página 17, donde empieza el apartado citado.

Recompilado: S25-B en 7 páginas y S26-B en 9; `comprobar-paginas.py`: todos los `#page=` correctos; `index.html` regenerado. Aviso al banco: puntos 8 a 13 de `Encargo-2026-12-06-qbank-practicas-L15.md`. Sin commitear ni desplegar.
